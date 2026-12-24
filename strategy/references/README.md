# 레퍼런스 원본 파일 (Simon 지시, 2026-12-24)

Claude는 인스타그램을 볼 수 없으므로, Simon이 지금까지 요청한 레퍼런스의 원본 동영상·이미지 파일을 여기에 캡처해 둔다.
앞으로 새 레퍼런스를 전달할 때도 설명만 보내지 말고 원본 파일을 함께 넣는다.

파일은 GitHub 커넥터의 UTF-8 제한 때문에 base64 텍스트(.b64)로 올라가 있다. 복원 방법:

```sh
for f in *.b64; do base64 -d "$f" > "${f%.b64}"; done
```

## 목록
- `camera-orbit-mint-satang.mp4` — **최우선 제작** 카메라 무빙 릴스. 밍뚜!캔디!(@mint.satang) https://www.instagram.com/reel/Ddgx-6oJvLi/ (조회수 238만, 8초). 제작 요청: ../camera-orbit-reel-2026-12-24.md
- `sheep-hat-paypaw-1.jpg` ~ `sheep-hat-paypaw-8.jpg` — 양 털모자 하늘 점프. 페이포(@paypaw.co.kr) https://www.instagram.com/p/Dg_6GZbkwv9/ 캐러셀 8장 전부.
- `jump-zip-kkom-1.jpg` ~ `jump-zip-kkom-6.jpg` — 점프 모음zip. 꼼이(@its_kkom) https://www.instagram.com/p/DhMyEOLEuez/ 캐러셀 6장 전부.
- `paw-star-chubbs-1.jpg` — 발+손 별 모양. Chubbs(@chubbs.the.pup) https://www.instagram.com/p/DhG56-9Tna6/ 단일 이미지.
- `four-cuts-heodukgoo-1.jpg` ~ `four-cuts-heodukgoo-5.jpg` — 인생네컷(필수 제작). 허덕구(@heodukgoo) https://www.instagram.com/p/DhFtAYqmvcP/ 캐러셀 5장 전부.
- `christmas-nine-cuts-kkom-1.jpg`, `christmas-nine-cuts-kkom-2.mp4`, `christmas-nine-cuts-kkom-2.jpg`, `christmas-nine-cuts-kkom-3.jpg` — 크리스마스 견생9컷. 꼼이(@its_kkom) https://www.instagram.com/p/DhDKvzVEj-f/ 캐러셀 3장 중 2번 슬라이드는 표정 루프 동영상(mp4)이고 jpg는 그 표지다.

각 레퍼런스의 적용 방향은 strategy 폴더의 기존 아이디어 문서와 퍼피두피 토픽 규칙(3D 게임 비주얼로 번역, 오프닝 텍스트 규칙)을 따른다.
