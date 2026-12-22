# 산책냥 🐾

> 나와 내 고양이가 진짜 동네를 걸으며, 다닌 곳에 아지트를 지어 가는 위치 기반 앱

동네의 장소에 도착해 체크인하면 그곳에 아지트가 생기고, 다시 찾을수록 아지트가 자랍니다.
걸어 다닌 만큼 지도의 안개가 걷히며 내 고양이의 영역이 넓어집니다.

- 상태: v1 기능 완성, 실기기 검증 중
- 개발: 1인 개발 (2026.09 ~ )

## 주요 기능

| 기능 | 내용 |
| --- | --- |
| 체크인 | GPS 근접 확인 후 한 번의 탭으로 체크인, 오프라인일 때는 로컬 큐에 쌓았다가 동기화 |
| 아지트 성장 | 방문 횟수에 따라 발자국 → 박스 → 작은 집 → 캣타워 → 캣 팰리스 5단계 |
| 안개 탐험 | 다닌 곳의 지도 셀(geohash)이 걷히며 영역이 넓어짐 |
| 도착 알림 | 지오펜스로 저장한 장소 근처에 오면 알림, 알림에서 바로 체크인 |
| 추억 | 아지트에 그 순간의 사진을 남겨 장소별 기록으로 모음 (비공개 저장소, 본인만 열람) |
| 로그인 | 카카오 로그인 (서버에서 토큰 검증 후 세션 발급) |

## 기술 스택

- **앱**: Expo SDK 57, React Native 0.86, React 19, TypeScript, expo-router, Zustand
- **지도**: 카카오맵 JS SDK를 WebView로 주입
- **위치·알림**: expo-location, expo-task-manager(지오펜스), expo-notifications
- **백엔드**: Supabase (PostgreSQL + PostGIS, Edge Functions)
- **테스트·CI**: Jest, pgTAP, GitHub Actions

## 설계 원칙: 서버가 판정한다

이전 프로젝트 「보안관」에서는 점수를 앱이 직접 계산해 저장했기 때문에 사용자가 점수를 조작할 여지가 있었습니다.
산책냥은 이 문제를 처음부터 구조로 막았습니다.

- 체크인과 아지트 성장은 서버 함수(`submit_checkin`)에서만 판정합니다. 앱은 요청만 보냅니다.
- 테이블 13개에 행 수준 보안(RLS)을 적용해, 사용자는 자기 데이터만 읽고 쓸 수 있습니다.
- 성장 기준값과 반경 같은 상수는 DB 설정 테이블에 두어, 앱을 다시 배포하지 않고 조정할 수 있습니다.

## 검증

GitHub Actions에서 아래 단계를 매 커밋마다 실행합니다.

1. `expo lint` — 린트
2. `tsc --noEmit` — 타입 검사
3. `jest` — 앱 단위 테스트 413개
4. `supabase test db` — DB 함수와 보안 정책 pgTAP 테스트 208개

## 개발 방식

Claude Code와 함께 문서 중심으로 개발했습니다.

1. 기획·디자인·개발 역할별 문서로 범위와 완료 기준을 먼저 정합니다. (`docs/`)
2. 기능마다 설계 spec과 구현 plan을 씁니다. (`docs/superpowers/specs`, `docs/superpowers/plans`)
3. 서브에이전트가 작업 단위로 구현하고 리뷰합니다.
4. 모든 변경은 위 CI를 통과해야 합니다.

약 2주 동안 커밋 181개로 v1 기능을 완성했습니다.

## 폴더 구조

```
mobile/      Expo 앱
supabase/    마이그레이션, Edge Functions, pgTAP 테스트
docs/        기획·설계 문서, 기능별 spec·plan
```

## 실행

```bash
# 앱
cd mobile
npm install
npx expo start

# 로컬 DB와 테스트
supabase start
supabase test db
```

카카오맵과 Supabase 키는 `.env`에 넣어야 하며, 저장소에는 포함하지 않습니다.
