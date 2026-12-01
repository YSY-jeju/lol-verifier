# 기록 검증 일꾼

이 저장소는 게임 코드를 담지 않는 **검증 일꾼의 껍데기**입니다. 10분마다(`.github/workflows/verify.yml`) 비공개 게임 저장소의 코드를 받아서, 서버 대기열에 쌓인 커리어 기록을 처음부터 다시 돌려 코인·랭킹을 정산합니다. 공개 저장소의 표준 실행기는 무료·무제한입니다.

## 비밀 값(Settings → Secrets and variables → Actions → New repository secret)

| 이름 | 내용 |
|---|---|
| `SOURCE_TOKEN` | 비공개 게임 저장소를 **읽기만** 할 수 있는 토큰. GitHub 설정(Developer settings)의 Fine-grained personal access token에서 저장소를 그 하나만 고르고 권한은 Contents: Read-only만 줍니다. 만료일을 정하면 그 전에 새로 만들어 이 값을 바꿉니다 |
| `DATABASE_URL` | Supabase의 Transaction pooler 연결 주소(비밀번호 포함) |

비밀 값은 채팅·저장소·이슈에 붙여 넣지 않습니다. 이 저장소의 실행 기록(로그)은 누구나 볼 수 있어서, 일꾼은 처리한 개수만 출력하고 오류도 종류만 출력합니다.

## 쓰는 법

1. 위 비밀 값 두 개를 넣는다.
2. Actions 탭 → 「기록 검증 일꾼」 → Run workflow로 한 번 직접 돌려 본다. 로그에 `{"processed":0,…}` 같은 한 줄이 나오면 연결된 것이다.
3. 이후는 10분마다 저절로 돈다.

## 알아 둘 것

- 게임 코드의 받는 위치(`repository`·`ref`)는 `verify.yml` 안에 적혀 있습니다. 게임 저장소의 이름이나 기본 브랜치가 바뀌면 거기를 고칩니다.
- 공개 저장소는 60일 동안 활동이 없으면 예약 실행이 꺼집니다. 워크플로가 45일마다 빈 커밋을 하나 남겨 막지만, Actions 탭에 「비활성화됨」 표시가 보이면 직접 다시 켭니다.
- 이 일꾼은 Supabase에 주기적으로 접속하므로 무료 DB가 일주일 비활성으로 일시 중지되는 일도 막아 줍니다.
