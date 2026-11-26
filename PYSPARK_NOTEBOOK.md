# PySpark notebook (Google Colab)

Live notebook: https://colab.research.google.com/drive/1p7yJVvPeWOc232v0hTRr63-49ZBevePl?usp=sharing

What it does: loads the largest table (Silk Board 15-minute readings), cleans it,
resamples to hourly, groups by hour and weekday, and joins with Open-Meteo weather.

How to run: open the link, choose File > Save a copy in Drive (or Download .ipynb),
then Runtime > Run all. Upload the raw files listed in the main README first.

TODO before submitting: File > Download > .ipynb and save it in this folder as
pyspark_pipeline.ipynb so the code is inside the zip even if the link breaks.
