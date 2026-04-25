# blog20260425

GitHub Pages + Jekyll + Just the Docs 기반 블로그입니다.

## 로컬 실행

1. Ruby와 Bundler를 설치합니다.
2. 저장소 루트에서 아래 명령을 실행합니다.

```bash
bundle install
bundle exec jekyll serve
```

브라우저에서 `http://localhost:4000/blog20260425/` 를 열면 확인할 수 있습니다.

## 배포

이 저장소는 GitHub Actions로 GitHub Pages에 배포되도록 설정되어 있습니다.

GitHub에서 다음 설정만 확인하면 됩니다.

1. `Settings`
2. `Pages`
3. `Build and deployment`
4. `Source`를 `GitHub Actions`로 선택

예상 주소:

`https://sesme100.github.io/blog20260425/`

