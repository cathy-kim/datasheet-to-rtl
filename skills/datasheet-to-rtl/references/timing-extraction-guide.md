# Timing Extraction Guide

> 메모리 데이터시트에서 RTL 설계에 필요한 타이밍 파라미터를 추출하는 프레임워크

---

## 추출 우선순위

### Tier 1: Critical (없으면 동작 불가)

| Category | Parameters | Source |
|----------|-----------|--------|
| Row Timing | tRCD, tRP, tRC, tRAS | AC Parameters Table |
| Column Timing | CL (CAS Latency), WL (Write Latency) | MRS Truth Table + AC Params |
| Refresh | tREFI, tRFQSd, tRFQSL | AC Parameters Table |
| Init | tRESET, tCSS, tMOD, tZQINIT | AC Parameters Table |
| Clock | tCK(avg), CLK frequency | Product Info Table |

### Tier 2: Important (기능에 영향)

| Category | Parameters | Source |
|----------|-----------|--------|
| Inter-command | tRRD, tWR, tPPD | AC Parameters Table |
| Data Strobe | tDOSCK, tDQSS, tDS, tDH | AC Parameters Table |
| Setup/Hold | tIS, tIH, tIS_STB, tIH_STB | AC Parameters Table |
| Calibration | tZQCL, tZQCS, tZQRESET | AC Parameters Table |
| Preamble | tWPRE, tWPST, tRPRE, tRPST | AC Parameters Table |

### Tier 3: Advanced (최적화에 필요)

| Category | Parameters | Source |
|----------|-----------|--------|
| Toggle | tRTW, tWTR (per CL) | AC Parameters Table |
| Power | tCKE, tDPD, tINIT | AC Parameters Table |
| Refresh Exit | tPXCSL, tCKSPE, tCKSPX | AC Parameters Table |
| Burst End | tBESL (Read/Write) | AC Parameters Table |

---

## 단위 변환 규칙

### ns → tCK 변환

```
tCK 값 = ceil(ns값 / tCK_period)

예: tRCD = 13.75ns, tCK = 1.25ns (800MHz)
    tRCD_tCK = ceil(13.75 / 1.25) = ceil(11.0) = 11 tCK
```

### CL 값에 따른 tCK 참조

| CL | Clock Freq | tCK |
|----|-----------|-----|
| 3 | 250 MHz | 4 ns |
| 8 | 400 MHz | 2.5 ns |
| 8 | 600 MHz | 1.667 ns |
| 10 | 667 MHz | 1.5 ns |
| 11 | 800 MHz | 1.25 ns |

### 단위 유의사항

- **ns**: 대부분의 row timing
- **ps**: setup/hold, data strobe 관련
- **tCK**: clock cycle 단위 (CL 값에 따라 절대시간 변동)
- **us**: reset, init, calibration, refresh
- **ms**: data retention (refresh 주기)

---

## 데이터시트 섹션별 추출 위치

### 1. Introduction (Section 1)
- Product Information (Table 1-1): 용량, 주파수, data rate
- Addressing (Table 1-2): banks, row/col address 비트
- Pin Description (Table 1-3): 모든 핀 정의

### 2. Functional Description (Section 2)
- Clocking/Timing: CLK 기본 동작
- Burst Read/Write: 전송 사이클 상세
- State descriptions: 각 상태 동작 조건

### 3. Command Description (Section 3)
- Addressing modes (Parallel vs Serial)
- STB pin protocol
- CAS Latency 설명
- Instruction Formats
- Burst Count

### 4. Power-Up Initialization (Section 4)
- 초기화 순서 (Figure 4-1)
- Reset Entry (Figure 4-2)

### 5. Refresh (Section 5)
- OneShot vs Loop mode
- tREFI intervals
- Entry/Exit 시퀀스 (Figures 5-1 ~ 5-6)

### 6. Packet Formats (Section 7)
- **Table 7-1**: Parallel Packet Command Truth Table (핵심!)
- **Table 7-2**: MRS Truth Table
- **Table 7-3**: Burst Count Truth Table
- **Table 7-4**: ZQCOP Truth Table
- **Table 7-5**: REFOP Truth Table
- **Table 7-6**: UTREN Truth Table
- **Table 7-7**: Serial Packet Truth Table (STB Pin)
- **Table 7-8**: Serial Utility Truth Table

### 7. Command-to-Command (Section 8)
- Tables 8-1 ~ 8-8: Legal/Illegal 매트릭스
- PAR↔SER, Same/Different Bank 조합

### 8. Electrical (Sections 9-11)
- Absolute Maximum Ratings (Table 9-1)
- Capacitance (Table 10-1)
- Operating Conditions (Table 11-1)
- DC Parameters (Table 11-2): IDD 전류 스펙
- **AC Parameters (Table 11-3)**: 핵심 타이밍 테이블

### 9. Timing Waveforms (Section 12)
- Figures 12-1 ~ 12-13: 각 동작의 타이밍 다이어그램
- RTL 검증의 Golden Reference

---

## 추출 검증 체크리스트

Phase 1 완료 시 다음 항목 확인:

```
□ Device Overview 완전 (Part#, Capacity, Freq, Voltage)
□ Addressing 완전 (Banks, Row/Col bits, Page size)
□ 핀 정의 전체 (DB, DQS, CLK, CS#, STB + power/ground)
□ State Machine 상태 목록 + 전이 조건
□ Parallel Command Truth Table (Table 7-1) 완전 복제
□ MRS bit field 정의 (CL, nWR, Zout, ODT, etc.)
□ AC Parameters (Table 11-3) 전체 (최소 30+ parameters)
□ Init sequence 단계별 (6 steps minimum)
□ Refresh modes (OneShot + Loop)
□ Command-to-Command rules (8 tables)
□ Burst Read/Write timing details
```
