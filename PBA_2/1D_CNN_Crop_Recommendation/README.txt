# 1D-CNN Crop Recommendation

## Files
- `1D_CNN_Crop_Recommendation.ipynb` — the single notebook implementing only 1D-CNN.
- `Crop_Recommendation.csv` — the supplied dataset.
- `cnn_model_architecture.json` — readable 1D-CNN architecture definition.

## Run
1. Extract the ZIP file.
2. Open the notebook in Jupyter Notebook, JupyterLab, or Google Colab.
3. Ensure `Crop_Recommendation.csv` is in the same folder.
4. Run all cells from top to bottom.

The notebook trains the CNN and saves:
- `cnn_model.keras` — trained model
- `scaler.joblib` — fitted feature scaler
- `label_encoder.joblib` — fitted crop-label encoder
- `feature_columns.joblib` — feature column order

These generated trained files are created after executing the training notebook. The ZIP includes the CNN architecture definition, not pre-trained weights.
