# MRAP (Market Risk & Asset Portfolio)

미국 주식 모의 투자 및 포트폴리오 자산 현황을 관리하는 웹 애플리케이션입니다.  
초기 화면은 Thymeleaf로 렌더링하고, 로그인 이후 포트폴리오 조회·매매 체결·랭킹 데이터는 JWT 기반 REST API(`Fetch API`)로 비동기 처리하는 하이브리드 구조로 구현했습니다.

---

## 1. 기술 스택

* **Backend:** Java 21, Spring Boot, Spring Data JPA, Spring Security, JWT
* **Frontend:** Thymeleaf, HTML5, CSS3, Vanilla JavaScript (Fetch API), Bootstrap 5, Chart.js, TradingView Widget
* **Database:** MySQL (TiDB Cloud)
* **External APIs:** Finnhub API, Alpha Vantage API, ExchangeRate API

---

## 2. 주요 구현 기능

* **회원 인증 및 경로별 보안 제어 (`Spring Security` + `JWT`)**
  * `Stateless` 세션 정책 기반 JWT 인증 필터(`JwtAuthenticationFilter`) 적용
  * 회원가입 시 아이디 중복 검증(`/api/auth/check-id`) 및 비밀번호 암호화(`BCryptPasswordEncoder`)
  * `SecurityConfig`에서 인증 API 경로를 분리하여 회원 탈퇴(`DELETE /api/auth/withdraw`) 요청에 대해서만 인증 토큰 검증 강제
* **포트폴리오 관리 및 모의 매수·매도**
  * 종목 매수 시 보유 여부 확인 후 수량 누적 및 가중 평균 매입 단가 자동 갱신
  * 전량 매도 및 상세 차트 모달 내 부분 매도 지원, 실시간 USD/KRW 환율 반영 총 평가금액·수익률 산출
  * Chart.js 도넛 차트를 통한 보유 종목별 자산 비중 시각화 및 매매 내역(`TradeHistory`) 이력 조회·삭제
* **예외 처리 표준화 및 외부 API 폴백(Fallback) 처리**
  * `GlobalExceptionHandler`를 통해 보유 수량 초과 매도 등 비즈니스 검증 예외(`IllegalArgumentException`)를 `HTTP 400 Bad Request` 및 표준 JSON 응답으로 일원화
  * 매도 체결 기록 시 외부 실시간 시세 API 호출에 실패하더라도 평단가(`averagePrice`) 기반 폴백 처리로 트랜잭션 중단 방지
* **실시간 종목 검색 및 시장 랭킹 조회**
  * 티커 검색을 통한 실시간 시세 조회 및 TradingView 일봉 차트 연동
  * 상승률(`RISE`), 하락률(`FALL`), 거래량(`ACTIVE`) 기준 시장 랭킹 조회 및 스케줄러(`PortfolioScheduler`) 기반 자산 데이터 갱신

---

## 3. 패키지 구조

```text
src/main/java/com/marketrisk
├── common          # 공통 엔티티(BaseEntity) 및 전역 예외 처리(GlobalExceptionHandler)
├── controller      # 인증(auth), 포트폴리오·매매·랭킹(portfolio), 종목 조회(stock) REST 컨트롤러
├── dto             # 요청/응답 데이터 전송 객체
├── entity          # 사용자, 포트폴리오, 보유 종목, 거래 내역, 주식·리스크 엔티티
├── repository      # Spring Data JPA 리포지토리
├── scheduler       # 포트폴리오 데이터 주기적 갱신 스케줄러
├── security        # SecurityConfig, JWT 토큰 발급 및 인증 필터
└── service         # 비즈니스 로직 및 외부 시세 API 연동 서비스

src/main/resources
├── templates/index.html        # Thymeleaf 메인 뷰 템플릿
├── static/css/style.css        # 스타일시트
├── static/js/app.js            # 비동기 API 통신 및 UI 제어 스크립트
└── application-template.yml    # 환경 설정 템플릿
---
```
## 4. 로컬 실행 방법

1. `src/main/resources/application-template.yml` 파일을 복사하여 같은 경로에 `application.yml`을 생성합니다.
2. `application.yml` 내부에 DB 접속 정보(TiDB Cloud/MySQL), JWT 시크릿 키, Finnhub 및 Alpha Vantage API 키를 입력합니다.
3. 프로젝트 루트에서 아래 명령어로 애플리케이션을 실행한 뒤 `http://localhost:8080`으로 접속합니다.

    ./gradlew bootRun
