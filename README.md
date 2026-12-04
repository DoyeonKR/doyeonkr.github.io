# doyeonkr.github.io

`https://doyeonkr.github.io/` 맨 앞 주소용 페이지. 날씨 앱 본체는 [Weather-forecasting](https://github.com/DoyeonKR/Weather-forecasting) 저장소(`/Weather-forecasting/`)다.

| 파일 | 하는 일 |
|---|---|
| `index.html` | 들어온 사람을 `/Weather-forecasting/` 으로 보낸다. 검색 등록 소유 확인 태그(`naver-site-verification` 등)를 head 에 둔다 |
| `robots.txt` | 검색 로봇에 날씨 앱 사이트맵 위치를 알린다 |

있는 이유: 네이버 서치어드바이저는 폴더가 붙은 주소(`/Weather-forecasting`)를 받지 않고 호스트 단위(`https://doyeonkr.github.io`)로만 등록한다. 소유 확인은 이 맨 앞 페이지에서 한다.

## 원복

이 저장소를 지우면 맨 앞 주소는 다시 404 가 되고, 날씨 앱(`/Weather-forecasting/`)은 영향이 없다.
네이버 서치어드바이저에서 사이트도 함께 삭제한다 (소유 확인이 풀린다).
