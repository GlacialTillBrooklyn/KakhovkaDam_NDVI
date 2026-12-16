# GEOGM0081 COURSE SUMMATIVE ASSESSMENT
# Effect of Kakhovka Dam destruction on agricultural fields in Kherson and Mykolaiv.

Code supporting my GEOGM0081 project report, which uses Sentinel-2 imagery 
to measure changes in NDVI in the Ukrainian Oblasts of Kherson and Mykolaiv.

## Repository structure

 - `data/` – where data will be downloaded and cached (see `data/README.md` for download instructions for larger files).
 - `notebooks/` – project Jupyter notebook.
 - `figures/` – figures produced by the notebooks.

## Setup

Create and activate the conda environment, which will be called `kakhovka`:

```
conda env create -f environment.yml
conda activate kakhovka
```

## Usage

Run the notebook in `notebooks/`. Data will be saved to `data/`. Figures will be saved to `figures/`.

## License

Code is released under the MIT License (see `LICENSE`).

# README Version 1.0