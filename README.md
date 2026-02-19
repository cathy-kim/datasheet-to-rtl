# datasheet-to-rtl

Memory Datasheet PDF를 분석하여 RTL(Verilog) Memory Controller 코드를 자동 생성하는 Claude Code Plugin.

## Pipeline

```
Phase 1: READ       → PDF 정독 + 구조화된 데이터시트 분석 (datasheet-reader agent)
Phase 2: VERIFY     → Q&A 기반 이해도 검증 + Pass Rate (datasheet-verifier agent)
Phase 3: CLASSIFY   → RTL 생성을 위한 구조화 스펙 변환 (rtl-classifier agent)
Phase 4: GENERATE   → Synthesizable Verilog RTL 코드 생성 (rtl-generator agent)
Phase 5: TESTBENCH  → Self-checking 테스트벤치 생성 (testbench-generator agent)
```

## Install

```bash
claude plugin add /path/to/datasheet-to-rtl-plugin
```

Or from GitHub:
```bash
claude plugin add github:username/datasheet-to-rtl
```

## Usage

```
/datasheet-to-rtl /path/to/memory-datasheet.pdf
```

Or in conversation:
```
이 데이터시트로 RTL 코드 만들어줘: /path/to/datasheet.pdf
```

## Output

```
~/rtl-output/{project}_{date}/
├── 01_datasheet_analysis.md    # 구조화된 데이터시트 분석
├── 02_verification_qa.md       # 40문항 Q&A 검증 (Pass Rate)
├── 03_rtl_specification.md     # RTL-ready 설계 스펙
├── 04_rtl/                     # Verilog RTL 코드 (9 files)
│   ├── rpc_dram_params.vh
│   ├── rpc_dram_ctrl_top.v
│   ├── rpc_dram_fsm.v
│   ├── rpc_dram_cmd_encoder.v
│   ├── rpc_dram_timing.v
│   ├── rpc_dram_init.v
│   ├── rpc_dram_refresh.v
│   ├── rpc_dram_datapath.v
│   └── rpc_dram_mode_reg.v
└── 05_testbench/               # 테스트벤치 (8 TBs + run script)
    ├── tb_rpc_dram_top.v
    ├── tb_power_up_init.v
    ├── tb_burst_read.v
    ├── tb_burst_write.v
    ├── tb_refresh.v
    ├── tb_mode_register.v
    ├── tb_command_sequence.v
    ├── tb_toggle_rw.v
    └── run_all.sh
```

## Plugin Structure

```
datasheet-to-rtl-plugin/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── datasheet-to-rtl/
│       ├── SKILL.md                        # Main orchestrator
│       └── references/
│           ├── timing-extraction-guide.md  # Timing parameter extraction framework
│           ├── rtl-patterns.md             # Memory controller RTL design patterns
│           └── verilog-templates.md        # Verilog coding style & templates
├── agents/
│   ├── datasheet-reader.md                 # Phase 1: PDF analysis
│   ├── datasheet-verifier.md               # Phase 2: Q&A verification
│   ├── rtl-classifier.md                   # Phase 3: RTL spec conversion
│   ├── rtl-generator.md                    # Phase 4: Verilog generation
│   └── testbench-generator.md              # Phase 5: Testbench generation
└── README.md
```

## Supported Memory Types

Currently optimized for:
- RPC DRAM (Etron Technology EM6GA16L series)
- DDR3/DDR3L-like signaling

Architecture is extensible to other memory types (DDR4, LPDDR, HBM) by modifying the reference documents.

## License

MIT
