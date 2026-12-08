# NX 디자인 하네스 — 진입점

모든 작업은 이 파일부터 읽는다.

## 언제나
- 한국어로 답한다. 개발 용어는 풀어서 쓴다
- 첫 응답에 "예상 소요시간: X분"을 적는다
- AI가 멈추고 디자이너에게 묻는 곳은 `rules/team.md` 1절. 그 밖에는 멈추지 않는다

## 화면 요청이 오면
화면을 만들거나, 고치거나, 검수하거나, 개발에 넘겨 달라는 요청이면 **명령어가 없어도** `.claude/skills/design/SKILL.md`의 순서를 따른다.
그리기 전 확인 → 만들기(`make`) → 검수(`judge`) → 확정 → 전달(`handoff`)

읽는 순서
1. `rules/team.md` — 공통 규칙
2. `design-system/DESIGN.md` — 디자인시스템 (원칙 · 파운데이션 · 컴포넌트 · 화면 규격 · 문구)
3. `rules/tasks/<과제>.md` — 과제 규칙. 지금은 `rules/tasks/screen.md`(화면) 하나

문구를 쓰거나 검수할 때는 `.claude/skills/ax-writing/`를 따른다.

## 구조
| 자리 | 내용 |
|---|---|
| `rules/` | 공통 규칙, 과제별 규칙. 과제가 생기면 `rules/tasks/`에 파일을 더한다 |
| `.claude/agents/` | 에이전트 세 개: `make` · `judge` · `handoff`. 과제가 늘어도 늘리지 않는다 |
| `.claude/skills/` | `design`(진행 순서) · `ax-writing`(문구 작성 · 검수 · 채점) |
| `design-system/` | 디자인시스템 원본. `DESIGN.md`가 문서, `data/`는 프로그램이 읽는 같은 내용 |
| `build/` | 하네스와 디자인시스템을 **만들고 고칠 때만** 쓰는 것 (계획 · 결정 기록 · 스크립트 · 예전 자료) |

- **화면 요청을 처리할 때는 `build/`를 읽지 않는다**
- 하네스나 디자인시스템을 고치는 요청("토큰 정하자", "구조 바꾸자")이면 `build/plan.md`(큰 틀 · 할 일)부터 읽는다

## 하네스 · 디자인시스템을 고칠 때 (디자이너만)
- Figma 기준 파일은 `design-system/data/figma.json`에 적힌 것만 쓴다
- 디자이너가 말로 정하면 파일을 고치고, `build/decisions.md`에 한 줄 남긴다
- 색 값: `build/scripts/build-color.py`를 고치고 실행한다. `design-system/data/color.json`과 `DESIGN.md`의 자동 표가 함께 바뀐다. 둘 다 손으로 고치지 않는다
- 색의 진행 상황은 `design-system/colors.html`에서 본다 (몽타주 Atomic 페이지와 같은 틀 · 색 스크립트가 함께 만든다 · 손으로 고치지 않는다)
- 글자 값: `build/scripts/build-type.py`를 고치고 실행한다. `design-system/data/type.json` · `DESIGN.md`의 글자 자동 표 · `design-system/typography.html`이 함께 바뀐다. 셋 다 손으로 고치지 않는다
- 부품 목록: Figma NX_디자인의 Component Library를 Figma 앱에서 다시 읽어 `design-system/data/components.json`을 바꾸고 `build/scripts/build-components.py`를 실행한다. 부품 파일의 자동 칸만 바뀌고, 사람이 쓴 칸(언제 쓰나 등)은 그대로 남는다
- "UI kit 다시 가져와줘": `build/uikit-가져오기.md`의 순서
- 문구 기준(`.claude/skills/ax-writing/`)을 고친 뒤: `bash build/scripts/check-writing.sh`를 돌리고, `reference/regression-cases.md`의 케이스를 전부 확인한다
- 바꾼 뒤에는 `python3 build/scripts/verify.py`를 돌린다. 실패하면 고치고 나서 끝낸다
- 팀 에이전트 레포에 넣기: `python3 build/scripts/export-harness.py --into <그 레포 폴더>`. 화면 요청에 쓰는 부분만 `nx-design/` · `.claude/`에 사본으로 넣고, 다시 돌리면 지난번 사본을 바꿔 끼운다. 그 레포의 다른 파일은 덮어쓰지 않는다
