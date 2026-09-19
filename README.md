# Lung Disease Image Classification with ViT

Inference-only project for classifying lung images with a saved Vision Transformer (ViT) model.

The notebook does **not** train or fine-tune the model. It loads an existing checkpoint from Google Drive, predicts the top classes for an uploaded image, optionally evaluates an existing test folder, and provides a Gradio interface for Google Colab.

## Notebook

Open `lung_disease_inference.ipynb` in Google Colab and run the cells in order.

## Requirements

- Google Colab or a Python environment with a working PyTorch installation
- Access to the saved Hugging Face ViT model folder
- The model folder must contain `config.json`, model weights, and the processor configuration

The notebook installs the remaining Python dependencies in its first cell.

## Saved model setup

By default, the notebook expects the model at:

```text
/content/drive/MyDrive/mon_modele_vit_lung
```

Change `MODEL_PATH` in the configuration cell if your saved model is stored elsewhere. Model weights are intentionally not included in this repository because they are large and may contain project-specific artifacts.

## Optional evaluation

To evaluate the saved model without retraining, set `TEST_DIR` to a folder with one subfolder per class:

```text
test/
  Bacterial Pneumonia/
  Corona Virus Disease/
  Normal/
  Tuberculosis/
  Viral Pneumonia/
```

The notebook reports accuracy, precision, recall, F1-score, and a confusion matrix.

## Medical disclaimer

This is an educational research prototype. Predictions are model outputs, not medical diagnoses, and must not replace assessment by a qualified healthcare professional.
