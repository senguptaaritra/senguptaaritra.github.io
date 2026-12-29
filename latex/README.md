# CV source

Builds `resume/Aritra_Sengupta_CV.pdf` with moderncv v2 (from TeX Live).

```sh
cd latex
pdflatex main && bibtex main && pdflatex main && pdflatex main
cp main.pdf ../resume/Aritra_Sengupta_CV.pdf
```
