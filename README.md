# 쿨제이 오피스 · CoolJ Office

제주 AI 강사 **쿨제이(김정혜)** 의 개인 오피스 웹페이지입니다.
다섯 개의 방으로 이루어진 단일 HTML 페이지이며, 빌드 과정 없이 그대로 열립니다.

- 배포 주소: https://coolfacejh.github.io/coolj-office/
- 블로그: https://blog.naver.com/coolfacejh

## 방 구성

| 방 | 내용 |
| --- | --- |
| 01 스튜디오 | 브랜드 소개, 실시간 인사, 오늘의 포커스 메모, 연락처 |
| 02 바이브코딩 랩 | AI·바이브코딩 글 아카이브, 프롬프트 메모장(추가·복사) |
| 03 강의실 & 데스크 | 커리큘럼 3종, 할 일 보드 |
| 04 호두 비서실 | 호두 소개, 루틴 현황(다음 실행 시각), 맡길 일 메모 |
| 05 제주 라운지 | 제주 스팟 큐레이션, 나만의 플레이스 추가 |

## 메모 저장 방식

메모는 모두 브라우저 `localStorage` 에 저장됩니다(`coolj.*` 키). 서버로 전송되지 않으며,
기기나 브라우저를 바꾸면 이어지지 않습니다.

## 기술

- 단일 `index.html` — 외부 CSS/JS 파일 없음, Google Fonts만 CDN
- 시맨틱 HTML5, `meta description`, Open Graph, JSON-LD(Person)
- 다크 슬레이트 `#0D1117` · 테라코타 `#E06D44` · 오프화이트 `#F4F1EA`
- 데스크톱 좌측 레일 내비게이션 / 모바일 하단 탭 내비게이션

## 수정 방법

`index.html` 하나만 고치면 됩니다. 로컬에서 열어 확인하려면:

```bash
python3 -m http.server 8000
# http://localhost:8000 접속
```
