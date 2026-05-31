# Claude Design System

**50대+ 정보채널 전용** 디자인 시스템입니다.
가독성 최우선, 높은 대비, 시원한 글자 크기를 원칙으로 합니다.

## 파일 구조

```
claude-design-system/
├── tokens.css       # 디자인 토큰 (색상, 타이포, 간격 등)
├── components.css   # 컴포넌트 스타일 (버튼, 카드, 배지 등)
├── index.html       # 쇼케이스 / 미리보기 페이지
└── README.md
```

## 사용법

```html
<link rel="stylesheet" href="./tokens.css" />
<link rel="stylesheet" href="./components.css" />
```

## 핵심 원칙

| 항목 | 값 | 이유 |
|------|-----|------|
| 본문 최소 글자 | **20px** | 50대+ 쾌적한 독서 |
| 행간 (line-height) | **1.7** | 긴 기사도 피로감 최소화 |
| 최소 터치 영역 | **48px** | 손가락 오조작 방지 |
| 컬러 대비 | **WCAG AA 이상** | 시력 저하 대응 |
| 주요 제목 | **32px ~ 52px** | 한눈에 들어오는 헤드라인 |

## 컴포넌트 목록

- **Typography** — `.ds-h1` ~ `.ds-h4`, `.ds-body`, `.ds-body-lg`, `.ds-label`, `.ds-caption`
- **Button** — `.ds-btn--primary / --secondary / --ghost` + `.ds-btn--lg / --sm`
- **Card** — `.ds-card`, `.ds-card--hover`, `.ds-card--prominent`
- **Badge** — `.ds-badge--info / --success / --warning / --error / --neutral`
- **Tag** — `.ds-tag`, `.ds-tag--active`
- **Alert** — `.ds-alert--info / --success / --warning / --error`
- **Article** — `.ds-article` (뉴스 목록 아이템)
- **Layout** — `.ds-container`, `.ds-stack`

## GitHub 등록 방법

```bash
git init
git add .
git commit -m "init: Claude Design System v1.0"
gh repo create claude-design-system --public --push
```
