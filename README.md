# CV in LaTeX

An older version of my CV, written in LaTeX. GitHub Actions builds the PDF and adds it to a release after each change.

**This is not my current CV.** For my latest experience, see [my GitHub profile](https://github.com/ramezlahzy) or [LinkedIn](https://www.linkedin.com/in/ramez-lahzy-68727a33b/).

## Build it

You need a LaTeX distribution such as TeX Live or MacTeX.

```bash
make
```

| File | Role |
|---|---|
| `main.tex` | The CV |
| `Makefile` | Builds the PDF |
| `.github/workflows/build-cv.yml` | Builds and releases the PDF on GitHub |
