# AGENTS.md

샘옥션클래스(SamAuction) — 월간 1:1·그룹 과외 경매 프로토타입. 서버·DB·빌드 없이 브라우저
`localStorage`에서 동작하는 무의존성 정적 SPA이며, 모든 결제는 모의 결제다.

## 명령

- 실행: `node server.mjs` → <http://127.0.0.1:4173> (`PORT`, `HOST` 환경변수로 변경)
  - PowerShell에서 bare `npm`은 ExecutionPolicy로 실패할 수 있다. `npm.cmd start`를 쓴다.
- 테스트: `node --test test/`
  - 단일 파일: `node --test test/auction-engine.test.mjs`
  - 이름 필터: `node --test --test-name-pattern="하락" test/auction-engine.test.mjs`
- 문법 확인: `node --check assets/app.js`
- 빌드·lint·typecheck·CI 없음. 의존성 0개, Node >= 20.

## 구조

- `index.html` → `assets/app.js`: 해시 라우터(`#/...`)와 이벤트 위임. 새 화면은 `viewFor()`에 라우트 추가.
- `src/domain/auction-engine.mjs`: 가격·검증·상태 전이의 단일 진실 소스(순수 함수).
- `assets/store.js`: localStorage 상태, 시드 수화, 입찰/낙찰/결제/정산 오케스트레이션.
- `assets/views-home.js`, `assets/views-dash.js`, `assets/modals.js`, `assets/ui.js`: 렌더링.
  모든 출력이 `innerHTML`이므로 사용자 데이터는 `esc()`로 이스케이프한다.
- `assets/seed.js`: 데모 데이터. `server.mjs`: 정적 파일 서버(SPA fallback 없음, 저장소 루트 전체 서빙).

## 도메인 불변식

- `store.js`는 가격 계산·입찰 검증을 재구현하지 않는다. 규칙은 `auction-engine.mjs`에만 둔다.
- 업무 시간은 항상 `store.now`를 쓴다. `new Date()`/`Date.now()` 직접 호출은 데모 시간 이동
  (`demo.offsetMs`)을 깨뜨린다.
- `validateForAuction()`은 목록에서 파생된 `mode`·`regionCodes`·`dutchStartsAt`을 `validateBid`에
  병합한다. 목록 파생 검증 필드를 추가하면 여기도 갱신한다.
- 계정 역할은 `TEACHER`·`GUARDIAN`·`ADMIN`뿐이다. 학생은 보호자 소유 프로필(일반 1명/프리미엄 5명)이며
  학생 로그인은 없다.
- 수업 방식: `VISIT`은 지역 1개 이상 필수, `ONLINE`은 지역 무관, `BOTH`는 선택, `GROUP`은
  `groupSize` 2~8 필수. 그룹 경매도 프로토타입에서는 1자리만 낙찰한다. 라벨은 `modeLabel(mode, groupSize)`.
- 금액: 시간당 낙찰가 × 4회, 플랫폼 수수료 10%, 에스크로 `HELD → RELEASED`/`REFUNDED`.
- 결제는 모의 결제다. 실제 청구 금지, 카드 번호 전체 저장 금지(브랜드+끝 4자리만).
  테스트 카드: `4242` 성공, `0002` 실패.
- 시드 ID `a_1001`~`a_1003`, `u_g_kim`, `sp_hajun`, `pm_kim1`, `pm_kim2`는 테스트·데모가 참조한다.
  이름을 바꾸면 테스트도 함께 수정한다.
- 시드 형태를 바꾸면 `assets/seed.js`의 `SEED_VERSION`을 올린다. 그러지 않으면 브라우저에 남은
  이전 데모 상태가 재사용된다.
- `STORAGE_KEY = 'auction-action-demo-v1'`, 저장소 슬러그 `SamAuction`, 패키지명 `sam-auction`은
  의도된 레거시다. 제품명은 **샘옥션클래스**.

## UI 함정

- 경매 상세의 sticky 입찰 패널은 `.bid-rail` 래퍼와 `updateStickyOffset()`이 설정하는
  `--sticky-top`에 의존한다. 헤더 높이를 하드코딩하거나 래퍼를 제거하지 않는다.
- 모달 백드롭은 `data-action="close-modal"`이지만 `.modal` 내부 클릭은 닫히면 안 된다.
  `change` 이벤트 액션은 `CHANGE_ONLY_ACTIONS`에 등록해야 클릭 핸들러와 충돌하지 않는다.
- 라우팅은 해시 전용이다. 새 링크는 `#/...` 형식으로 만든다.

## 검증

1. `node --test test/` → 18개 테스트 통과 확인.
2. UI 변경 시 `node server.mjs`로 띄워 실제 화면과 콘솔 에러 0을 확인한다.
3. `git status`가 깨끗한지 확인한다.

## 배포

- GitHub Pages: `main` 루트에서 legacy build. `.nojekyll`은 의도된 파일이다.
  `main`에 push하면 자동 재배포된다.
- 라이브: <https://narayo20.github.io/SamAuction/>
- 상태 확인: `gh api repos/narayo20/SamAuction/pages`

## 참고

- `README.md`: 제품 규칙, 체험 계정, 데모 시나리오, 스크린샷.
- `docs/service-flow.md`: 역할별 Mermaid 플로우(선생님/학생/학부모·보호자/운영자).
- `docs/demo/`: README가 참조하는 데모 스크린샷.
