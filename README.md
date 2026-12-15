# PinStudy

참고 디자인(핀) 한 장을 **원본처럼 따라 그리며 규칙을 뽑고**, 그 규칙으로 새 디자인을 만드는 과정을 담은 Claude 스킬입니다.
CanAG(디자인 창고 프로젝트)에서 핀1 "NO SIGNAL"(2026-12-14~15)과 핀2 "GROUND//ZERO"(2026-12-15, 운영자 88점)를 학습하며 만든 순서와 운영자 피드백 규칙을 모았습니다.

## 들어 있는 것
| 파일 | 내용 |
|---|---|
| `pin-study/SKILL.md` | 핀 한 장 학습 순서: 넓게 비교 → 칠한 방식 맞추기 → 글자 맵핑 → 인물 → 피드백을 전체에 적용 → 규칙 기록 → 새 디자인 5~10장 → 시안 창고 |
| `pin-study/references/feedback-rules.md` | 지금까지 받은 피드백을 규칙으로(왕관 쓴 글자 금지, 뱀 같은 선 금지, S 꼬리 1시 40분, 손목 잘림, 번개 칸 색 비율, 색칠놀이 금지 …) |
| `pin-study/references/letter-checklist.md` | 글자 점검표 + 성격 규칙 + 붓 글자 정의법 + 원본 글자 맵핑(반듯하게 펴기, 끝마감·그림자 층, 조각 오류 돌려주기) |
| `pin-study/references/pins.md` | 공부한 핀 사례집: 원본, 운영자가 본 좋은 점, 따라 그린 과정, 틀린 곳, 점수 |
| `pin-study/references/tools.md` | 비교·붓 자국·글자·맵핑·잡지 그림 도구 명령, 학교 PC(ComfyUI: 윤곽선으로 구도 붙잡기, 덧그리기) |

## 쓰는 법
- Claude에 스킬로 넣을 때는 `pin-study` 폴더를 통째로 씁니다(폴더 안 `SKILL.md`가 스킬 본문). 저장(업로드)이 되는지는 쓰는 앱과 조직 설정에 따라 다릅니다.
- 이 저장소는 CanAG 스킬 모음(`shingum08/CanAG`의 `skills/pin-study`)에서 스킬 내용만 옮긴 사본입니다. 작업과 수정은 CanAG에서 하고, 바뀌면 여기에 복사합니다.
- 스킬이 부르는 도구(`postercmp.py`, `brushfx.py`, `brushtitle.py`, `mappedtitle.py`, `editorial.py`, `lettercmp.py`, `crayon.py`, `txt2img.mjs`, `setup-tools.ps1` 등)는 CanAG 저장소에 있습니다.
- 새 핀을 학습할 때마다 `feedback-rules.md`에 규칙을 더해 갑니다.

## 지킬 것
- 원본 그림, 원본에서 잰 좌표, 따라 그린 그림은 학습용입니다. 이 저장소에도 올리지 않습니다(말로 된 규칙과 숫자만).
