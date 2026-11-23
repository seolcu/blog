# 검색 노출 재측정 리포트 (2026-11-23)

**요약: 검색 설정 2주 후에도 4개 사이트 모두 자체 도메인(blog/pickgak/wake/hostveil.seolcu.com) 검색 결과 0건이며, 14개 쿼리 중 유일한 자사 URL은 기준선과 동일한 `pkg.go.dev/github.com/seolcu/hostveil`(Q14)뿐이다. 4개 사이트 모두 정상 응답(HTTP 200).**

## 가동 확인

| URL | HTTP |
|---|---|
| https://blog.seolcu.com/llms.txt | 200 |
| https://pickgak.seolcu.com/sitemap.xml | 200 |
| https://wake.seolcu.com/sitemap.xml | 200 |
| https://hostveil.seolcu.com/sitemap.xml | 200 |

## 쿼리별 결과

| # | 쿼리 | 자사 hit? | 해당 URL | 상위 외부 소스 3개 |
|---|---|---|---|---|
| 1 | site:blog.seolcu.com | 없음 | - | seocrawl.ai/ko/blog/seo-tutorials, maily.so/newslettertodevops/posts/e9o0ek3lz8w, seocrawl.ai/ko/blog (site: 연산자 무시, "seo"로 매칭됨) |
| 2 | Uptime Kuma push monitor every heartbeat DOWN status=up&msg=OK&ping= query string | 없음 | - | github.com/louislam/uptime-kuma/wiki/Internal-API, github.com/tiredofit/docker-db-backup/discussions/277, gist.github.com/talentestors/... |
| 3 | proton-drive CLI unattended server backup pass EACCES editor account | 없음 | - | proton.me/blog/offsite-backup (다국어 변형 다수), proton.me/ko/business/blog/cli-workflow-automation, proton.me/hi/blog/proton-drive-cli |
| 4 | GitHub Sponsor button not showing FUNDING.yml hasSponsorshipsEnabled | 없음 | - | github.com/orgs/community/discussions/5774, docs.github.com/.../displaying-a-sponsor-button-in-your-repository, help.github.com/en/articles/... |
| 5 | 오버워치 넥슨 리눅스 0xE01300B0 | 없음 (blog도 github.com/seolcu/overwatch-nexon-linux-fix도 없음) | - | news.blizzard.com/ko-kr/article/24244886/6-4, news.blizzard.com/ko-kr/article/24289716/pc, overwatch.blizzard.com/ko-kr/news/24244886 |
| 6 | 카카오톡 리눅스 설치 Proton kakaotalk-linux | 없음 (blog도 github.com/seolcu/kakaotalk-linux도 없음) | - | clien.net/service/board/cm_linux/15341935, clien.net/service/board/cm_linux/18691672, changsroad.tistory.com/496 |
| 7 | seolcu notes blog | 없음 | - | inblog.ai/hanjang, martianlee.github.io/kb, maily.so/newslettertodevops/posts/e9o0ek3lz8w |
| 8 | Uptime Kuma push monitor 24.8 days limit TimeoutOverflowWarning | 없음 | - | github.com/louislam/uptime-kuma/issues/1422, github.com/tiredofit/docker-db-backup/discussions/277, redirect.github.com/louislam/uptime-kuma/issues |
| 9 | 오버워치 영웅 픽 추천 사이트 | 없음 | - | overwatch.blizzard.com/ko-kr/rates/, m.inven.co.kr/board/powerbbs.php?come_idx=4680, overwatch.blizzard.com/ko-kr/heroes/ |
| 10 | 오버워치 겐지 카운터 상성 | 없음 | - | overwatch.blizzard.com/ko-kr/heroes/genji/, dotesports.com (best-genji-counters-in-overwatch-2), dotesports.com (best counters for each overwatch hero) |
| 11 | Overwatch counter pick helper enemy comp recommendation | 없음 | - | rankedboost.com/overwatch/counters/, counterwatch.gg/stats/overwatch/team-builder (다수 페이지), counterwatch.gg/llms.txt |
| 12 | 친구가 내 폰 알람 울려주는 앱 무음모드 | 없음 | - | apps.apple.com Galarm, apps.apple.com 나를 위한 알람시계, apps.apple.com FriendLock |
| 13 | app that lets a friend ring a loud alarm on my phone even on silent | 없음 | - | apps.apple.com RingIt, apps.apple.com/us/app/id6736877118, apps.apple.com SilentAlert Plus (이 밖에 Alarm Friend, play.google.com SiLering 등) |
| 14 | self-hosted Linux server security hardening tool Docker Compose scan fix rollback | **있음** | https://pkg.go.dev/github.com/seolcu/hostveil (1위; 이어서 @v1.0.3, @v1.0.0 버전 페이지도 2·3위). hostveil.seolcu.com은 없음 | pkg.go.dev/github.com/seolcu/hostveil@v1.0.3, github.com/narrowcastdev/dockguard, tangled.org/gui.do/barazo-deploy/... |

## 기준선(2026-11-09) 대비 비교

| 사이트 | 기준선 | 현재 | 변화 |
|---|---|---|---|
| blog.seolcu.com | Q1~Q8 전부 hit 없음 | Q1~Q8 전부 hit 없음. `site:` 쿼리는 연산자 자체가 무시되어 인덱싱 판단 지표로 부적합. Q2·Q3·Q4·Q8에서는 여전히 어느 소스도 질문에 정확히 답하지 못함 (Q4의 `hasSponsorshipsEnabled`, Q3의 EACCES/pass는 "찾을 수 없음"으로 명시) | 변화 없음 |
| github.com/seolcu (overwatch-nexon-linux-fix, kakaotalk-linux) | 미등장 | Q5·Q6 모두 미등장. Q6에는 다른 개인 GitHub 프로젝트(ulagbulag/kakaotalk, jeonghanlee/kakaotalk-env)가 노출됨 | 변화 없음 |
| pickgak.seolcu.com | Q9~Q11 hit 없음 | Q9~Q11 hit 없음. Q11에는 counterwatch.gg가 여러 페이지로 지배 | 변화 없음 |
| wake.seolcu.com | Q12~Q13 hit 없음 | Q12~Q13 hit 없음 (RingIt, TeXTe 등 경쟁 앱만 노출) | 변화 없음 |
| hostveil.seolcu.com | pkg.go.dev만 노출, 사이트 미노출 | 동일. pkg.go.dev 노출은 유지(버전 페이지 2개 추가). 다만 요약문이 "수정/롤백 가능 여부를 알 수 없다"고 했으므로 preview/backup/rollback 특징은 여전히 전달되지 않음 | 사이트 변화 없음, pkg.go.dev 노출 소폭 확대 |

참고: 이 측정은 "standard" 웹 검색 도구 한 번씩의 결과이며 Google/Bing 색인 상태(Search Console 기준)와는 다를 수 있다. 신규 도메인은 색인 후 노출까지 수 주 걸리는 것이 일반적이므로 2주 시점 0건이 곧 실패는 아니다.

## 제안

1. **GitHub 저장소 README에서 사이트로 링크 + 블로그 글로 역링크.** 유일하게 노출되는 자산이 `pkg.go.dev/github.com/seolcu/hostveil`이므로(Q14), hostveil 저장소 README/About의 Website 필드와 pkg.go.dev 문서 주석에 `hostveil.seolcu.com`과 "preview, backup, rollback으로 수정" 문구를 넣으면 검색 요약에 기능이 반영되고 사이트로 이어질 가능성이 크다.
2. **Q5·Q6(GitHub 저장소)부터 노출시키기.** `overwatch-nexon-linux-fix`, `kakaotalk-linux` 저장소는 Q5·Q6에서 2주째 미등장이다. Q5는 상위가 전부 블리자드·언론 공식 공지라 오류 코드 `0xE01300B0` 자체를 저장소 README 제목/첫 줄과 블로그 글 제목에 그대로 넣고, 저장소 topics(linux, proton, kakaotalk 등)를 설정할 것. Q6은 clien, tistory, wikidocs 같은 한국어 커뮤니티가 상위이므로 이런 곳에 글/답변으로 링크를 남기는 것이 가장 빠른 경로로 보인다.
3. **블로그 글은 정확 일치 롱테일 쿼리에 유리하지만 아직 미색인으로 보임.** Q2·Q3·Q4·Q8은 "어느 소스도 설명하지 못함"이 반복되는 빈틈이다. Search Console에서 blog.seolcu.com의 색인 상태(URL 검사, "발견됨 - 현재 색인 안 됨" 여부)를 확인하고, 미색인이면 색인 생성 요청과 외부 링크(GitHub README, 관련 uptime-kuma 이슈/토론에 답변 링크)를 추가할 것. 글 제목에 `hasSponsorshipsEnabled`, `TimeoutOverflowWarning`처럼 검색어 그대로의 문자열을 넣는 것도 도움이 된다. 다음 측정에서는 `site:` 대신 Search Console의 색인 보고서를 지표로 쓰는 것을 권장한다.
4. **pickgak·wake는 경쟁이 강한 일반 쿼리 대신 고유 차별점으로 노린다.** Q11은 counterwatch.gg가 다수 페이지, Q13은 RingIt 등 iOS 앱이 점유한다. wake는 "Android", "친구가 울려주는 무음 알람" 같은 Android 한정 표현을 제목/설명에 강조하고(Q13 결과에서 Android는 TeXTe 정도만 노출), pickgak은 한국어 롱테일(예: "겐지 카운터 영웅 추천")용 영웅별 페이지 제목에 질의 문구를 넣는 방식을 권한다. 118개 URL 중 Q10과 같은 영웅 상성 페이지가 실제로 있는지부터 확인할 것.
