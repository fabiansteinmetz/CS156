
# CS156 Assignment 2: Style or Topic?

All of these notebook were run in COLAB, because I still have access to the free Google AI Pro membership that allows GPU use, and this allowed a lot of faster bigger computations. If this code is run, you will need to grant access to your workspace as it saves files on your personal drive. 

The GPU files produce zip files as output, which are used as input to the `writeup/authorship_pipeline_2.ipynb`, which is the main file.

- **Paper:** `writeup/paper/main.pdf` (source `main.tex`, all-conditions table `all_conditions.tex`)
- **Appendix D (side experiments):** `writeup/paper/appendix_D.pdf`
- **Main notebook, run top to bottom with all outputs:** `writeup/authorship_pipeline_2.ipynb`. Its section numbers match the paper.
- **Reused Assignment 1 code:** `writeup/assignment1.py` (imported by the notebook)
- **GPU notebooks (ran on Colab, shown without outputs):** `writeup/colab/`
  - `bert_compute_colab.ipynb`: frozen and fine-tuned BERT (Section 6)
  - `style_prediction_colab.ipynb`: the three encoders, the RoBERTa ladder and Appendix D (Sections 7, 8)
  - `tinyllama_colab.ipynb`: TinyLlama, frozen and LoRA author models (Section 9)

  Their results are loaded by the main notebook from `writeup/cache/`.
- **Figures:** `writeup/figures/`
- **Project Gutenberg book list:** `writeup/gutenberg_books.csv`. The notebook downloads the texts.

**Order of execution:** first the Colab notebooks, then the main notebook.

**Data:** the essays (PDFs), the chunks, the cached model outputs and the generated text are not in this repository, because they contain my roommate's private writing. The notebook therefore cannot be re-run from scratch here, but every number, table and figure in the paper is in its saved outputs.

**Requirements:** `writeup/requirements.txt`
