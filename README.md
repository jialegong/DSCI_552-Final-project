# DSCI 552 Final Project

Main notebook: [Jiale Gong final project.ipynb](Jiale%20Gong%20final%20project.ipynb).

## Running the notebook

Install the dependencies with `pip install -r requirements.txt`, open the notebook in Jupyter, and use the project folder as the working directory. The local training environment used Python 3.12, TensorFlow 2.19.1, Keras 3.15.1, and NumPy 1.26.4.

Set `DATA_DIR` in the first code cell to the folder containing `seg_train` and `seg_test`. Keep the original class folders and image filenames. No dataset upload is required for grading. If data is missing, the notebook can download the original-image archive from this [Google Drive link](https://drive.google.com/file/d/1KdbUDjei_XBPk2ZMFAVbHFJseeWk2_3k/view).

```text
data/
  seg_train/
    buildings/ desert/ forest/ glacier/ mountain/ sea/ street/
  seg_test/
    buildings/ desert/ forest/ glacier/ mountain/ sea/ street/
```

The original training data contains 16,034 images; per-class validation sampling with seed 42 produces 12,828 training and 3,206 validation images. The provided test set contains 3,400 images. Resized copies are generated in `data_resized`; original files are retained.

## Current results

All four models (ResNet50, ResNet101, EfficientNetB0, and VGG16) completed 20 epochs each, with batch size 5. Best checkpoints are selected using minimum validation loss. The notebook retains executed training outputs and all four training curves. Training histories and curve images are also included under `results/`.

Part (c)(v) evaluation is complete. The notebook includes all 12 result rows: four models evaluated on training, validation, and test sets. Each row reports macro Precision, Recall, F1, and macro one-vs-rest AUC. The combined table is available in [results/all_model_metrics.csv](results/all_model_metrics.csv); each model run also includes its own `metrics.csv`.

Saved model checkpoints, datasets, and local caches are excluded. Running the training cells again creates new checkpoints locally; part (c)(v) reads the saved `metrics.csv` files when available. Recomputing predictions requires the corresponding local `best.keras` files. These large checkpoints are not included in this repository.
