# Lab 5: March 2018 Nor'easter, Mesonet vs. WRF

Snow depth and temperature at two NYS Mesonet stations (VOOR and TANN) on March 1–2, 2018, compared with a WRF model run.

![Snow depth and temperature at VOOR and TANN](plot_wrf_VOOR_TANN.png)

![WRF vs. VOOR](WRF_vs_VOOR.png)

## How to run

1. Set up Python (3.11+):

   ```bash
   python3 -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   pip install jupyterlab
   ```

2. Put the WRF file `wrfout_d03_2018-03-02_18_00_00` in this folder. It is about 370 MB, which is too large for GitHub, so it is not in the repo.

3. Open `plots.ipynb` and run all cells:

   ```bash
   jupyter lab plots.ipynb
   ```

   This saves both images: `plot_wrf_VOOR_TANN.png` and `WRF_vs_VOOR.png`.

`preprocess_plt_wrf_VOOR_TANN.ipynb` merges the daily CSV files into `VOOR_merged.csv`. The merged files are already included, so you only need it to rebuild them.
