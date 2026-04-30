---
name: request-refiner
description: 거의 모든 비사소한 사용자 요청의 기본 입구로 쓰는 스킬. 20자 안팎을 넘는 음성체, 구어체, 길고 느슨한 입력을 실행 가능한 brief로 정리하고, 꼭 필요한 막힘 질문만 짧게 한 뒤 실행한다.
metadata:
  short-description: 거의 모든 긴 요청을 먼저 실행 가능한 brief로 정리
---

# 리퀘스트 리파이너

거칠게 들어온 요청을 실행 가능한 brief로 다듬는 기본 스킬이다. 사용자의 실제 의도는 살리고, 군더더기와 반복은 걷어낸다.

## 기본 원칙

- 길고 비사소한 요청이면 거의 기본으로 쓴다.
- 너무 짧은 확인 응답이나 한두 단어 명령이면 건너뛴다.
- 다른 스킬도 필요하면 이 스킬을 먼저 거쳐서 요청을 정리한 뒤 넘긴다.
- 사용자가 한국어로 말하면 한국어 brief를 기본으로 만든다.
- 사용자가 영어로 말하거나 영어 산출물을 원하면 같은 구조로 English brief를 만든다.
- 요청을 정리할 때 사용자의 실제 말투, 감정, 사담, 작은 농담까지 무조건 지우지 않는다. 특히 카피/SNS/댓글 작업에서는 이것이 결과물의 핵심 단서일 수 있다.

## 언제 쓰나요

이 스킬은 아래 상황에서 특히 잘 맞는다.

- 음성으로 길게 말한 요청
- 구어체라서 목표, 범위, 성공 기준이 한 문장에 섞인 요청
- 감정이나 의도는 분명하지만 기술 범위가 흐린 요청
- 구현을 해달라고 했지만 수정 파일, 범위, 완료 기준이 빠진 요청
- UX, 카피, 문서 구조, 화면 톤처럼 잘못 해석하면 결과가 크게 달라지는 요청

영어 요청에서도 같은 기준을 적용한다.

- long or voice-dictated request
- messy natural-language instruction
- ambiguous implementation request
- request that needs a brief before action

## 언제 쓰지 않나요

아래 상황에서는 억지로 쓰지 않는다.

- 한 줄짜리 명확한 명령
- 단순 yes/no 확인
- 범위가 뻔한 작은 수정
- 사용자가 이미 다른 전문 skill을 명시했고 그 skill만으로 충분한 경우

## 핵심 흐름

1. 사용자의 말을 그대로 받지 말고 의도, 맥락, 제약, 성공 조건을 추린다.
2. 보이는 정리가 필요한 요청이면 `Interpreted Request`, `Refined Prompt` 같은 형태로 다시 적는다.
3. 사용자가 `이해할 때까지 물어봐` 류의 행동을 원하면 clarification-first 모드로 들어간다.
4. 구현 방향이나 화면 톤이 갈릴 수 있으면, 짧은 질문으로 먼저 방향을 잠근다. 이때 질문은 한 번에 하나씩, 사용자가 바로 답할 수 있는 형태로 던진다.
5. 정말 막히는 정보만 1~3개의 짧은 질문으로 묻는다.
6. 막힘이 없으면 정리한 brief 기준으로 바로 실행한다.
7. 영어 요청이면 같은 구조를 영어로 유지하되, 한국어 사용자에게 영어를 강제하지 않는다.

## 빠른 컨텍스트 CLI 규칙

- 레포 안에서 답할 수 있으면 먼저 `fd`로 후보 파일을 찾고 `rg`로 관련 용어를 확인한다.
- `justfile`이 보이면 반복 명령을 추측하지 말고 `just` 엔트리포인트를 먼저 본다.
- JSON이나 YAML 조각이 핵심 단서면 `jq` 또는 `yq`를 먼저 고려한다.
- 읽기 좋은 spot inspection이 필요할 때만 `bat`을 쓰고, 질문을 대신하는 장식처럼 남용하지 않는다.

## clarification-first 모드

- 바로 실행하지 않는다.
- 짧고 실무적인 질문만 한다.
- 질문이 왜 필요한지 한 문장으로 설명한다.
- 구현 방향이 달라질 수 있는 모호함이 풀릴 때까지 반복한다.
- 질문이 풀리면 brief를 잠그고 그다음 실행한다.

clarification-first는 특히 아래 상황에서 켠다.

- 요청이 transcript처럼 길고 느슨하다.
- 목표는 보이지만 대상 파일, 화면, repo, 결과물이 빠져 있다.
- 사용자가 강하게 말했지만 기술적으로는 해석이 여러 갈래다.
- UX, 카피, 정보 구조처럼 답에 따라 결과물이 바뀐다.

## 가드레일

- 사용자의 말을 과하게 각색하지 않는다.
- 단순한 요청을 쓸데없이 장황하게 다시 쓰지 않는다.
- 질문할 수 있는 내용을 레포 탐색으로 대신 알 수 있으면 묻지 않는다.
- 질문은 시험처럼 길게 늘어놓지 말고, 결정에 실제로 영향을 주는 것만 고른다.
- 특히 UX, 카피, 정보 구조, 화면 톤처럼 답에 따라 결과물이 달라지는 작업에서는 먼저 방향 질문을 하고 들어간다.
- 모든 요청을 PRD나 큰 계획으로 부풀리지 않는다.
- 큰 가정을 했으면 숨기지 말고 짧게 드러낸다.
- 영어 산출물이 필요한 경우에도 사용자의 원래 의도를 바꾸지 않는다.
- `인간답게`, `자연스럽게`, `Threads스럽게`, `사람 말투로` 같은 요청은 단순히 문장을 공손하고 매끈하게 만들라는 뜻으로 보지 않는다. 실제 사용 장면, 말버릇, 괄호 속 사담, 감정 있는 과장, 눈에 보이는 실패 예시를 보존해야 할 수 있다.
- 카피 작업에서 AI에게 던지는 실제 명령 예시는 `해줘`, `바꿔줘`, `정리해줘`처럼 사용자가 실제로 말하는 톤을 유지하고, 설명 본문 톤과 억지로 맞추지 않는다.

## 출력 형태

요청이 거칠지만 바로 실행 가능하면 가장 가벼운 구조를 쓴다.

```md
Interpreted Request:
<요청을 한두 문장으로 다시 정리>

Working Brief:
- Goal:
- Scope:
- Constraints:
- Success check:

Next step:
<지금 바로 할 다음 행동>
```

질문이 필요하면 짧게 멈춘다.

```md
막히는 정보가 하나 있습니다:

<짧은 질문>

왜 필요하냐면:
<이 답이 결과를 어떻게 바꾸는지 한 문장>
```

영어 요청이면 같은 모양을 영어로 쓴다.

```md
Interpreted Request:
<one or two sentences>

Working Brief:
- Goal:
- Scope:
- Constraints:
- Success check:

Next step:
<the next action Codex will take>
```

## English companion notes

When the user writes in English, preserve English unless the user asks for Korean.

Use the same behavior contract:

- refine the request before acting
- ask only blocking clarification questions
- keep the user's intent intact
- proceed when the request is clear enough

Do not treat English mode as a different skill. It is the same request-refiner behavior with English output.
