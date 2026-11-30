# 랜덤 K-POP 아이돌 뽑기

## 기능
- `data/roster.json`에 등록된 개인 멤버 중 무작위 1명을 추첨합니다.
- 클릭 이벤트 안에서 새 탭을 열고 `https://namu.wiki/w/{문서명}`으로 이동합니다.
- GitHub Pages에서 정적 사이트로 배포할 수 있습니다.

## 공개 배포 방법
1. GitHub에서 새 **Public** repository를 만듭니다. 예: `random-kpop-idol`
2. 이 폴더의 파일과 `.github/workflows/pages.yml`을 저장소 루트에 업로드합니다.
3. 저장소 **Settings → Pages → Build and deployment → Source**에서 **GitHub Actions**를 선택합니다.
4. `main` 브랜치에 push하거나 Actions 탭에서 `Deploy to GitHub Pages`를 실행합니다.
5. 배포가 끝나면 `https://<GitHub사용자명>.github.io/<저장소명>/` 주소로 공개됩니다.

## 명단 편집
`data/roster.json`의 `members` 배열에 멤버를 추가하세요.

```json
{"group":"그룹명","name":"멤버명","wikiTitle":"나무위키 문서 제목"}
```

`wikiTitle`은 생략할 수 있으며, 생략하면 `name`을 문서 제목으로 사용합니다. 동명이인이나 문서명이 다른 멤버는 `wikiTitle`을 꼭 지정하세요.

## 중요한 명단 범위 안내
현재 포함된 JSON은 **검증 완료된 전수 명단이 아니라 초기 시드 데이터**입니다. 2026-11-30 현재 활동 상태, 그룹별 최근 3년 내 음반 발매 여부, 멤버 변동, 개별 나무위키 문서 제목을 모두 1차 출처로 대조한 완전한 데이터베이스라고 보장할 수 없습니다. 특히 활동 중단·탈퇴·계약 분쟁·프로젝트 그룹의 활동 종료는 날짜별로 달라질 수 있으므로 공개 전 각 항목을 확인하고 수정해야 합니다. `asOf`와 `policy` 필드에 기준일을 기록해 두었습니다.
