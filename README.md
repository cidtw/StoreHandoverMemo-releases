# StoreHandoverMemo Releases

Public release binaries and update server for **StoreHandoverMemo (점포 인수인계 메모)**.

## Latest Release: v2.0.0 (2026-12-15)

- **File**: `StoreHandoverMemo_v2.0.0.exe` (Windows x64, standalone Rust/egui native binary, 9667584 bytes)
- **SHA-256**: `6d83d9ef489f0fa75ab3985ad44f86a38d67af99186dcfd76a3a10ef17f3ba7b`
- **Source Commit**: `c5bc69d` (`cidtw/StoreHandoverMemo`)
- **Download**: https://github.com/cidtw/StoreHandoverMemo-releases/releases/latest

### Highlights
- Rust / egui 네이티브 단일 실행 파일(약 9.7MB) 정식 전환 및 사이드바 UI 리뉴얼
- 기상청 API허브 주소 기반 점포 날씨 연동 및 수동/API 예보 병합 보호
- 신선품질 일일관리 지원(할인·폐기 엑셀 자동 분석 및 보고서 출처/수동 편집 보호)
- 캘린더·엑셀 근무표·RtoC 선도관리(v1.1.6 기준)·신선 민감품목 54종 키보드 탐색 지원
- v1.1.5 / v1.1.6 `handover_data.json` (스키마 v3) 양방향 호환