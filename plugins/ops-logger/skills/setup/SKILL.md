---
name: setup
description: Ops Logger 당일 등록 플러그인 첫 설정. claude.ai의 Ops Logger 커넥터 연결을 안내하고 연결 상태를 점검한다. 사용자가 "옵스로거 설정", "/ops-logger:setup"을 요청하거나 insert-today가 커넥터 없음·권한 없음으로 멈췄을 때 사용.
allowed-tools: mcp__claude_ai_opsLogger__me, mcp__claude_ai_opsLogger__list_sr, mcp__claude_ai_opsLogger__chat_search_conversations
---

# Ops Logger 당일 등록 첫 설정

한 사람이 처음 한 번만 한다. 입력할 값은 없다. claude.ai에서 Ops Logger 커넥터에 Google 로그인만 하면 되고, 시크릿을 받을 필요가 없다.
Claude Code는 claude.ai 계정으로 로그인돼 있어야 한다(커넥터가 그 계정을 따라온다).

## 1. 점검부터

`me`를 호출한다.

- 정상(이름·부서가 나옴) → 3단계로
- 도구가 없음 / 인증 필요 → 2단계 안내
- 그룹웨어 관리자 오류 → 이 계정에 Ops Logger 관리자 권한이 없다. 담당자(최문준)에게 요청하라고 안내하고 멈춘다

## 2. 커넥터 연결 안내

사용자에게 이렇게 안내하고 멈춘다.

1. 브라우저에서 claude.ai → 설정 → 커넥터 → **opsLogger** → 연결
2. Google 로그인 창에서 `@vntgcorp.com` 계정 선택
3. 동의 화면에서 Google Chat "보기" 권한 4개 허용 (읽기 전용이다. 메시지 보내기·수정 권한은 없다)
4. Claude Code로 돌아와 `/mcp` 입력 → `claude.ai opsLogger`가 connected인지 확인. 아니면 선택해서 인증하거나 Claude Code를 다시 연다
5. `/ops-logger:setup`을 다시 실행해 점검

커넥터 목록에 opsLogger가 없으면 조직 소유자가 아직 등록하지 않은 것이다. 담당자(최문준)에게 알리라고 안내한다.
예전에 연결해 둔 사람은 Chat 권한이 빠져 있으므로 연결 해제 후 다시 연결해야 한다.

## 3. Chat 읽기 점검

`chat_search_conversations`를 인자 없이 호출한다(내가 속한 스페이스 목록).

- 목록이 나옴 → 설정 끝. `/ops-logger:insert-today`를 안내한다
- "Google Chat 읽기 권한이 없는 로그인" → 2단계의 연결 해제 후 재연결을 안내한다
- "Google Chat 호출 실패" → 오류 문구를 그대로 담당자에게 전달하라고 안내한다

메일 문의까지 모으려면 같은 화면에서 Gmail 커넥터도 연결한다. 없어도 Chat 문의는 등록할 수 있다.

## 팀 분류표를 따로 쓰는 경우

그룹웨어서비스팀 외 조직은 `~/.ops-logger/`에 `taxonomy.md`, `classify-rules.md`를 두면 스킬이 그것을 우선 사용한다. 형식은 플러그인의 `insert-today/references/`와 같다.
단, 등록 전 코드 검증은 서버에 배포된 분류표로 하므로 서버 분류표에 없는 코드는 등록되지 않는다.
