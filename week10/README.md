# 10주차: 수료 과제 — 나의 Git 수료 페이지 만들기 🎓

마지막 과제는 지난 9주 동안 배운 것을 총동원해 **나의 수료 기록**을 남기는 것입니다.
각자 편한 시간에 위에서부터 순서대로 진행하세요.

> **결과물:** 누구나 접속할 수 있는 **멘토링 수료 웹사이트**
> 👉 https://hgeniee.github.io/git-mentoring/
>
> 각자 만든 **수료 페이지**가 GitHub Pages로 실제 인터넷에 공개되고, 튜터가 [졸업 앨범](./album.md)에 이름을 올려 드립니다.
> 수료 후에도 링크를 이력서나 프로필에 걸어 둘 수 있어요.

## 🎯 학습 목표

- `git log`, `git shortlog` 로 지금까지의 기록을 돌아본다.
- Fork → branch → commit → PR → 리뷰 흐름을 처음부터 끝까지 혼자 해 본다.

## 🎒 준비물

- [ ] Git 설치, GitHub 로그인 된 노트북
- [ ] 9주차에 만든 프로필 README

---

## 0. 10주 돌아보기

`git-mentoring` 에서 지금까지 쌓인 기록을 확인합니다.

```bash
cd ~/git-mentoring
git switch main
git pull upstream main
git log --oneline | wc -l          # 이 저장소에 쌓인 전체 커밋 수
git shortlog -sn --no-merges       # 사람별 커밋 수 순위 🏆
git log --oneline --graph -n 20    # 최근 기록을 그림으로
```

> 💡 여기서 확인한 내용은 수료 페이지의 "10주 돌아보기"에 적습니다.

---

## 1. 내 수료 페이지 만들기

`week10/members/본인이름.md` 에 나만의 수료 페이지를 만듭니다. Merge되면 **웹사이트의 한 페이지**가 됩니다.
작성 예시: [튜터의 수료 페이지](./members/hgeniee.md)

```markdown
# 홍길동

> 한 줄 소개를 여기에 적어 주세요.

- GitHub: [@MY-ID](https://github.com/MY-ID) (9주차에 만든 프로필 README가 보이는 곳)
- 졸업 앨범에 남길 한 단어:

## 📊 10주 돌아보기

- 저장소의 전체 커밋 수:
- 내 커밋 수:

## 🧰 10주 동안 배운 것 중 가장 쓸모 있는 명령어 3가지

1. `명령어` — 이유
2. `명령어` — 이유
3. `명령어` — 이유

## 💥 가장 기억에 남는 에러와 해결 방법

## 🌱 앞으로 Git으로 해 보고 싶은 것

## 💌 수료 소감
```

**진행 방법**

```bash
git switch main
git pull upstream main
git switch -c week10-hong
# week10/members/홍길동.md 작성 후 저장
git add week10/members/홍길동.md
git commit -m "Add: 10주차 홍길동 수료 페이지"
git push origin week10-hong
```

GitHub에서 PR 제목 `[10주차] 홍길동 수료 페이지` 로 PR을 보냅니다.

> 💡 Merge되면 1~2분 뒤 `https://hgeniee.github.io/git-mentoring/week10/members/본인이름.html` 에서 확인할 수 있어요.
> Markdown 파일(`.md`)이 사이트에서는 `.html` 페이지로 바뀌어서 보입니다.

---

## 📮 제출 정보

| 항목 | 값 |
|---|---|
| 브랜치 이름 | `week10-이름` (예: `week10-hong`) |
| 파일 경로 | `week10/members/본인이름.md` |
| 커밋 메시지 | `Add: 10주차 홍길동 수료 페이지` |
| PR 제목 | `[10주차] 홍길동 수료 페이지` |

> ⚠️ **본인 파일만** 새로 만드세요. `album.md` 는 튜터가 채웁니다.

---

## ✅ 제출 체크리스트

- [ ] `git shortlog` 로 10주간의 기록을 확인했다
- [ ] 수료 페이지에 졸업 앨범에 남길 한 단어를 적었다
- [ ] `week10-이름` 브랜치에서 `week10/members/본인이름.md` 를 작성하고 commit 했다
- [ ] 내 저장소(origin)로 push 하고 원본 저장소로 Pull Request를 생성했다

---

## 🌍 다음 단계 — 진짜 오픈소스에 첫 기여하기

| 어디서? | 무엇을? |
|---|---|
| [first-contributions](https://github.com/firstcontributions/first-contributions) | 전 세계 입문자들이 Fork → PR을 연습하는 저장소. 이 멘토링에서 한 것과 똑같은 흐름이라 바로 해 볼 수 있어요 |
| [good first issue 토픽](https://github.com/topics/good-first-issue) | 입문자에게 맡기기 좋은 Issue를 모아 둔 프로젝트들 |
| 평소 쓰는 라이브러리·문서 | 오타, 깨진 링크, 번역 등 작은 것부터 Issue → PR |

**10주 동안 수고 많았습니다. 수료를 축하해요! 🎉**
