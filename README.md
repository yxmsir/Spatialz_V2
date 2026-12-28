# SpatialZ

**[Open the SpatialZ tutorial](https://spatialz-v2.readthedocs.io/en/latest/)**

SpatialZ fills gaps between aligned spatial transcriptomics sections by predicting cell positions, cell types, and gene expression in virtual sections.

This repository includes a revised implementation of [SpatialZ](https://github.com/senlin-lin/SpatialZ) and two mouse brain examples.

**View the results offline** — Download [Tutorial.html](Tutorial.html) and open it in a browser. All figures are embedded, so you can explore both examples without installing Python.

## Examples

### [STARmap · Reconstruct held-out sections](Evaluation%20on%20a%20real%203D%20spatial%20transcriptomics%20data.ipynb)

The notebook uses sections 1, 3, 5, and 7 of the mouse visual cortex to reconstruct sections 2, 4, and 6. It estimates cell counts from the neighboring sections and compares the reconstructions with the held-out measurements.

- **Input** — `data/STARmap.h5ad`
- **Output** — `output/star2_type.h5ad`, `output/star4_type.h5ad`, and `output/star6_type.h5ad`

### [MERFISH · Build a 17-section atlas](Spatial%20dense%20data%20construction%20with%20SpatialZ.ipynb)

The notebook starts with five measured sections of the mouse hypothalamic preoptic region. It generates 12 virtual sections by inserting three into each gap.

- **Input** — Five H5AD files in [`data/merfish/`](data/merfish/)
- **Output** — `dense_data/merfish_interp3.h5ad` and individual sections in `output/`

In the combined atlas, `obs["data_type"]` distinguishes measured cells (`real`) from predicted cells (`synthetic`).

## Run the notebooks

Both datasets are included. Open a terminal in the directory containing `SpatialZ.py`, `requirements.txt`, and `data/`.

```bash
conda create -n spatialz python=3.9.19 -y
conda activate spatialz
```

For the CUDA 11.7 setup used in the tutorial, install PyTorch first. Skip this step for CPU use.

```bash
python -m pip install torch==1.13.0+cu117 -f https://download.pytorch.org/whl/cu117/torch_stable.html
```

Install the dependencies and start Jupyter Notebook.

```bash
python -m pip install -r requirements.txt "notebook<7"
python -m ipykernel install --user --name spatialz --display-name spatialz
jupyter notebook
```

Open either notebook, select the `spatialz` kernel, and run the cells in order. SpatialZ optimizes cell coordinates on a CUDA GPU when available and uses the CPU otherwise.

## Citation

Lin, S. et al. [Bridging the dimensional gap from planar spatial transcriptomics to 3D cell atlases](https://doi.org/10.1038/s41592-025-02969-9). *Nature Methods* **23**, 360–372 (2026).

Original datasets · [STARmap on Figshare](https://doi.org/10.6084/m9.figshare.30418285) · [MERFISH on Dryad](https://doi.org/10.5061/dryad.8t8s248)

## License

The code is released under the [MIT License](LICENSE).
