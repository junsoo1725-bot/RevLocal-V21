# RevLocal V21

### AI 기반 엔지니어링 도면 개정 비교·검토 시스템

폐쇄망을 포함한 제한된 네트워크 환경에서 개정 전후 도면을 비교하고, 변경 후보를 검토하며, 시각적 근거를 포함한 보고서를 작성하도록 지원하는 로컬 중심 데스크톱 애플리케이션입니다.

**기술 포트폴리오 · 사내 업무용 프로그램 · 문서 공개 전용**

[English](README.md) · [시스템 아키텍처](docs/ARCHITECTURE.md) · [기술 문제 해결 사례](docs/ENGINEERING_CASE_STUDIES.md) · [검증 결과](docs/VALIDATION.md)

> 본 저장소는 실제 사내 업무용 애플리케이션의 기술적 설계와 개발 경험을 소개합니다. 구현 소스, 실제 도면, 학습 가중치, 실행 파일, 운영 설정 및 조직별 업무 규칙은 포함하지 않습니다.

## 1. 해결하려는 문제

도면 개정 검토는 단순 이미지 차분만으로 해결하기 어렵습니다. 도면 회전, 스캔 품질, 잘못 읽힌 식별정보, 문자와 치수선의 중첩 등으로 인해 오탐지와 잘못된 전후 연결이 발생할 수 있습니다. 개정 기호를 찾더라도 그 기호 주변의 어떤 내용이 실제로 변경되었는지는 별도로 검토해야 합니다.

RevLocal은 문서 준비부터 AI 인식, 전후 도면 정합, 후보 검증, 사용자 검토, 근거 저장 및 Excel 보고서 생성까지를 하나의 작업 흐름으로 연결합니다. 최종 판단은 엔지니어가 담당하며 AI는 검토를 보조합니다.

## 2. 핵심 기능

| 분야 | 구현 방향 |
| --- | --- |
| PDF 처리 | 원문 텍스트 활용, 래스터화, 회전·스캔 보정 및 구조 확인 |
| 도면 매칭 | 식별정보와 구조에 기반한 연결, 미확정 쌍의 수동 검토 |
| AI 인식 | YOLO 기반 개정 기호 위치 검출, PaddleOCR/eDOCr2 기반 문자 인식 |
| 비교 분석 | 이미지 정합, 주변 영역 및 후보 문자 비교, 검토 근거 생성 |
| 검토 UI | 전후 비교, 확대·이동, 편집, 확정·보류, 캡쳐, Undo/Redo |
| Excel 보고서 | 열 구성 편집, 변경 내용과 시각적 근거, 선택 가능한 진단 자료 |
| 성능 최적화 | 가용 VRAM 기반 배치, 동일 입력 OCR 재사용, 제한된 CPU 사전 준비 |
| 오프라인 배포 | Windows EXE, WSL 환경 재사용, SHA256 검증, 소스 백업 및 이어하기 |

## 3. 전체 처리 흐름

```mermaid
flowchart TD
    A[개정 전후 PDF] --> B[문서 준비 및 식별]
    B --> C{유효한 연결인가?}
    C -->|확인| D[정합 및 AI 인식]
    C -->|미확정| E[수동 연결 검토]
    E -->|검증된 연결| D
    D --> F[변경 후보 및 근거]
    F --> G[엔지니어 검토]
    G --> H[Excel 보고서]
    R[로컬 자원 관리] -.-> D
```

실제 조직별 도면 판정 규칙, 가중치, 임계값 및 운영 설정은 공개하지 않았습니다.

## 4. 기술적 성과와 검증 범위

| 개선 항목 | 확인된 결과 |
| --- | --- |
| 동일 입력 재사용 | 결정론적 모의 OCR 시험에서 PaddleOCR 입력 210→120건(42.9% 감소), eDOCr2 입력 38→35건(7.9% 감소). 기록된 출력 동일 |
| 저사양 GPU 대응 | TensorFlow 메모리 오류를 재현한 모의시험에서 배치 2→1 축소 및 출력 순서 유지 확인 |
| 개발 회귀시험 | GPU 호환성 수정 시 신규 Python 시험 16개, 기존 49개, Go 시험 패키지 4개 통과 |
| 오프라인 설치 | 신규 Windows 시험 환경에서 WSL 가져오기, CUDA 및 YOLO 실제 검사 통과. 후속 OCR 메모리 오류로 중단되어 개선 수행 |
| 데스크톱 호환성 | 기존 설치 환경에서 Shift+Space 한글 전환 및 기존 창 표시 방식 복원 확인 |

OCR 입력 감소는 실제 GPU 처리시간 단축이나 OCR 정확도 향상 수치가 아닙니다. 저사양 GPU에서의 최종 OCR 추론과 신규 PC 전체 설치 완료는 제공된 기록으로 검증되지 않았습니다. 자세한 내용은 [검증 문서](docs/VALIDATION.md)를 참고하십시오.

## 5. 주요 기술 스택

Python, PySide6/Qt, PyMuPDF, OpenCV, NumPy, Ultralytics YOLO, PyTorch, PaddleOCR/PaddlePaddle, eDOCr2/TensorFlow, NVIDIA CUDA, openpyxl, Windows, WSL2/WSLg, Ubuntu, Go, PowerShell, IBus.

## 6. 기술 문서

심화 문서는 영문으로 작성했으며 다음 내용을 다룹니다.

| 문서 | 설명 |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | 구성요소, 처리 경계 및 작업 상태 설계 |
| [AI Pipeline](docs/AI_PIPELINE.md) | 인식과 정합, 변경 후보 및 사용자 확인 |
| [Performance](docs/PERFORMANCE.md) | GPU 메모리, 캐시, 배치 및 성능 측정 |
| [Offline Deployment](docs/OFFLINE_DEPLOYMENT.md) | 신규 PC 설치 및 장애 대응 |
| [Engineering Case Studies](docs/ENGINEERING_CASE_STUDIES.md) | 실제 발생한 문제와 개선 방식, 설계 트레이드오프 |
| [Development History](docs/DEVELOPMENT_HISTORY.md) | 분석 엔진부터 통합 배포까지의 발전 과정 |
| [Validation](docs/VALIDATION.md) | 실제 시험·모의시험 및 미검증 사항 구분 |
| [Rights and Scope](docs/RIGHTS_AND_SCOPE.md) | 문서 공개 범위와 제3자 권리 |

## 7. 공개 범위

이 저장소는 소스코드 공개나 프로그램 배포를 목적으로 하지 않습니다. 조직의 내부 자료, 업무 판단 기준 및 실제 운영 결과를 제외하고 기술적 접근과 검증 결과의 집계만 설명합니다. 별도의 오픈소스 라이선스를 부여하지 않으며, 제3자 기술의 권리 및 사용 조건은 각 권리자에게 따릅니다.
