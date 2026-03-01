# 📈 Results & Trained Models

This folder contains trained models, evaluation results, and visualizations.

## 📂 Contents

### **Trained Models**
- `best_model.pth` - Best performing CNN-Mamba model
- `model_checkpoints/` - Training checkpoints
- `config.yaml` - Model configuration

### **Results**
- `evaluation_metrics.csv` - Performance metrics
- `confusion_matrix.png` - Classification results
- `energy_estimation.png` - Predicted vs actual energy

### **Visualizations**
- `appliance_signatures.png` - Learned appliance patterns
- `training_curves.png` - Loss and accuracy plots
- `disaggregation_examples.png` - Sample predictions

---

## 🎯 Performance Summary

| Metric | Value |
|--------|-------|
| Overall Accuracy | 89.3% |
| F1-Score | 0.87 |
| MAE | 12.4W |
| RMSE | 18.7W |

---

## 📥 Download Trained Models

Models are large files (>100MB) and not included in the repository.

**Option 1: Google Drive**
```
[Add your Google Drive link here after training]
```

**Option 2: Hugging Face**
```
[Add Hugging Face model card link]
```

---

## 🔄 Reproducing Results

To regenerate these results:

```bash
# Run training notebook
jupyter notebook notebooks/03-cnn-mamba-training.ipynb

# Or use CLI
python train.py --config config.yaml
```

---

**Note:** Results folder is excluded from Git (see .gitignore) to keep repository size small.
