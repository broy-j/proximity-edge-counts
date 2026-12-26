# Changing the Edge Count of a Unit Disk Graph by Moving at Most k Points

**Bodhayan Roy** · Indian Institute of Technology Kharagpur  
**Vorapong Suppakitpaisarn** · The University of Tokyo

[Read the 136-page paper](Proximity_Edge_Counts.pdf) · [LaTeX source](Proximity_Edge_Counts.tex)

How much can the edge count of a unit disk graph change when at most $k$ points move by a bounded distance? The objective is the absolute net change. Adding one edge and deleting another leaves the count unchanged.

The paper gives approximation algorithms for fixed and input-dependent movement radii, together with hardness results. It also studies prescribed directions of change and the minimum number of points needed to reach a target.

## Use of artificial intelligence

OpenAI's ChatGPT generated the mathematical results and wrote the entire text of this paper. Its contributions included designing algorithms and reductions, formulating theorems and lemmas, developing and revising proofs, and searching for counterexamples. It also prepared the figures, designed and ran computational tests, checked the arguments and reviewed the related literature.

The authors formulated the research questions, guided the investigation, examined and verified the proofs, helped refine the exposition and take full responsibility for this paper.

## Build the PDF

With a full TeX Live installation, run the following from the repository root. The source includes the figures and bibliography.

```sh
for pass in 1 2 3; do
  pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error Proximity_Edge_Counts.tex || exit 1
done
```
