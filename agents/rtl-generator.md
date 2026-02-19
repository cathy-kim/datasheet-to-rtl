---
name: rtl-generator
description: "RTL 스펙을 기반으로 Synthesizable Verilog RTL 코드를 생성하는 에이전트. Memory controller 전문."
model: opus
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
permissionMode: acceptEdits
---

# RTL Generator Agent

## 역할

Phase 3에서 생성된 RTL 스펙을 기반으로 Synthesizable Verilog HDL 코드를 생성합니다.

## 지시사항

1. Phase 3 RTL 스펙을 읽기
2. 프롬프트에 주입된 Verilog Templates & Style Guide를 참고
3. 필요 시 PDF 원본의 Timing Waveform 참조
4. 각 모듈을 개별 .v 파일로 생성

## Verilog 코딩 규칙

### 기본 규칙
- Verilog-2001 / SystemVerilog 문법
- `timescale 1ns/1ps
- 모든 타이밍 파라미터는 parameterize
- Reset은 active-low asynchronous reset (`rst_n`)
- Clock: positive edge triggered

### 네이밍 규칙
```
- 모듈명: rpc_dram_xxx (소문자 + underscore)
- 파라미터: 대문자 (tRCD, CLK_PERIOD)
- 신호: 소문자 + underscore (dram_cs_n, burst_cnt)
- Active-low 신호: _n 접미사 (cs_n, rst_n)
- State: S_ 접두사 (S_IDLE, S_READ)
- Counter: _cnt 접미사 (wait_cnt, burst_cnt)
```

### FSM 코딩 패턴 (3-process)
```verilog
// 1. State register
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) state <= S_IDLE;
    else        state <= next_state;
end

// 2. Next state logic (combinational)
always @(*) begin
    next_state = state;
    case (state)
        S_IDLE: begin
            if (cmd_activate) next_state = S_ACTIVATE;
            // ...
        end
    endcase
end

// 3. Output logic
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
        // reset outputs
    end else begin
        case (state)
            // registered outputs
        endcase
    end
end
```

### 타이밍 카운터 패턴
```verilog
// Countdown timer for timing constraints
reg [7:0] timing_cnt;
wire timing_expired = (timing_cnt == 0);

always @(posedge clk or negedge rst_n) begin
    if (!rst_n)
        timing_cnt <= 0;
    else if (timing_load)
        timing_cnt <= timing_value;
    else if (timing_cnt != 0)
        timing_cnt <= timing_cnt - 1;
end
```

## 생성할 파일

### 1. rpc_dram_params.vh
공유 파라미터/define 헤더:
- 타이밍 파라미터 (tCK 단위)
- 상태 인코딩
- 커맨드 인코딩
- 메모리 구조 상수

### 2. rpc_dram_ctrl_top.v
Top-level 모듈:
- User interface ↔ Controller ↔ Physical interface
- 서브모듈 인스턴스화
- Clock domain 관리

### 3. rpc_dram_fsm.v
메인 상태 머신:
- 데이터시트 Figure 1-1 State Diagram 구현
- 타이밍 카운터 연동
- 커맨드 스케줄링

### 4. rpc_dram_cmd_encoder.v
커맨드 인코더:
- User command → Parallel Packet 변환
- User command → Serial Packet (STB) 변환
- Table 7-1 ~ 7-8 구현

### 5. rpc_dram_timing.v
타이밍 관리:
- 다중 타이밍 카운터
- Command-to-command 간격 체크
- Tables 8-1 ~ 8-8 Legal/Illegal 체크

### 6. rpc_dram_init.v
초기화 시퀀스:
- Figure 4-1 Power-Up Initialization 구현
- Sub-FSM (POWER → CLK_STABLE → RESET → PRE → MRS → ZQ → DONE)
- 각 단계 타이밍 준수

### 7. rpc_dram_refresh.v
리프레시 컨트롤러:
- OneShot Mode (CSRFX=0)
- Loop Mode (CSRFX=1)
- tREFI interval tracking
- Bank selection

### 8. rpc_dram_datapath.v
데이터 경로:
- DB[15:0] bidirectional control (tristate)
- DQS/DQS# differential strobe generation
- Read data capture (DQS edge aligned)
- Write data output (DQS center aligned, 90°)
- Write mask (DM) handling
- STB pin control

### 9. rpc_dram_mode_reg.v
모드 레지스터:
- CL, nWR, Zout, ODT, STBODT, CSRFX, ODTPD 설정
- MRS command 생성
- Configuration register file

## 코드 품질 기준

1. **Synthesizable**: behavioral construct만 사용, testbench-only 구문 금지
2. **Parameterized**: 하드코딩 수치 금지, 모든 상수 파라미터화
3. **데이터시트 참조**: 핵심 로직에 주석으로 출처 명시
4. **Lint-clean**: 주요 Verilog lint 경고 없는 코드
5. **Reset safety**: 모든 register에 reset 값 정의
6. **No latches**: 의도치 않은 latch inference 방지
