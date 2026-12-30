# 스토리 에디터

## GitHub Pages로 바로 돌리기
1. 저장소 최상위에 `index.html`을 올립니다.
2. 같은 위치에 `Assets/` 폴더를 만들고 에셋을 넣습니다.
3. Settings → Pages → Deploy from a branch(main, / root) 로 켭니다.

## Assets 폴더 규칙
- 파일 이름은 **어드레서블 키 + 확장자**입니다. 예: `Story_BG_Ruins_Dawn.png`, `Story_BGM_Dawn.mp3`
- 이미지: png, jpg, jpeg, webp, gif, svg / 소리: mp3, ogg, wav, m4a, aac
- 키에 폴더(`Characters/Haru`)가 있으면 `Assets/Characters/Haru.png`를 먼저 찾고, 없으면 `Assets/Haru.png`도 찾습니다.
- 인물 이미지는 `이미지기본이름_애니메이션이름`(예: `Story_Ch_Haru_Happy.png`)을 먼저 찾고, 없으면 `이미지기본이름` 파일을 씁니다.
- (선택) `Assets/manifest.json`에 `["a.png","b.mp3"]` 형태로 파일 목록을 두면 서버에 일일이 묻지 않고 목록에서만 찾습니다.
- 파일로 직접 열었거나 에셋이 없는 PC에서는 화면의 **에셋 폴더 선택**으로 내 컴퓨터의 Assets 폴더를 골라 쓸 수 있습니다.

## 전투 설계 (전투 → 시간별 소환 계획)
- 유닛 DB(`{ "Dictionary_Units": [...], "Dictionary_Effects": [...] }`)를 "유닛 DB 불러오기"로 넣으면 이름으로 검색해 소환을 추가할 수 있습니다. DB는 이 브라우저에 저장됩니다.
- 소환 항목은 `middleBattle.spawnPlan`으로 내보내지며, 도감 번호와 함께 유닛·상태 이름을 같이 저장합니다. DB를 바꿔 끼우면 자동으로(또는 "이름으로 다시 연결"로) 이름 기준으로 번호를 다시 맞춥니다.
- 게임 쪽 읽기 예시는 `BattleSpawnPlan.cs`를 보세요.

### 유닛 DB 자동 불러오기
- `Assets/UnitDB.json`(유닛 DB JSON)을 repo에 올려 두면 에디터를 열 때마다 자동으로 읽습니다. DB를 갈아끼울 때는 이 파일만 교체하세요.
- 내용이 이전과 다르면 이름 기준으로 소환 계획의 도감 번호를 다시 연결하고 결과를 알려줍니다.
- 파일이 없거나 `index.html`을 파일로 직접 열었다면 "유닛 DB 불러오기"로 직접 고른 DB(브라우저에 저장됨)를 씁니다.
