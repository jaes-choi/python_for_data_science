# 이번 주 실습: uv + Git + AI 에이전트로 Python 프로그램 만들기

**설명은 나중에!** 아래 순서대로 따라 하면 개발환경을 준비하고 AI 에이전트와 함께 첫 프로그램을 만들 수 있다.

**준비:** Windows 11, 인터넷, PowerShell, ChatGPT 로그인 계정. macOS/Linux 사용자는 [운영체제별 설치 안내](05-macos-linux.md)를 먼저 본다.

## 1. 먼저 무조건 따라 하기 (Windows 11)

### ① uv·Git·VS Code 설치

PowerShell을 열고 **한 줄씩 실행**한다.

```powershell
winget install --id astral-sh.uv -e
winget install --id Git.Git -e
winget install --id Microsoft.VisualStudioCode -e
```

설치 후 **PowerShell을 닫고 다시 연다.**

### ② VS Code 확장 설치 (Python + Notebook + AI 에이전트)

```powershell
code --install-extension ms-python.python
code --install-extension ms-toolsai.jupyter
code --install-extension OpenAI.chatgpt
```

마지막 명령은 AI 코딩 에이전트 **Codex**를 설치한다. [Codex 공식 안내](https://developers.openai.com/codex/ide)

### ③ 실습 폴더와 Python 환경 준비

```powershell
uv init --no-package python-study
cd python-study
uv add --dev ipykernel
code .
```

- 이미 `python-study` 프로젝트를 만들었다면 `uv init`은 생략하고 해당 폴더에서 이어서 실행한다.
- `code .`을 실행하면 VS Code가 실습 폴더를 연다.
- 처음에는 Python이 따로 설치되어 있지 않아도 uv가 필요한 환경을 준비한다.

### ④ Codex 로그인하기

VS Code 왼쪽에서 **Codex**를 열고 **Sign in with ChatGPT**로 로그인한다. 아이콘이 보이지 않으면 `Ctrl+Shift+P` → `Codex: Open Codex Sidebar`를 실행한다. 계정이나 학교 정책에 따라 이용 가능 여부와 한도가 다를 수 있다.

### ⑤ AI에게 첫 프로그램 만들기 요청

Codex에 아래 문장을 **그대로 복사**한다.

> 현재 프로젝트에 `shopping.py` 파일을 만들어 줘.
> 
> 우유는 1,000원, 빵은 2,500원, 라면은 800원이야. 우유 2개, 빵 3개, 라면 5개를 구매했어.
> 
> 상품별 금액과 총액을 출력하는 간단한 Python 프로그램을 작성해 줘.
> 외부 패키지는 사용하지 말고 다른 파일은 수정하지 마.
> 변경한 코드를 보여 주고 실행 방법도 알려 줘.

**Codex가 제안한 파일 변경을 확인한 뒤** VS Code 터미널(`Ctrl + 백틱`)에서 실행한다.

```powershell
uv run python shopping.py
```

**성공 기준:** 우유 2,000원 + 빵 7,500원 + 라면 4,000원 = **총 13,500원**이 출력된다.

### ⑥ Git으로 첫 버전 저장하기

Git은 **코드 변경 이력을 기록**하는 도구다. VS Code 터미널에서 다음을 실행한다. 아직 GitHub에 업로드하는 단계는 아니다.

```powershell
git status
git add shopping.py
git commit -m "Add shopping calculator"
git log -1 --oneline
```

마지막에 방금 만든 커밋이 보이면 성공이다. 사용자 이름·이메일 설정 메시지가 나오거나 Git 저장소가 아니라는 오류가 나면 [Git 문제 해결](10-git.md)을 참고한다.

### ⑦ Notebook도 한 번 실행하기

VS Code에서 `Ctrl+Shift+P` → `Create: New Jupyter Notebook` → **Select Kernel → Python Environments → 프로젝트의 `.venv`**를 선택한다. 첫 셀에 입력하고 `Shift+Enter`로 실행한다.

```python
print("Hello, Python!")
```

화면에 `Hello, Python!`이 나오면 성공이다. `Ctrl+S`로 `hello.ipynb`를 저장한다. 커널 선택 화면이 다르면 [그림으로 보기](09-detailed-setup.md#7-첫-notebook-만들고-실행하기)를 참고한다.

## 2. 현실에서 쓰는 형태로 바꿔 보기

이번에는 코드를 직접 처음부터 작성하지 말고, **Codex에게 요구사항을 바꿔서 요청**한다.

### 실습 A — 없는 상품도 처리하기

> 쇼핑 목록에 딸기 1개를 추가해 줘. 딸기는 가격표에 없으니 프로그램이 멈추지 않고 '가격 미등록: 딸기'라고 표시한 뒤, 가격을 아는 상품들만 합산하도록 수정해 줘.

**확인:** 오류 없이 실행되고 총액은 여전히 **13,500원**이어야 한다.

### 실습 B — 할인 규칙 추가하기

> 총액이 10,000원 이상이면 10% 할인해 줘. 할인 전 금액, 할인 금액, 최종 결제 금액을 표시해 줘. 기존 딸기 미등록 처리도 유지해 줘.

**확인:** 할인 전 **13,500원**, 할인 **1,350원**, 최종 **12,150원**.

## 3. 몇 가지 Best Practices 직접 해 보기

아래 과제도 Codex에 요청하고 **실행 결과를 직접 확인**한다.

| 습관 | AI에게 요청할 내용 |
|---|---|
| **Git으로 변경 확인하기** | 변경 후 `git diff`로 무엇이 바뀌었는지 살펴보고, 확인한 변경만 커밋한다. |
| **테스트하기** | "기본 합계 13,500원과 할인 후 12,150원이 맞는지 자동 테스트를 작성하고 실행해 줘." |
| **작게 수정하기** | "이번에는 출력 형식만 보기 좋게 바꿔 줘. 계산 방식은 바꾸지 마." |
| **이해하고 검토하기** | "변경한 줄과 변경 이유를 초보자 눈높이로 설명해 줘." |
| **안전하게 사용하기** | "다른 파일 삭제·외부 전송·추가 설치는 하기 전에 먼저 알려 줘." |

**핵심 습관:** AI가 "완료"라고 답해도, 실제로 실행해서 숫자와 결과를 확인해야 한다.

## 4. 더 깊이 공부하고 싶다면

이번 수업에서는 위 실습만 마쳐도 충분하다. 원리·문제 해결·다른 운영체제 설정은 아래에서 필요할 때 찾아본다.

- [설치 화면과 명령어 상세 설명](09-detailed-setup.md)
- [Python·가상환경](01-install.md) / [uv 패키지 관리](02-packages.md) / [프로젝트 관리](03-projects.md)
- [설치 오류 해결](04-troubleshooting.md) / [macOS·Linux](05-macos-linux.md)
- [VS Code·Notebook 자세히](07-vscode.md) / [VS Code 단축키](08-shortcuts.md)
- [Git 기본 사용·초기 설정](10-git.md) / [기존 Python·Anaconda 사용 시 참고](06-advanced.md)

**참고:** Codex 확장이 열리지 않거나 로그인할 수 없다면 [공식 Codex IDE 안내](https://developers.openai.com/codex/ide)를 확인하고 강사에게 알려 준다. AI 서비스 사용 가능 여부는 계정과 이용 환경에 따라 다를 수 있다.
