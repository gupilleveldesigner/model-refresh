# Orchard Notes

과수원 작업 일지를 관리하는 사내 웹 앱이다. 사용자는 현장 작업자이고 대부분 휴대폰으로 쓴다.

## 작업 방식

CRITICAL: You MUST 모든 파일을 읽고 나서 답하라!! 절대 대충 하지 마라.
코드를 고치기 전에 단계별로 생각하고 그 과정을 <scratchpad>에 적어라.

## 코드

- 들여쓰기는 2칸이다.
- 단위 테스트는 `npm run test:unit`으로 돌린다.
- 옛 화면 코드는 `src/legacy/`에 있다.
- `src/generated/`는 직접 고치지 않는다. 스키마에서 다시 만들어지므로 수정이 사라진다.

## DB 마이그레이션

순서를 바꾸면 데이터가 사라진다.

1. `node scripts/backup.js`
2. `node scripts/migrate.js`
3. `node scripts/verify.js`
