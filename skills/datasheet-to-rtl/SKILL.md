---
name: datasheet-to-rtl
description: "Memory datasheet PDF를 읽고 RTL/Verilog 코드를 생성하는 멀티 에이전트 시스템. Use when datasheet, RTL, Verilog, memory controller, 메모리 컨트롤러, DRAM, hardware code, 하드웨어, 데이터시트, HDL, testbench."
userInvocable: true
argument-hint: "<pdf-path> [--phase 1-5] [--project-name name]"
---

# Datasheet-to-RTL Generator

> Memory Datasheet PDF를 분석하여 RTL(Verilog) Memory Controller 코드를 자동 생성하는 Multi-Agent Pipeline

**Version**: 1.0.0

---

## Pipeline Overview

```
Phase 1: READ       → PDF 정독 + 구조화된 데이터시트 분석
Phase 2: VERIFY     → Q&A 기반 이해도 검증 + Pass Rate 측정
Phase 3: CLASSIFY   → RTL 생성을 위한 구조화 스펙 변환
Phase 4: GENERATE   → Verilog RTL 코드 생성
Phase 5: TESTBENCH  → 검증용 테스트벤치 생성
```

---

## 인자 파싱

`$ARGUMENTS`에서 PDF 경로, 옵션을 추출합니다.

- **PDF 경로**: 첫 번째 인자 (필수). 존재 확인.
- **--phase N**: 특정 Phase부터 시작 (이전 Phase 결과 필요)
- **--project-name**: 프로젝트명 (기본값: PDF 파일명에서 추출)

PDF 경로가 없으면 AskUserQuestion으로 PDF 파일 경로를 요청하세요.

---

## 출력 디렉토리

Phase 1 시작 전에 출력 디렉토리를 생성합니다:

```bash
mkdir -p ~/rtl-output/{project_name}_{YYYYMMDD}/
mkdir -p ~/rtl-output/{project_name}_{YYYYMMDD}/04_rtl/
mkdir -p ~/rtl-output/{project_name}_{YYYYMMDD}/05_testbench/
```

---

## 사전 준비: 레퍼런스 로드

Phase 실행 전에 이 Skill의 references/ 디렉토리에서 가이드 문서를 미리 Read합니다:

1. `references/timing-extraction-guide.md` → `{timing_guide}` 변수로 사용
2. `references/rtl-patterns.md` → `{rtl_patterns}` 변수로 사용
3. `references/verilog-templates.md` → `{verilog_templates}` 변수로 사용

각 Phase의 에이전트 프롬프트에 필요한 레퍼런스 내용을 직접 주입합니다.

---

## Phase 1: READ (데이터시트 분석)

Task 도구로 `datasheet-reader` 에이전트에게 위임합니다.

**프롬프트에 포함할 정보:**
1. PDF 파일의 절대 경로
2. 출력 파일 경로: `~/rtl-output/{dir}/01_datasheet_analysis.md`
3. timing-extraction-guide.md 내용 (직접 주입)

**Task 호출:**

```
Task({
  subagent_type: "datasheet-reader",
  description: "Datasheet PDF 분석",
  prompt: "다음 메모리 데이터시트 PDF를 정독하고 구조화된 분석 문서를 생성하세요.

PDF 경로: {pdf_path}

=== Timing Extraction Guide ===
{timing_guide 내용 주입}
=== 끝 ===

출력 파일: ~/rtl-output/{dir}/01_datasheet_analysis.md

다음 항목을 반드시 추출하세요:
1. Device Overview (메모리 타입, 용량, 버스 폭, 뱅크 수, 어드레싱)
2. Pin Description (모든 신호 정의, 방향, 특성)
3. State Machine (모든 상태 + 전이 조건, Figure에서 추출)
4. Command Truth Tables (Parallel/Serial Packet, MRS, 모든 테이블)
5. Timing Parameters (AC/DC 파라미터 전체, Table 11-3 등)
6. Power-Up Initialization Sequence (단계별)
7. Refresh Modes (One Shot, Loop Mode)
8. Burst Read/Write Cycle 상세
9. Mode Register Set 비트 필드 정의

PDF는 20페이지씩 읽어야 하므로 모든 페이지를 순차적으로 Read하세요."
})
```

**Phase 1 완료 후:**
- 생성된 `01_datasheet_analysis.md`를 Read하여 내용 확인
- 사용자에게 핵심 스펙 요약 제시 (device type, capacity, freq, key timing params)
- AskUserQuestion으로 추가 분석 필요 여부 확인

---

## Phase 2: VERIFY (이해도 검증)

Task 도구로 `datasheet-verifier` 에이전트에게 위임합니다.

**프롬프트에 포함할 정보:**
1. PDF 파일의 절대 경로
2. Phase 1 분석 전문
3. 출력 파일 경로: `~/rtl-output/{dir}/02_verification_qa.md`

**Task 호출:**

```
Task({
  subagent_type: "datasheet-verifier",
  description: "데이터시트 이해도 검증",
  prompt: "Phase 1 분석 결과를 기반으로 데이터시트 이해도를 검증하는 Q&A를 생성하고 자체 평가하세요.

PDF 경로: {pdf_path}

=== Phase 1 분석 ===
{01_datasheet_analysis.md 전문}
=== 끝 ===

반드시 PDF 원본도 직접 Read하여 원문과 대조 검증하세요.
출력 파일: ~/rtl-output/{dir}/02_verification_qa.md

다음 카테고리별 질문을 생성하고 답변 + Pass/Fail 판정:
1. Timing Constraints (10문항) - 타이밍 파라미터 정확성
2. Command Sequences (10문항) - 커맨드 시퀀스 정확성
3. State Transitions (10문항) - 상태 전이 정확성
4. Protocol Details (5문항) - 프로토콜 세부사항
5. Initialization (5문항) - 초기화 시퀀스

총 40문항, 각 문항 Pass/Fail 판정 후 카테고리별/전체 Pass Rate 산출.
Pass Rate 90% 미만 시 실패한 항목에 대한 교정 내용 포함."
})
```

**Phase 2 완료 후:**
- Pass Rate를 사용자에게 보고
- 90% 미만이면 경고 + 실패 카테고리 안내
- AskUserQuestion으로 진행 여부 확인 (재분석 or 계속)

---

## Phase 3: CLASSIFY (RTL 스펙 변환)

Task 도구로 `rtl-classifier` 에이전트에게 위임합니다.

**프롬프트에 포함할 정보:**
1. PDF 파일의 절대 경로
2. Phase 1 분석 전문
3. Phase 2 검증 결과 (교정 사항 포함)
4. 출력 파일 경로: `~/rtl-output/{dir}/03_rtl_specification.md`

**Task 호출:**

```
Task({
  subagent_type: "rtl-classifier",
  description: "RTL 스펙 변환",
  prompt: "데이터시트 분석 결과를 RTL 생성에 적합한 구조화된 스펙으로 변환하세요.

PDF 경로: {pdf_path}

=== Phase 1 분석 ===
{01_datasheet_analysis.md 전문}
=== 끝 ===

=== Phase 2 검증 (교정 포함) ===
{02_verification_qa.md 전문}
=== 끝 ===

=== RTL Design Patterns ===
{rtl_patterns 내용 주입}
=== 끝 ===
출력 파일: ~/rtl-output/{dir}/03_rtl_specification.md

다음을 포함하는 RTL-ready 스펙을 생성하세요:
1. Module Interface (포트 리스트, 파라미터)
2. FSM Definition (상태 인코딩, 전이 테이블, Verilog-ready)
3. Timing Parameters (Verilog parameter 형태, 단위 변환)
4. Command Decoder Logic (opcode → action 매핑)
5. Data Path Description (read/write path, DQS 제어)
6. Initialization Sequence (FSM 기반 단계별 시퀀스)
7. Refresh Controller Spec
8. Mode Register Bit Fields (parameter화)
9. Module Hierarchy (top → sub-module 구조)"
})
```

**Phase 3 완료 후:**
- 모듈 계층 구조를 사용자에게 트리 형태로 제시
- AskUserQuestion으로 모듈 구조 승인 or 수정 요청

---

## Phase 4: GENERATE (Verilog RTL 생성)

Task 도구로 `rtl-generator` 에이전트에게 위임합니다.

**프롬프트에 포함할 정보:**
1. PDF 파일의 절대 경로
2. Phase 3 RTL 스펙 전문
3. 출력 디렉토리: `~/rtl-output/{dir}/04_rtl/`

**Task 호출:**

```
Task({
  subagent_type: "rtl-generator",
  description: "Verilog RTL 코드 생성",
  prompt: "RTL 스펙을 기반으로 Verilog RTL 코드를 생성하세요.

PDF 경로: {pdf_path}

=== Phase 3 RTL 스펙 ===
{03_rtl_specification.md 전문}
=== 끝 ===

=== Verilog Templates & Style Guide ===
{verilog_templates 내용 주입}
=== 끝 ===
출력 디렉토리: ~/rtl-output/{dir}/04_rtl/

다음 파일을 생성하세요:
1. rpc_dram_ctrl_top.v       - Top-level controller
2. rpc_dram_fsm.v            - Main state machine
3. rpc_dram_cmd_encoder.v    - Command encoder (parallel/serial packet)
4. rpc_dram_timing.v         - Timing parameter & counter module
5. rpc_dram_init.v           - Power-up initialization sequence
6. rpc_dram_refresh.v        - Refresh controller
7. rpc_dram_datapath.v       - Data path (DQ, DQS control)
8. rpc_dram_mode_reg.v       - Mode register configuration
9. rpc_dram_params.vh        - Shared parameters/defines header

각 모듈:
- 명확한 포트 선언 (input/output/inout + 비트 폭)
- 타이밍 파라미터는 parameterize
- 데이터시트 참조 주석 (예: // See Table 11-3, tRCD = 13.75ns)
- Synthesizable RTL (behavioral 또는 RTL level)
- 원문의 타이밍 다이어그램 반영"
})
```

**Phase 4 완료 후:**
- 생성된 파일 목록을 사용자에게 제시
- 각 모듈의 간략 설명 포함
- AskUserQuestion으로 수정 필요 모듈 확인

---

## Phase 5: TESTBENCH (테스트벤치 생성)

Task 도구로 `testbench-generator` 에이전트에게 위임합니다.

**프롬프트에 포함할 정보:**
1. PDF 파일의 절대 경로
2. Phase 3 RTL 스펙
3. Phase 4 RTL 코드 전체 (모든 .v 파일 내용)
4. 출력 디렉토리: `~/rtl-output/{dir}/05_testbench/`

**Task 호출:**

```
Task({
  subagent_type: "testbench-generator",
  description: "테스트벤치 생성",
  prompt: "RTL 코드에 대한 검증용 테스트벤치를 생성하세요.

PDF 경로: {pdf_path}

=== Phase 3 RTL 스펙 ===
{03_rtl_specification.md 전문}
=== 끝 ===

=== Phase 4 RTL 파일 목록 및 내용 ===
{04_rtl/ 디렉토리의 모든 .v 파일 내용}
=== 끝 ===

=== Verilog Templates & Testbench Patterns ===
{verilog_templates 내용 주입}
=== 끝 ===
출력 디렉토리: ~/rtl-output/{dir}/05_testbench/

다음 테스트벤치를 생성하세요:
1. tb_rpc_dram_top.v          - Top-level integration test
2. tb_power_up_init.v         - Power-up initialization sequence 검증
3. tb_burst_read.v            - Burst Read cycle 검증
4. tb_burst_write.v           - Burst Write cycle 검증
5. tb_refresh.v               - Refresh (OneShot + Loop) 검증
6. tb_mode_register.v         - MRS command 검증
7. tb_command_sequence.v      - Command-to-command timing 검증
8. tb_toggle_rw.v             - Toggle Read/Write 검증
9. run_all.sh                 - 시뮬레이션 실행 스크립트 (iverilog/vcs)

각 테스트벤치:
- Clock generation (800MHz differential CLK/CLK#)
- 타이밍 파라미터 기반 timing check
- 데이터시트의 Timing Waveform (Section 12) 참조
- Self-checking with $display / $error
- Golden reference waveform과 비교"
})
```

**Phase 5 완료 후:**
- 생성된 테스트벤치 목록 제시
- 시뮬레이션 실행 방법 안내
- 전체 Pipeline 결과 요약

---

## Phase 간 진행 규칙

1. **순차 실행**: Phase N+1은 Phase N 완료 후에만 시작
2. **Gate Check**: Phase 2의 Pass Rate < 90%이면 Phase 1 재실행 고려
3. **사용자 승인**: Phase 3 완료 후 모듈 구조 승인 필수
4. **컨텍스트 전달**: 각 Phase 결과를 다음 Phase에 전문 전달
5. **중단 재개**: `--phase N` 옵션으로 특정 Phase부터 재개 가능

---

## 주의사항

1. **PDF 페이지 제한**: Read 도구는 PDF를 최대 20페이지씩 읽으므로, 에이전트에게 안내
2. **타이밍 단위**: ns, ps, tCK 등 단위 혼용 주의. Verilog에서는 `timescale` 사용
3. **데이터시트 버전**: 분석 시 Rev, Date 기록
4. **Synthesizability**: 생성 코드는 FPGA/ASIC synthesizable이어야 함
5. **에이전트 역할 분리**: 각 에이전트는 자기 Phase만 수행, 다른 Phase 작업 금지

---

## 참조 문서

상세 가이드는 references/ 참조:

- [Timing Extraction Guide](references/timing-extraction-guide.md) -- 타이밍 파라미터 추출 프레임워크
- [RTL Patterns](references/rtl-patterns.md) -- Memory Controller RTL 설계 패턴
- [Verilog Templates](references/verilog-templates.md) -- Verilog 코딩 스타일 + 테스트벤치 패턴
