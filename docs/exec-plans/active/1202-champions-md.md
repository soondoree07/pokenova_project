---
id: 1202-champions-md
project: P001
type: 수정
branch: claude/1202-champions-md
port: 4103
status: 진행 중
created: 2026-12-02
---

# 실행 계획: champions-md

## 목표
정혁님(P004 포챔스 세션 전달, 2026-12-02): "최신 패치 다시 확인해보고 또 새로운 정보가 공개됏을거야 그거 반영해".
포챔스는 노출 · 특성 · 도구를 포케노바 데이터에서 가져오므로, 12/2 시작한 레귤레이션 M-D 로스터를 포케노바 원천 데이터에 먼저 넣는다.

## 완료 기준
- [x] 새 포켓몬 23종 `inChampions: true`(개굴닌자는 이미 켜져 있음), 메가 4종 · 싸리용 폼 켬
- [x] 메가히드런 특성 꾸덕꾸덕굳기, 메가싸리용 특성 특상(special_order) — 새 특성 항목 추가
- [x] 새 도구 8개 `in_champions` + `champions_effect`, 새 메가스톤 4개
- [x] `node scripts/build_pokedex.js` 다시 생성(챔피언 253)
- [x] 포챔스 sync 0 · 7단계 생성물(`champions_pokemon_ids.json` · `champions_learnsets.json`)

## 접근법
출처: 레귤레이션 M-D 공식 공지(https://www.pokemon.com/us/news/regulation-set-m-d-is-coming-to-pokemon-champions, 2026-11-24) + 전체 목록 Serebii(https://www.serebii.net/pokemonchampions/rankedbattle/regulationm-d.shtml).
데이터만 고친다. 포챔스 sync(운영 DB)는 정혁님 확인 뒤 P004 프로젝트 세션이 한다 — 이 PR 이 먼저 합쳐져야 한다.

## 단계
1. 스크래치 스크립트로 json 수정(끝 줄바꿈은 파일마다 원래대로)
2. build_pokedex.js
3. 포챔스 작업 폴더에서 `POKENOVA_DIR` 로 이 폴더를 가리켜 0~7단계 실행 → 생성물 2개

## 결정 기록
- 2026-12-02 · 개굴닌자 유대변화(Battle Bond) 폼은 넣지 않음 — 한국어 이름 확인 못 함, 계산 효과 없음
- 2026-12-02 · 메가싸리용은 기존 항목 하나(쭉 뻗은 모습)만 — 세 모습 능력치 · 특성이 같음
- 2026-12-02 · 특상(とくじょう) 한국어 이름은 커뮤니티 글(arca.live)뿐이라 확인 필요로 보고
- 2026-12-02 · 구애머리띠 · 구애안경은 `stat_boost`, 돌격조끼는 `def_stat_boost` 새 kind — 포챔스 PR 에서 처리를 더함. 약점보험 · 독/화염구슬 · 아드레날린오브 · 흉내허브는 데미지 계산에 직접 안 들어가 `none`

## 오류 기록
- 없음

## 검증 결과
- build_pokedex: base 1025마리 (챔피언 253) + 폼 285개
- 포챔스 쪽 vitest 89 · npm run verify 통과(이 데이터로 생성)
