# QCS점검 (made by J.G)

주소: https://bhc-qcs.github.io/

점주가 실제 매장 영상을 따라 8곳을 돌며 BHC QCS CHECK LIST(품질·서비스·청결)를 스스로 점검하는 앱이에요.

- 폰에 **빨간 QCS점검 아이콘**으로 따로 설치돼요(교육게임 앱과 주소가 달라서 겹치지 않음).
- 교육게임 앱(https://jgpower1.github.io/)의 '✅ 매장 점검' 카드에서도 들어와요.
- 8곳 OK도장을 모두 받으면 결과가 'QCS점검 결과' 구글 시트로 들어가요(Apps Script).
- GitHub Pages에 무료로 올려 두어, 점주가 영상을 봐도 크레딧이 들지 않아요.

## 파일
- `index.html` 앱 전체 · `manifest.json` 앱 정보(이름·아이콘) · `sw.js` 오프라인 저장
- `assets/` 매장 영상(s1~s8.mp4)·사진·체크리스트·가이드라인 · `icons/` 앱 아이콘
- 영상·사진을 바꾸면 `index.html`의 `?v=` 숫자와 `sw.js`의 `CACHE` 이름을 함께 올려 주세요.
