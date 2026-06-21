# wedsem-redirect

`wedsem.moderninsightspot.com` → `moderninsightspot.com` 경로보존 리다이렉트 전용 저장소.

## 왜 별도 저장소인가
GitHub Pages 는 **repo 당 커스텀 도메인 1개**만 서빙한다. 웨딩셈 앱이 apex(`moderninsightspot.com`)로
승격되면서, 옛 `wedsem.moderninsightspot.com` 서브도메인은 메인 repo(`someday-savings-tool`)에서
더 이상 서빙되지 않아 GitHub "no site" 404 를 반환했다.

이 저장소가 `wedsem.moderninsightspot.com` 커스텀 도메인을 claim 하여, 들어오는 모든 요청을
apex 의 동일 경로로 즉시 리다이렉트한다(옛 북마크·초대링크·SEO 보존).

## 구성
- `CNAME` — 커스텀 도메인 `wedsem.moderninsightspot.com`
- `index.html` / `404.html` — JS(`location.replace`, 경로·쿼리·해시 보존) + `<meta refresh>` 폴백 + canonical
- GitHub Pages: Settings → Pages, Source=main `/`

## 롤백
이 저장소의 Pages 를 끄거나 삭제하면 wedsem 은 다시 404 가 된다. 완전 제거를 원하면
Gabia DNS 에서 `wedsem` CNAME 레코드를 삭제한다.
