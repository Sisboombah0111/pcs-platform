## 무엇을 바꿨나요 (What)

<!-- 한두 줄. 관련 이슈가 있으면 "Closes #번호" -->

## 화면 (Screens)

<!-- PFD / Operations / Mass Balance / BOM / Materials / 내보내기 / PC zip / 사이트 -->

## 연동 확인 (Linkage)

연동성(Stream ID · UO 코드 · MatCode+단위 · 장비 태그 · PCS_LINK · BOM 계산)은 흔들리면 안 됩니다.

- [ ] `npm run typecheck`, `npm test` 통과 (CI가 PR마다 돌립니다)
- [ ] `tools/linkage-snapshot.mjs`로 두 예제(`example-downstream`, `example-process`)를 바꾸기 전·후 비교: IDENTICAL, 또는 달라진 점과 이유를 아래에 적음
- [ ] 바꾼 화면의 브라우저 테스트(`tools/smoke-*.mjs`) 통과
- [ ] 새 PC zip이 필요하면 `package.json`(과 `package-lock.json` 맨 위 두 곳) 버전을 올림
- [ ] 회사 실제 데이터(자재 코드·양식·도면)를 넣지 않음

<!-- 달라진 점이 있으면 여기에 -->
