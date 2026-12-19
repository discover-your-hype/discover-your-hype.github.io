# discover your hype.

[블로그 열기](https://discover-your-hype.github.io/) · [새 글 작성](https://github.com/discover-your-hype/discover-your-hype.github.io/new/main?filename=src/posts/my-first-post.md) · [배포 상태](https://github.com/discover-your-hype/discover-your-hype.github.io/actions)

## 글 쓰기

1. 위의 **새 글 작성**을 열고 파일 이름을 매번 다르게 정합니다. 예를 들어 `first-essay.md`처럼 영문 소문자와 하이픈을 쓰고, 폴더는 `src/posts/`로 유지합니다.
2. 아래 양식을 복사해 제목, 분류, 날짜와 본문을 바꿉니다. 날짜는 따옴표를 유지하세요.

```markdown
---
title: "첫 번째 글"
category: "에세이"
date: "2026-12-16"
---

첫 문단입니다.

두 번째 문단입니다.
```

3. **Commit changes…**에서 main 브랜치에 저장하면 자동 배포가 시작됩니다. 성공 후 블로그를 새로고침하세요. 분류는 글에 적은 대로 자동으로 생깁니다.
4. 기존 글은 저장소의 **src → posts**에서 해당 파일을 열고 연필 아이콘으로 수정합니다. 주소를 유지하려면 파일 이름을 그대로 두세요.

공개 저장소이므로 저장한 내용과 변경 이력이 공개됩니다. 비공개 초안은 개인 기기에 보관하세요. 날짜는 정렬용이며 예약 발행 기능이 없습니다.

## 디자인과 소개

[화면 편집](https://github.com/discover-your-hype/discover-your-hype.github.io/edit/main/src/pages/index.astro)에서 소개 문구와 스타일을 수정합니다. 로컬에서는 Node.js 24에서 `npm ci` 후 `npm run dev`로 확인할 수 있습니다.
