# research-notes

> 주장 ≠ 증명. 그걸 UI에서 강제하는 개인 연구 노트.

`200 OK ≠ 성공`, `[검증됨]/[미검증]/[추정] 분리` — 평소 작업 원칙을 그대로 앱으로 만든 것.
주제를 세우고, 증거와 반례를 모으고, 분석하고, 결론을 내리되 **"주장한 상태"와 "실제로 증명된 상태"를 분리해 추적**한다.

## 무엇인가
[FreeLang v11](https://gogs.dclub.kr/kim/freelang-v11) 풀스택 프론트엔드(`freelang-front`)의 한 페이지(`pages/research.flx`).
독립 실행되지 않고 `freelang-front`의 빌드·레이아웃·DB 헬퍼 위에서 돈다
(— `fl-di-runtime`이 별도 레포지만 fx bootstrap으로 실행되는 것과 같은 구조).

- 정적 라우트 `GET/POST /research`
- 독립 SQLite `data/research.db` (테이블 `rnotes` / `ritems` / `rsources`)
- 의존성 0 (FL 런타임 외)

## 설치 / 실행
```sh
# freelang-front 안으로 페이지를 떨군 뒤 빌드+기동
cp pages/research.flx /path/to/freelang-front/pages/
cd /path/to/freelang-front
npm start          # → http://localhost:40850/research
```

## 기능 (Phase 1–3, 전부 실측 검증됨)

### Phase 1 — 4섹션 + 검증상태 분리
- **주제 → 증거 → 반례 → 결론** 구조
- 각 증거/반례가 자체 상태를 가짐: `검증됨 / 추정 / 미검증`
- 결론은 두 상태를 분리 표시
  - **주장 상태** — 사용자가 설정 (내가 주장하는 것)
  - **실제 증명** — 증거/반례로부터 **자동 계산** (실제로 증명된 것)
    - 검증된 반례 有 → `반증됨` · 증거 0 → `근거 없음` · 증거 전부 검증 → `검증됨` · 그 외 → `추정`
- 주장=검증됨인데 실제 증명≠검증됨이면 **⚠ "주장 ≠ 증명"** 경고 배너

### Phase 2 — 출처(Source)
- 증거/반례 ↔ 출처(`URL` / `커밋` / `파일` / `문서`) **1:N**
- URL은 클릭 가능 링크, 나머지는 monospace 칩
- 삭제 cascade (출처 / 아이템 / 노트)
- 목표: "왜 그렇게 판단했는가"를 항상 역추적

### Phase 3 — 연구 워크플로 (stage)
```
질문 → 연구 → 증거 → 분석 → 결정 → 완료
```
- **전진 = Hard Gate**, **후퇴 = Free**
- Hard Gate는 **서버(`render_post`)에서 재검사** — UI 버튼을 우회한 직접 POST도 차단
- 게이트:

  | 전진 | 조건 |
  |---|---|
  | 연구 → 증거 | 출처 ≥ 1 |
  | 증거 → 분석 | 증거/반례 ≥ 1 |
  | 분석 → 결정 | 분석 작성됨 |
  | 결정 → 완료 | 결론 작성됨 |

- `완료`(done) = 단순 상태가 아니라 **연구 종료 선언**
- UI: `◀ 이전 · 현재 단계 · 다음 ▶`, 게이트 실패 시 `이동 불가 + 사유`

## 설계 원칙 — 하지 않은 것
검증 전 확장 금지. 다음은 **의도적으로 넣지 않았다**:
- 채팅 / SNS / 팀협업 / 실시간 공유 / 복잡한 에디터
- workflow table · subtask · approval · automation · **state machine** · history · 알림
- 별도 워크플로 엔티티 (노트에 `stage` 컬럼 하나만 추가)
- `research_question` 별도 필드 (질문은 `topic` 재사용)

> 별도 엔티티로 가지 말고 노트에 stage 하나 추가해서 "질문→연구→증거→분석→결정" 흐름이
> 실제로 유용한지 먼저 검증한다. 유용성이 실측되면 그때 분리해도 늦지 않다.

## 로드맵
- [x] Phase 1 — 4섹션 + 주장≠증명
- [x] Phase 2 — 출처 연결
- [x] Phase 3 — stage 워크플로
- [ ] Phase 4 — 결정 기록 (결정/이유/대안/반려 이유)
- [ ] Phase 5 — AI 협업 (AI 수집·분류 → 사람 판정)
- [ ] Phase 6 — 지식 그래프 (노트↔노트, 결정↔증거, 프로젝트↔연구)

한 줄: **노트 앱 → 연구 시스템 → AI 연구 워크벤치 → 개인 지식 그래프.**

## FL 런타임 함정 기록 (이 페이지를 만들며 실제로 밟은 것)
- **헬퍼명 전역 충돌**: `note-card`가 `notes.flx`와 같은 이름 → 전역 네임스페이스 덮어씀. `r-note-card`로 고유화.
- **1글자 파라미터 가림**: 파라미터 `s`가 `_styles.flx`의 전역 `(defn s …)`를 가려 `(get s …)`가 전부 `null`(독립실행=정상/서버=실패). `src`/`st`로 변경.
- **validator `?` 오탐**: `?`접미 함수의 *호출*을 "정의 없음"으로 오탐 → `proof-gap` (? 제거).
- 동적 라우트 회피(정적 `/research`), `act` 예약어 회피(`action` 필드), `db-one` 없음(`db-query`+`first`), ALTER는 `try/catch`, db row는 `(get row "col")` 문자열 키.
