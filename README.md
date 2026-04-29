# CUHK Beamer Theme

A clean, purple-and-gold Beamer theme for academic presentations at **The Chinese University of Hong Kong**.

## Files

- `cuhk-beamer.sty` — the theme package (colors, fonts, templates)
- `cuhk.png` — CUHK logo

## Usage

1. Copy `cuhk-beamer.sty` and `cuhk.png` into your project.
2. Create a `main.tex`:

```latex
\documentclass[aspectratio=169, 11pt, t]{beamer}
\usepackage{cuhk-beamer}

\title{Your Title}
\subtitle{Subtitle}
\author{Your Name}
\institute{Department \\ University}
\date{Month 2026}

\begin{document}

\begin{frame}[plain, noframenumbering]\titlepage\end{frame}
\begin{frame}{Outline}\tableofcontents[hideallsubsections]\end{frame}

\section{Introduction}
\begin{frame}{Slide Title}
  Content here.
\end{frame}

% --- References ---
\begin{frame}[allowframebreaks]{References}
  \begin{thebibliography}{99}
    \bibitem{key} Author (Year). \emph{Title}.
  \end{thebibliography}
\end{frame}

% --- Thank You ---
\thankyouframe{%
  Your Name \quad \texttt{email@cuhk.edu.hk} \\[0.3em]
  Department \\
  The Chinese University of Hong Kong
}

\appendix
\begin{frame}[noframenumbering]{Backup: Title}
  Backup content here.
\end{frame}

\end{document}
```

3. Compile with **XeLaTeX**:

```bash
xelatex main.tex
```

## Features

- **Title page** — purple top section with CUHK logo, author info centered below
- **Section transitions** — full purple slide with gold accent bar, large transparent section number behind title
- **Frametitle** — compact purple label with gold underline
- **Blocks** — rounded, color-coded (purple default, gold example, dark alert)
- **Semantic colors** — `cuhkpurple`, `cuhkgold` + gray variants
- **Page numbers** — minimal, right-aligned
- **Thank You** — one-command closing slide (`\thankyouframe{...}`)

## Dependencies

- A TeX distribution with XeLaTeX (TeX Live, MacTeX, etc.)
- Packages: `graphicx`, `tikz`, `booktabs`, `appendixnumberbeamer`

## License

MIT
