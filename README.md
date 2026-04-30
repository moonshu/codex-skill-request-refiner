# Codex Skill: Request Refiner

긴 요청, 음성 입력, 정리가 덜 된 지시를 Codex가 바로 실행하기 전에 **실행 가능한 brief**로 바꿔주는 작은 Codex skill입니다.

English version: [README.en.md](README.en.md)

## 이 스킬은 무엇인가요?

`request-refiner`는 사용자의 말을 더 예쁘게 다시 쓰는 스킬이 아닙니다.

핵심 역할은 이겁니다.

- 사용자의 진짜 목표를 먼저 찾습니다.
- 범위, 제약, 성공 기준을 나눕니다.
- 꼭 필요한 질문만 짧게 합니다.
- 충분히 명확하면 질문을 늘리지 않고 바로 다음 작업으로 넘어갑니다.
- Codex가 성급하게 엉뚱한 구현으로 들어가는 일을 줄입니다.

## 어떤 상황에서 쓰나요?

이런 요청에 잘 맞습니다.

- 음성으로 길게 말한 요청
- 하고 싶은 건 분명하지만 기술 범위가 흐린 요청
- 여러 목표가 한 문장에 섞인 요청
- 구현을 해달라고 했지만 성공 기준이 빠진 요청
- UX, 카피, 문서 구조처럼 잘못 해석하면 결과가 크게 달라지는 요청

이런 요청에는 굳이 쓰지 않아도 됩니다.

- 한 줄짜리 명확한 명령
- 단순 확인 질문
- 아주 작은 수정
- 이미 다른 전문 skill을 명시해서 충분히 구조가 잡힌 요청

## 어떻게 작동하나요?

Codex가 이 skill을 읽으면 대략 이런 순서로 움직입니다.

1. 사용자의 요청을 그대로 실행하지 않고 먼저 의도를 읽습니다.
2. 목표, 범위, 제약, 성공 기준을 분리합니다.
3. 필요한 경우 `Interpreted Request` 또는 `Working Brief`로 짧게 정리합니다.
4. 막히는 정보가 있으면 질문합니다.
5. 질문이 필요 없으면 정리된 brief 기준으로 바로 실행합니다.

즉, `request-refiner`는 Codex 앞에 붙는 **요청 정리 필터**에 가깝습니다.

## 빠른 예시

사용자 요청:

```text
이 레포 좀 정리하고 리드미도 좀 보기 좋게 만들고 빌드도 되는지 확인해 줘.
근데 너무 크게 갈아엎지는 말고.
```

`request-refiner`가 정리하면:

```md
Interpreted Request:
레포를 크게 리팩터링하지 않고, README 정리와 기본 빌드 확인까지만 진행하려는 요청입니다.

Working Brief:
- Goal: README를 더 읽기 쉽게 만들고 기본 빌드 상태를 확인합니다.
- Scope: 문서 정리와 최소 검증만 포함합니다.
- Constraints: 관련 없는 구조 변경이나 대규모 리팩터링은 하지 않습니다.
- Success check: README가 명확해지고, 빌드가 통과하거나 실패 이유가 분명히 정리됩니다.

Next step:
README와 실행 스크립트를 먼저 확인한 뒤 가장 작은 수정 범위를 제안합니다.
```

질문이 필요한 경우:

```md
I need one detail before I can safely proceed:

어느 페이지를 수정하면 되나요?

Why it matters:
"페이지를 좋게 만들어줘"는 레이아웃, 문구, 색상, 전환율 개선 중 무엇인지에 따라 작업이 완전히 달라집니다.
```

## 설치 방법

이 저장소를 받은 뒤 `request-refiner/` 폴더를 Codex skills 폴더로 복사합니다.

```bash
mkdir -p ~/.codex/skills
cp -R request-refiner ~/.codex/skills/request-refiner
```

스킬을 Git으로 계속 관리하고 싶다면 symlink로 연결할 수도 있습니다.

```bash
mkdir -p ~/.codex/skills
ln -s /path/to/codex-skill-request-refiner/request-refiner ~/.codex/skills/request-refiner
```

Codex에 바로 보이지 않으면 Codex를 다시 시작해 보세요.

## 사용 방법

Codex에서 명시적으로 호출합니다.

```text
$request-refiner
```

또는 이렇게 말해도 됩니다.

```text
이 요청을 바로 실행하지 말고 request-refiner로 먼저 정리해줘:
<정리가 덜 된 요청>
```

## 내 방식에 맞게 커스터마이징하기

이 repo에는 Codex가 읽을 수 있는 커스터마이징 가이드가 들어 있습니다.

- [CUSTOMIZE_WITH_CODEX.md](CUSTOMIZE_WITH_CODEX.md)
- [AGENTS.md](AGENTS.md)

이 repo를 Codex에서 열고 이렇게 말해 보세요.

```text
Read CUSTOMIZE_WITH_CODEX.md and help me adapt request-refiner for my own workflow.
```

한국어로는 이렇게 요청해도 됩니다.

```text
CUSTOMIZE_WITH_CODEX.md를 읽고, 내 작업 방식에 맞게 request-refiner를 커스터마이징해줘.
수정 전에 어떤 부분을 바꿀지 먼저 계획을 보여줘.
```

## 파일 구조

```text
request-refiner/
  SKILL.md
  agents/openai.yaml
  assets/
    request-refiner.png
    request-refiner-small.png
    request-refiner-small.svg
examples/
  before-after.md
CUSTOMIZE_WITH_CODEX.md
AGENTS.md
```

## 먼저 바꿔볼 만한 곳

내 workflow에 맞게 바꾸고 싶다면 `request-refiner/SKILL.md`에서 아래 섹션부터 보면 됩니다.

- `When To Use`
- `Core Behavior`
- `Clarification-First Mode`
- `Output Shape`

## 공개 안전성

이 repo에는 아래 항목을 넣지 않는 것을 원칙으로 합니다.

- API key
- token
- 개인 로컬 경로
- 사내/고객 정보
- 특정 개인 프로젝트에만 맞는 비공개 지시

## 라이선스

MIT
