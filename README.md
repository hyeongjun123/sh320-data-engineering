# sh320-data-engineering

## 맞춤형 수학 문제 플랫폼 프로토타입

이 저장소에는 팀 프로젝트용으로 간단히 구현한 맞춤형 수학 문제 생성 플랫폼의 프론트엔드와 백엔드 프로토타입이 포함되어 있습니다.

### 구성
- **backend**: Flask 기반 API 서버. 진단 스냅샷, 문제 추천 등을 메모리 데이터로 제공하며 `frontend` 폴더의 정적 파일도 서빙합니다.
- **frontend**: 단일 HTML 페이지로 구성된 대시보드. 로그인 후 맞춤형 정보, 문제 리스트, 스냅샷 히스토리를 확인할 수 있습니다.

### 실행 방법
1. 가상환경을 생성하고 의존성을 설치합니다.
   ```bash
   cd backend
   python -m venv .venv
   source .venv/bin/activate  # Windows에서는 .venv\\Scripts\\activate
   pip install -r requirements.txt
   ```
2. Flask 개발 서버를 실행합니다.
   ```bash
   flask --app app run --debug
   ```
3. 브라우저에서 [http://localhost:5000](http://localhost:5000)을 열어 프론트엔드를 확인합니다.

### 데모 계정
현재는 다음 두 명의 학습자를 데모 계정으로 제공합니다.
- `hana`
- `minsu`

해당 아이디로 로그인하면 AI 분석 결과와 맞춤형 문제 리스트, 스냅샷 히스토리를 확인할 수 있습니다.

### 참고: 파일 보기
GitHub나 다른 도구에서 변경 사항(diff)을 볼 때는 각 행이 `+` 기호로 시작할 수 있습니다. 이는 새로 추가된 줄을 의미하는 표시일 뿐 실제 파일에는 포함되지 않습니다. 실제 내용을 확인하려면 저장소를 내려받아 편집기에서 파일을 열거나, GitHub 페이지 상단의 **Raw** 버튼을 통해 원본 파일을 확인하세요.
