# Git 기본 사용과 문제 해결

[이번 주 실습으로 돌아가기](README.md)

Git은 **내 컴퓨터에서 파일의 변경 이력을 저장**한다. GitHub는 이를 인터넷에서 공유하는 서비스다. 이번 실습에서는 GitHub 업로드 없이 로컬 Git만 사용한다.

## 1. Git 설치 확인

Windows PowerShell에서:

```powershell
git --version
```

명령을 찾지 못한다면 [수업 설치 단계](README.md#1-먼저-무조건-따라-하기-windows-11)의 `winget install --id Git.Git -e`를 실행하고 PowerShell을 새로 연다.

## 2. 첫 변경 이력 기록

`python-study` 프로젝트 폴더에서:

```powershell
git status
git add shopping.py
git commit -m "Add shopping calculator"
git log -1 --oneline
```

`uv init`은 보통 프로젝트에 Git 저장소도 함께 만든다. `not a git repository` 오류가 나오면 `python-study` 폴더인지 확인한 뒤 다음을 한 번 실행한다.

```powershell
git init
```

## 3. 이름과 이메일을 설정하라는 오류

Git 커밋 시 `Please tell me who you are`가 나오면 **본인 이름·이메일**로 설정한다.

```powershell
git config --global user.name "본인 이름"
git config --global user.email "본인 이메일"
```

이름과 이메일은 Git 커밋에 기록된다. **원치 않는 개인정보가 포함되지 않도록** 공개할 저장소에서는 사용할 정보를 신중히 고른다. 설정 후 다시 `git commit -m "Add shopping calculator"`을 실행한다.

## 4. 코드를 수정한 뒤 확인하기

```powershell
git status
git diff
git add shopping.py
git commit -m "Handle missing prices and discounts"
```

`git diff`를 보고 예상하지 못한 수정이 있으면 무작정 커밋하지 않는다. `.venv/`, 비밀번호, API 키, 개인 정보는 Git에 추가하지 않는다. `git add .` 대신 **필요한 파일만 선택**해서 추가하는 습관을 들인다.

공식 참고: [Git 문서](https://git-scm.com/doc) · [GitHub 첫 단계](https://docs.github.com/en/get-started/start-your-journey/about-github-and-git)
