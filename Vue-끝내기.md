### 웹 서비스 개발 절차
요구사항 -> 서비스 기획 -> UI, UX 상세 설계 -=> GUI 디자인 -> 퍼블리싱 -> 백엔드 API 개발 -> 프런트엔드 개발 -> QA

#### env 파일 설정 방법
.env  
.env.development  
.env.production  
파일에 VUE_로 시작하는 설정들을 작성하면 됨
.env.development와 .env에 공통되는 환경변수가 존재한다면, env.development의 변수가 우선 적용됨  
.env.development(production)에 없는 변수가 .env에 존재한다면 그 변수 적용됨  