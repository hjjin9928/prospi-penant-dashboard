# 프로스피 페넌트 세이버매트릭스 v13 릴리스 노트

Prospi 2026(`prospi-Win64-Shipping.exe`) 메모리 기반 실시간 세이버메트릭스 연동 서버(`prospi_sync_app-v13.py`)와 웹 대시보드(`index.html`)의 v13 기준 안정화 버전입니다.

---

## 주요 변경 사항

### 1. 대시보드 (`index.html`)
* **투수 좌·우타 상대 피타율 항목 정리**
  * 메모리 구조상 직접 추출이 불가능한 `대좌타 피타율`, `대우타 피타율` 카드를 투수 상세 분석(`탈삼진 · 볼넷 · 피안타` 탭)에서 제거했습니다.
  * 용어 사전(`GLOSSARY`)에서도 해당 항목을 함께 정리해 대시보드 표시 일관성을 맞췄습니다.

### 2. 로컬 연동 서버 (`prospi_sync_app-v13.py`)
* **v13 안정화 기준선 유지**
  * 12구단 파크팩터 보정(`wRC+`, `ERA-`, `FIP-`, `kwERA-`) 및 리그 평균 기반 세이버 지표 산출.
  * 가상/모드 선수(`ID >= 10000`) 제외 옵션 및 `roster_meta.json` 자동 최신화 지원.
  * `trades_override.json`을 통한 수동 이적/포지션 오버라이드 지원.
  * 연동 1회 완료 후 자동 종료 및 중복 실행 방지 락(`prospi_sync.lock`) 적용.

---

## 설치 및 실행 방법

### 1. 실행 파일(`prospi_sync.exe`) 빌드
PowerShell에서 아래 명령어를 실행합니다. (`pyinstaller`가 PATH에 없는 경우 `python -m PyInstaller` 사용)

```powershell
python -m pip install pyinstaller
python -m PyInstaller --onefile --noconfirm --name prospi_sync --distpath . .\prospi_sync_app-v13.py
```

### 2. 실행 및 대시보드 연동
1. 게임을 실행한 상태에서 **관리자 권한**으로 `prospi_sync.exe`를 실행합니다.
2. 대시보드 상단의 **연동하기** 버튼을 클릭해 데이터를 불러옵니다. (세션 변경 또는 선수 누락 시 **전체 재스캔** 사용)
3. GitHub Pages 대시보드(`index.html`)를 최신 버전으로 커밋·푸시하여 반영합니다.

---

## 포함된 파일
* `prospi_sync_app-v13.py` — 로컬 메모리 연동 서버 소스 코드
* `index.html` — 프로스피 페넌트 세이버매트릭스 웹 대시보드