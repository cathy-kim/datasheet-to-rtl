# RTL Design Patterns for Memory Controllers

> Memory Controller RTL 설계에서 자주 사용되는 패턴과 아키텍처 가이드

---

## 1. Module Hierarchy Pattern

### 표준 Memory Controller 구조

```
                    ┌─────────────────────────┐
                    │    User Interface        │
                    │  (AXI/Wishbone/Custom)   │
                    └───────────┬─────────────┘
                                │
                    ┌───────────▼─────────────┐
                    │    Controller Top        │
                    │  ┌─────────────────────┐ │
                    │  │   Command Scheduler │ │
                    │  │   (FSM + Arbiter)   │ │
                    │  └──────────┬──────────┘ │
                    │  ┌──────┐ ┌▼─────┐ ┌──┐ │
                    │  │ Init │ │Timing│ │MR│ │
                    │  │ Seq  │ │Mgr   │ │  │ │
                    │  └──────┘ └──────┘ └──┘ │
                    │  ┌─────────────────────┐ │
                    │  │   Refresh Manager   │ │
                    │  └─────────────────────┘ │
                    │  ┌─────────────────────┐ │
                    │  │   Data Path         │ │
                    │  │ (DQ/DQS/DM control) │ │
                    │  └─────────────────────┘ │
                    │  ┌─────────────────────┐ │
                    │  │   PHY Interface      │ │
                    │  │ (cmd encoder, I/O)   │ │
                    │  └──────────┬──────────┘ │
                    └────────────┼────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │    DRAM Device           │
                    └─────────────────────────┘
```

---

## 2. FSM Patterns

### 2.1 Main Controller FSM

```
        ┌──────────┐
   ┌───>│  IDLE    │<──────────────────┐
   │    └────┬─────┘                   │
   │         │ cmd_valid               │
   │    ┌────▼─────┐                   │
   │    │ ACTIVATE │──tRCD──┐          │
   │    └──────────┘        │          │
   │         ┌──────────────┤          │
   │    ┌────▼─────┐  ┌────▼─────┐    │
   │    │  READ    │  │  WRITE   │    │
   │    └────┬─────┘  └────┬─────┘    │
   │         │              │          │
   │    ┌────▼──────────────▼────┐     │
   │    │     PRECHARGE          │     │
   │    └────────────┬───────────┘     │
   │                 │ tRP             │
   └─────────────────┘                 │
                                       │
   REFRESH ────────────────────────────┘
```

### 2.2 Init Sub-FSM

```
POWER_UP → CLK_WAIT → RESET → PRE_ALL → MRS → ZQ_CAL → DONE
```

각 상태에서 타이밍 카운터로 최소 대기 시간 보장.

### 2.3 Refresh Sub-FSM

```
IDLE ──ref_req──> PRE_ALL ──tRP──> REF_CMD ──tRFQSd──> WAIT_BUSY ──done──> IDLE
```

---

## 3. Timing Management Patterns

### 3.1 Multi-Timer Pattern

여러 타이밍 제약을 동시에 추적:

```verilog
// Bank-specific timers (per-bank tracking)
reg [7:0] tRCD_cnt [0:3];   // per bank
reg [7:0] tRAS_cnt [0:3];   // per bank
reg [7:0] tRP_cnt  [0:3];   // per bank

// Global timers
reg [7:0] tRRD_cnt;          // ACT-to-ACT different bank
reg [7:0] tWR_cnt;           // Write recovery
reg [7:0] tREFI_cnt;         // Refresh interval

// Ready signals (all timers expired = ready)
wire bank_ready [0:3];
assign bank_ready[0] = (tRCD_cnt[0] == 0) && (tRAS_cnt[0] == 0) && ...;
```

### 3.2 Command-Ready Check

```verilog
// Command can be issued only when all timing constraints are met
wire can_activate = (state == S_IDLE) && (tRRD_cnt == 0) && bank_precharged[bank_sel];
wire can_read     = (state == S_ACTIVE) && (tRCD_cnt[bank_sel] == 0);
wire can_write    = (state == S_ACTIVE) && (tRCD_cnt[bank_sel] == 0);
wire can_precharge = (tRAS_cnt[bank_sel] == 0) && (tWR_cnt == 0);
```

---

## 4. Data Path Patterns

### 4.1 Bidirectional Data Bus

```verilog
// Tristate control for DB[15:0]
reg        db_oe;        // output enable
reg [15:0] db_out;       // output data
wire [15:0] db_in;       // input data

assign dram_db = db_oe ? db_out : 16'bz;
assign db_in   = dram_db;
```

### 4.2 DQS Generation (DDR)

```verilog
// Read: DQS is edge-aligned with data (from DRAM)
// Write: DQS is center-aligned (90° shifted by controller)

// Write DQS generation
reg dqs_oe;
reg dqs_out;

// DQS toggles at clock frequency during write
always @(posedge clk or negedge clk) begin
    if (write_active && dqs_oe)
        dqs_out <= ~dqs_out;
end

// Differential DQS
assign dram_dqs   = dqs_oe ? dqs_out  : 1'bz;
assign dram_dqs_n = dqs_oe ? ~dqs_out : 1'bz;
```

### 4.3 Read Data Capture

```verilog
// Capture read data on both edges of DQS
reg [7:0] rd_data_rise;
reg [7:0] rd_data_fall;

always @(posedge dram_dqs) rd_data_rise <= dram_db[7:0];
always @(negedge dram_dqs) rd_data_fall <= dram_db[7:0];
```

---

## 5. RPC-Specific Patterns

### 5.1 Parallel Command Encoding

RPC DRAM의 Parallel command는 DB[15:0]을 통해 한 클럭에 전송:

```verilog
// Command encoding (Table 7-1)
function [15:0] encode_parallel_cmd;
    input [3:0] cmd_type;
    input [1:0] bank;
    input [11:0] row_addr;
    input [9:4] col_addr;
    input [5:0] burst_count;
    begin
        case (cmd_type)
            CMD_ACT: encode_parallel_cmd = {row_addr[11:4], bank, 2'b10, row_addr[3:0], 1'b1};
            CMD_RD:  encode_parallel_cmd = {col_addr[6:4], 1'bx, burst_count, bank, 3'b000, 1'b0};
            CMD_WR:  encode_parallel_cmd = {col_addr[6:4], 1'bx, burst_count, bank, 3'b001, 1'b0};
            CMD_PRE: encode_parallel_cmd = {12'bx, bank[1:0], 1'b1, 1'b0, 1'b0};
            // ...
        endcase
    end
endfunction
```

### 5.2 Serial Command via STB

RPC DRAM의 STB 핀을 통한 16-bit 직렬 커맨드:

```verilog
// Serial packet shift register (16 bits via STB pin)
reg [15:0] serial_shift;
reg [3:0]  serial_cnt;

// STB is DDR-sampled (both edges)
// 8 clock cycles = 16 bits
always @(posedge clk) begin
    if (serial_active) begin
        dram_stb <= serial_shift[15 - serial_cnt*2];
        serial_cnt <= serial_cnt + 1;
    end
end
```

### 5.3 Request Packet Timing

```
STB Low (2 tCK before) → CS# Low → DB[15:0] = Command → CS# High
                                     tCSS        tCSH
```

---

## 6. RPC DRAM Bank State Tracking

```verilog
// Per-bank state tracking
reg [2:0] bank_state [0:3];

localparam BK_IDLE       = 3'b000;
localparam BK_ACTIVATING = 3'b001;
localparam BK_ACTIVE     = 3'b010;
localparam BK_READING    = 3'b011;
localparam BK_WRITING    = 3'b100;
localparam BK_PRECHARGING = 3'b101;

wire [3:0] bank_idle     = {bank_state[3]==BK_IDLE, bank_state[2]==BK_IDLE,
                             bank_state[1]==BK_IDLE, bank_state[0]==BK_IDLE};
wire all_banks_idle = &bank_idle;
```

---

## 7. Refresh Priority Pattern

```verilog
// Refresh has priority over normal commands
// Refresh request asserts when tREFI counter expires
reg refresh_pending;

always @(posedge clk) begin
    if (refi_cnt == 0)
        refresh_pending <= 1;
    else if (refresh_done)
        refresh_pending <= 0;
end

// Command arbitration
wire issue_refresh = refresh_pending && all_banks_idle;
wire issue_user_cmd = usr_cmd_valid && !refresh_pending;
```
