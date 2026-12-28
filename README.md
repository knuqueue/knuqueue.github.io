# SAM Lab homepage

System Analysis & Modeling Lab, Department of Industrial Engineering, Kangwon National University.
[al-folio](https://github.com/alshedivat/al-folio) (Jekyll) 기반 사이트입니다. 내용은 마크다운/데이터 파일만 고치면 됩니다.

## 무엇을 고치면 되나

| 하고 싶은 일 | 고칠 파일 |
|---|---|
| 논문 추가 | `_bibliography/papers.bib` 에 항목 추가 (맨 위에 붙여넣기) |
| 수상/과제/졸업 소식 추가 | `_pages/news.md` 의 해당 연도 아래에 한 줄 추가 |
| 최근 과제 추가 | `_data/recent_projects.yml` 맨 위에 항목 추가 (홈, Research에 자동 반영) |
| 구성원 추가/졸업 처리 | `_pages/members.md` (Graduate Students / Alumni) |
| 학회 발표, 수상 목록 | `_pages/publications.md` |
| 데이터셋 공개 | `_pages/repository.md` |
| 강의 추가 | `_teachings/` 에 파일 추가 후 `_pages/courses.md` 가 자동 표시 |
| 사진, 이미지 | `assets/img/` 에 넣기 |
| 사이트 제목, 푸터, 설정 | `_config.yml` |
| 공사 중 안내 끄기 | `_config.yml` 의 `under_construction` → `enabled: false` |
| 글꼴, 색 등 스타일 | `assets/css/custom.css` |
| 새 페이지 | `_pages/` 에 `.md` 파일 생성 (`nav: true`, `nav_order: 숫자` 로 메뉴 위치 지정) |

GitHub 웹에서 파일을 열어 연필 아이콘으로 수정하고 커밋하면 자동 배포됩니다. (약 4~5분)

## 배포 방식

`main` 에 push 하면 GitHub Actions(`.github/workflows/deploy.yml`)가 사이트를 빌드해 `gh-pages` 브랜치에 올립니다.
GitHub 저장소 **Settings → Pages → Source: Deploy from a branch → `gh-pages` / (root)** 로 설정되어 있어야 합니다.

## 로컬에서 미리보기 (선택)

```bash
docker compose up   # http://localhost:8080
```

## 보관 중인 내용

- QuarrySim 소개 페이지: `_archive/quarrysim-research-section.html` (현재 게시 안 함)
- 이전 HTML 사이트의 스타일: `_archive/legacy-style.css`
- 이전 HTML 페이지 원본은 git 이력(`alfolio-migration` 이전 커밋)에 있습니다.
