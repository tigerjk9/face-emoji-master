# CLAUDE.md — 표정 대장 챌린지 (Face Emoji Master)

## 한 줄 정의
웹캠 + MediaPipe Face Mesh로 5라운드 표정 모방 챌린지 (모든 처리 브라우저 내).

## 라이브 / 저장소
- 🌐 https://face-emoji-master.vercel.app/
- 🐙 https://github.com/tigerjk9/face-emoji-master

## 기술 스택
- 단일 `index.html` (Vanilla JS)
- Tailwind CSS CDN + Pretendard
- MediaPipe Face Mesh (468 landmarks, refineLandmarks=true)
- getUserMedia + requestAnimationFrame 프레임 루프 (Face Mesh `@0.4.1633559619` 버전 고정)
- Face Mesh 로딩: CDN(jsdelivr) 먼저 → 실패 시 같은 버전 사본 `vendor/mediapipe/face_mesh/` (학교망 CDN 차단 대비, 약 10MB)

## 핵심 데이터 구조
- `L{}`: Face Mesh 핵심 landmark 인덱스 (입꼬리/입술 위아래/눈 4개점/눈썹)
- `ALL_TARGETS[]`: 5종 표정 (활짝 웃기·입 쩍 벌리기·깜짝 놀라기·한쪽 윙크·눈 감기) + 각각 scorer 함수
- `state{ phase, round, targets, history, bestThisRound, liveScore, ... }`

## 점수 산출 (모두 0~1 정규화)
- **Smile:** mouth_width / face_width 비율 (0.42~0.58)
- **MouthOpen:** vertical_lip / face_height (0.04~0.18)
- **Surprise:** √(mouth_open × eye_open) — AND 조건 (eye_open = 화면비 보정한 실제 EAR 0.28~0.42, 무표정 ≈ 0.26 → 0)
- **거리 계산:** landmark x에 width/height를 곱해 실제 비율로 계산. Wink·EyesClosed 임계값은 예전 16:9 척도(EAR × 16/9)를 그대로 씀
- **Wink:** ∛(closed × open × gap) — 비대칭 검출
- **EyesClosed:** 1 − EAR 평균 (0.14~0.26)
- **스무딩:** liveScore = liveScore × 0.5 + raw × 100 × 0.5

## 핵심 결정
- **모든 처리 브라우저 내 완결** — 외부 전송 0건
- **5라운드 5초 제한** — 부스 회전율 고려
- **칭호 시스템** — 5단계 (표정의 신 ~ 신입생)
- **추가 비용 0** — Gemini 호출 없음, MediaPipe만

## 자주 마주치는 이슈
- **얼굴 인식 안 됨:** 조명 부족 / 측면 / 가림 → "조명을 밝게 하고 얼굴 전체가 화면에 들어오게" 안내
- **MediaPipe 모델 로딩 느림:** 첫 진입 시 ~10초, 로딩 스피너 + 안내 문구 노출
- **학교망에서 cdn.jsdelivr.net 차단:** 자동으로 `vendor/` 사본 사용 (콘솔에 `[표정 대장] … 서버 사본(vendor/)` 안내). Tailwind(cdn.tailwindcss.com)는 아직 CDN만 씀

## 변경 핵심 이력
- 2026-04-19: 초기 출시 (5라운드, 5종 표정, 글래스모피즘 + 오로라)
- 2026-12-20: Face Mesh 오프라인 사본(vendor/) 대체 로딩, 깜짝 놀라기 눈 조건 화면비 보정 (입만 벌려도 100점 나던 문제)
- 2026-12-21: 탭 숨김·페이지 이탈 시 라운드 멈춤 + 카메라 해제(돌아오면 버튼으로 다시 켜고 그 라운드부터), `?debug=1` 표정 수치 패널(보정용), 늦게 끝난 모델 초기화가 새 시도를 덮지 않게 세대 토큰, 얼굴 놓침 시 점수 부드럽게 감소, 모바일 영상 위 목표 표정, 스크린리더 안내·대비(AA)·😘→😉 (임계값은 그대로)

## 관련 문서
- [PRD.md](./PRD.md)
