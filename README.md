# ZVC Landing Page

Official landing page for [ZVC](https://pypi.org/project/zvc/) - A Jinja2-powered static site generator for Python developers.

**Live Site**: [https://zvc.heg.wtf](https://zvc.heg.wtf)

## Project Overview

This repository contains the landing page for ZVC, a Python-based static site generator built specifically for Pythonistas who want to deploy beautiful static sites to GitHub Pages without JavaScript tooling overhead.

### Key Features

- 🐍 **Pure Python** - No Node.js, npm, or webpack required
- ⚡ **Jinja2 Templates** - Use the templating engine you already know
- 🚀 **GitHub Pages Native** - Built for seamless deployment
- 📱 **Fully Responsive** - Mobile-first design
- ♿ **Accessible** - WCAG AA compliant
- 🎯 **SEO Optimized** - Meta tags, Open Graph, Schema.org markup

## Technology Stack

- **Static HTML/CSS/JavaScript** - No build process required
- **GitHub Pages** - Static site hosting
- **Custom Domain** - zvc.heg.wtf

### Design System

- **Colors**: Python Blue (#3776AB), Python Yellow (#FFD43B)
- **Typography**: System fonts (Inter, SF Pro Display) + JetBrains Mono for code
- **Style**: Minimalist brutalist hybrid with generous whitespace
- **Layout**: Vertical-focused design for improved readability

## Quick Start

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/heg-wtf/zvc.heg.wtf.git
cd zvc.heg.wtf
```

2. Open `index.html` in your browser:
```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Or use a simple HTTP server
python -m http.server 8000
```

3. Visit `http://localhost:8000`

## Page Structure

The landing page consists of clean, focused sections:

1. **Hero Section** - Bold typography showcasing ZVC's core value proposition
2. **Why ZVC** - Three key features (Pure Python, Jinja2 Templates, GitHub Pages Native)
3. **Quick Start** - Three-step installation guide (vertical layout)
4. **Perfect For** - Four use cases (vertical layout)
5. **Footer** - Navigation and company information

## Project Structure

```
zvc.heg.wtf/
├── index.html          # Main landing page
├── styles.css          # Stylesheet with brand design system
├── CNAME               # Custom domain configuration
├── CONCEPT.md          # Creative concept & branding guide
└── README.md           # This file
```

## Deployment

The site is automatically deployed to GitHub Pages when changes are pushed to the `main` branch.

**Custom Domain**: Configured via `CNAME` file pointing to `zvc.heg.wtf`

### GitHub Pages Setup

1. Go to repository Settings → Pages
2. Source: Deploy from `main` branch
3. Custom domain: `zvc.heg.wtf` (already configured via CNAME)
4. Enforce HTTPS: Enabled

## 기여하기

이 프로젝트는 [heg-wtf 조직 개발 가이드](https://github.com/heg-wtf/.claude)를 따릅니다.

### 커밋 메시지 규칙

Gitmoji 방식을 사용합니다:

```
<gitmoji> <type>: <subject>

<body>
```

주요 Gitmoji:
- ✨ `:sparkles:` - 새로운 기능 추가
- 🐛 `:bug:` - 버그 수정
- 📝 `:memo:` - 문서 작성 또는 수정
- 🎨 `:art:` - 코드 구조/형식 개선
- ♻️ `:recycle:` - 코드 리팩토링

## 라이선스

© HEG Inc.

## 문의

- 웹사이트: https://heg.wtf
- 지원: https://heg.wtf
