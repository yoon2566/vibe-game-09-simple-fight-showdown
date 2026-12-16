# SIMPLE FIGHT SHOWDOWN

캐릭터를 골라 밀려오는 적을 연타·가드·패리로 막는 게임입니다. AI 코딩 도구로 만들고 고친 3D 웨이브 액션 예시입니다.

- 바로 하기: https://yoon2566.github.io/vibe-game-09-simple-fight-showdown/
- 조작: WASD 이동 / J 연타 / K 강타 / Shift 대시 / E 패리
- 살펴볼 점: 캐릭터별 능력치와 웨이브 보상

## 내 컴퓨터에서 실행하기

```powershell
git clone https://github.com/yoon2566/vibe-game-09-simple-fight-showdown.git
cd vibe-game-09-simple-fight-showdown
```

`index.html`을 크롬이나 엣지로 열면 바로 실행됩니다. 별도 서버는 필요 없습니다.

## 고치기

폴더에서 Codex나 Claude Code를 열고 한 번에 한 가지씩 요청합니다. 고칠 파일은 `game.js`(게임 규칙)와 `source.template.html`(화면)입니다.

```text
README.md를 읽고 이 게임의 구조와 조작 방법을 쉽게 설명해 줘.
그다음 내가 말하는 기능 하나만 고치고, build.ps1로 index.html을 다시 만들어 줘.
vendor 폴더는 건드리지 말고, 내가 직접 확인할 방법을 알려 줘.
```

실행 파일을 직접 다시 만들 때:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

Three.js 라이선스는 `vendor/THREE_LICENSE.txt`에 있습니다.
