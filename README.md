Setup

Dataset: about 1,175 rows taken from 100+ journal papers (BCZT_Master_Dataset_Dopant_Recalculated.xlsx).

Plan: a 2×3 matrix of pipelines.

Rows: pure composition (1-x) and composition + dopants (2-x).

Columns: 
experimental (i), theoretical (ii) and combined (iii) descriptors.

Shared rules across pipelines:

Outliers above d33 = 800 are removed.

Train/test splits are grouped by journal (leakage-safe).

Results are reported as full-dataset pooled out-of-fold scores.



Completed pipelines

Pipeline	Descriptors	Best model	R²
1-i	Experimental only	CatBoost	0.18
1-ii	Theoretical only	LightGBM (tuned)	0.02
1-iii	Combined	Ridge (α=300)	0.22
1-i: the full 29-step workflow, covering cleaning, EDA, benchmarking, tuning, uncertainty and candidate generation.
Random splits gave R² ≈ 0.63–0.65. That number is inflated by leakage between papers on the same compositions, so it isn't reportable.
1-ii: final model uses 8 features (VEN/NC-B, EPA, EA-MB, SFB, MVB, EVRB, t and measurement temperature). Theoretical descriptors alone carry almost no signal.
1-iii: final model uses 12 features chosen by composite importance plus VIF pruning.
The strongest drivers are Tc, sintering temperature, calcination temperature, grain size and measurement temperature.
RMSE is 147.8 against a naive baseline of 167.5.
About 72.5% of predictions fall within ±50% of the measured value.
The final model is saved as pipeline1iii_final_model.pkl.

Key findings so far

Processing history (sintering, grain size, Tc) matters more than composition for d33.
Combining both descriptor families beats either one alone, so they carry complementary information.
Group splits are the only honest evaluation; random splits overstate performance by about 3×.

In progress / next

Pipeline 2-i (composition + dopants × experimental) started on 26 Sep. Before modelling, these need resolving:
The Percentage_of_dopant column mixes units (mole fractions and percentage integers).
4 Ce/Sb rows have an unclear site assignment.
5 Sm rows have no elemental property data.
After that: 2-ii, then 2-iii.
