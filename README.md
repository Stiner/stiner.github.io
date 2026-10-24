# stiner.github.io

Stiner's Blog - [Quartz v5](https://quartz.jzhao.xyz/) 기반 GitHub Pages 블로그 (https://stiner.github.io)

## 로컬 실행

Node.js 22 이상 필요.

```bash
npm ci
npx quartz plugin install
npx quartz build --serve
```

http://localhost:8080 에서 확인.

## 글 작성

- 옵시디언에서 `content/` 폴더를 vault로 연다.
- 글은 `content/posts/`, 이미지는 `content/attachments/`에 둔다.
- 헤더는 `content/templates/포스트 헤더.md`를 참고한다. (`templates/`는 사이트에 게시되지 않음)
- 사이트 설정은 `quartz.config.yaml`.

## 배포

`master`에 push하면 GitHub Actions(`.github/workflows/deploy.yml`)가 빌드해서 GitHub Pages에 배포한다.
