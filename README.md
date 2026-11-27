# YouTube Recommendation Simulation

Independent research project — Shane Cumberbatch, Penn State University.

## Research question
How does combining predicted video performance with simulated viewer preferences affect recommendation rankings?

## Parent research
See [parent papers](parent_papers/README.md) and [original code](parent_code/README.md).

## Methodology
1. Reproduce Srba et al.'s recommendation and home-page trend visualizations using `rq2-trends.ipynb` and the authors' data.
2. Train XGBoost on YouTube Studio analytics using separate training, test and validation sets.
3. Compare popularity-only, preference-only and hybrid ranking for Gaming, Comedy, Reaction and Mixed viewer profiles.

## Repository guide
- `parent_papers/`: references and permitted paper PDFs.
- `parent_code/`: upstream links and original analysis notebooks.
- `notebooks/`: original project Colab notebooks.
- `src/`: reusable simulation code.
- `data/`: data documentation; raw analytics excluded from version control.
- `results/`: figures and evaluation outputs.
- `report/`: research report and presentation.

## Setup
Use Google Colab or install dependencies with `pip install -r requirements.txt`.

## Status and limitations
The parent trend notebook was executed in Colab and two graphs were regenerated. The original live YouTube audit was not rerun. The simulation is not YouTube's proprietary algorithm and does not establish real viewer behavior. Add the actual project notebooks and verified results before claiming numerical findings.
