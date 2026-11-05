# DGJS 유지보수 문의 게시판

가상의 SI/SM 업체에서 행정 기관 사이트의 **유지보수 문의를 접수하고 처리하는 웹 게시판**입니다.
Spring Boot + Thymeleaf 기반이며, 사용자(USER)가 문의를 등록하면 관리자(ADMIN)가 답변과 처리 상태를 관리합니다. 같은 화면에서도 로그인한 역할에 따라 보이는 정보와 기능이 달라집니다.

[![Figma](https://img.shields.io/badge/Figma-UI_설계-F24E1E?logo=figma&logoColor=white)](https://www.figma.com/design/PeDdMxhSHHECdbDQ9wDwH9/%EC%9B%B9-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D)

## 스크린샷

| 로그인 | 메인 (문의 목록 · 검색) |
|:---:|:---:|
| <img src="docs/screenshots/01_login.png" width="420"> | <img src="docs/screenshots/02_main.png" width="420"> |

| 상세 (USER: 수정 · 삭제) | 상세 (ADMIN: 답변 확인) |
|:---:|:---:|
| <img src="docs/screenshots/03_detail_user.png" width="420"> | <img src="docs/screenshots/04_detail_admin.png" width="420"> |

| 문의 등록 (USER) | 답변 등록 (ADMIN) |
|:---:|:---:|
| <img src="docs/screenshots/05_input_user.png" width="420"> | <img src="docs/screenshots/06_input_admin.png" width="420"> |

| 사용자 정보 (ADMIN) | 사용자 정보 (USER) |
|:---:|:---:|
| <img src="docs/screenshots/07_user_info_admin.png" width="420"> | <img src="docs/screenshots/08_user_info_user.png" width="420"> |

## 주요 기능

- **로그인 / 로그아웃**: Spring Security 폼 로그인, `USER` / `ADMIN` 역할 구분
- **문의 목록**: 최신순 정렬, 검색(제목 · 기관 · 작성자 · 처리여부)
- **문의 상세**: 문의 내용, 첨부 이미지, 관리자 답변 확인
- **사용자 정보**: 로그인한 역할(Admin / User)에 따른 사용자명과 권한 표시
- **USER**: 기관·담당자를 선택해 문의 등록, 이미지 첨부, 처리 대기 상태의 문의 수정·삭제 (본인 글이 아니면 "권한이 없습니다" 안내)
- **ADMIN**: 담당자로 지정된 문의에 답변 등록·수정, 이미지 첨부, 처리 상태 변경 (처리 대기 / 진행 중 / 처리 완료)
- **더미 데이터**: 서버 시작 시 문의 3건, 답변 2건이 미리 들어 있어 바로 화면을 확인할 수 있습니다.

## 데모 계정

| 역할 | 아이디 | 비밀번호 |
|---|---|---|
| 관리자 | `Admin` | `Admin1234` |
| 사용자 | `User` | `User1234` |

## 기술 스택

| 구분 | 내용 |
|---|---|
| 언어 | Java 17 |
| 프레임워크 | Spring Boot 4.1 (Spring MVC), Spring Security |
| 뷰 | Thymeleaf, thymeleaf-extras-springsecurity6, CSS |
| 기타 | Lombok, Gradle |
| 테스트 | JUnit 5, MockMvc (통합 테스트) |

## 프로젝트 구조

MVC 패턴으로 저장소(Repository) · 비즈니스 로직(Service) · 요청 처리(Controller)를 분리했습니다.

```
src/main/java/kr/ac/kopo/dgj/web_term_2026/
├── controller/        # InquiryController, ReplyController
├── InquiryService/    # 문의 서비스 (인터페이스 + 구현)
├── ReplyService/      # 답변 서비스 (인터페이스 + 구현)
├── repository/        # 문의·답변 저장소 (메모리 기반 구현)
├── domain/            # Inquiry, Reply, InquiryStatus
└── config/            # SecurityConfig, ResourceConfig

src/main/resources/
├── templates/         # view_login, view_main, view_detail, view_input, fragments(header, footer)
└── static/            # CSS
```

요청 흐름: `Controller → Service → Repository(메모리)`

## 화면 구성

| 경로 | 화면 |
|---|---|
| `/login` | 로그인 |
| `/main` | 문의 목록 + 검색 |
| `/detail?id=ISIN-0001` | 문의 상세 + 답변 |
| `/input` | 문의 등록 (USER) / 답변 등록·수정 (ADMIN) |
| `/user-info` | 사용자 정보 |

모든 경로 앞에 컨텍스트 경로 `/dgjs`가 붙습니다.

## 실행 방법

사전 준비: JDK 17

1. 첨부 이미지 저장용 폴더를 만듭니다. (`D:/upload`, 아래 "현재 상태 및 한계" 참고)
2. 저장소를 클론하고 실행합니다.
   ```bash
   git clone https://github.com/dgjPolyTech/web_term_2026.git
   cd web_term_2026
   ./gradlew bootRun
   ```
3. 브라우저에서 `http://localhost:8080/dgjs/login` 에 접속하고 데모 계정으로 로그인합니다.

## 현재 상태 및 한계

- **DB를 연동하지 않았습니다.** 문의·답변 데이터는 메모리(List)에만 저장되어 서버를 재시작하면 더미 데이터로 초기화됩니다.
- 소속 기관·담당자 선택 목록이 화면(HTML)에 고정되어 있습니다.
- 계정은 메모리에 고정된 2개(`Admin`, `User`)뿐이며 회원가입 기능은 없습니다.
- 사용자 정보 화면의 사용자명(`김담당`, `김유저`)과 "본인 글" 판별(작성자가 `김유저`인지 비교)이 코드에 고정된 값입니다. DB·계정 연동 후 로그인 사용자 기준으로 바꿀 예정입니다.
- 목록 하단의 페이지 표시(`1/10`)는 화면만 있고 실제 페이징은 동작하지 않습니다.
- 첨부 이미지 저장 경로가 `D:/upload/`(Windows 기준)로 코드에 고정되어 있습니다.
- 서버 측 접근 제어는 `/input` 경로에만 적용되어 있고, 나머지 기능은 화면(버튼) 단위로 역할을 구분합니다.

## 개선하고 싶은 점

- DB 연동으로 데이터 영구 저장, 실제 사용자 정보 조회, 기관별 담당자만 지정할 수 있도록 개선
- 서버 측 권한 검증 강화
- 첨부 이미지 저장 경로를 설정값으로 분리
- 페이징 구현
