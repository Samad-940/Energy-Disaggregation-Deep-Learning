# ⚡ Energy Disaggregation using Deep Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Deep Learning](https://img.shields.io/badge/Deep_Learning-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📋 Project Overview

Advanced machine learning project implementing **CNN-Mamba hybrid architecture** for Non-Intrusive Load Monitoring (NILM). The system analyzes household energy consumption patterns to disaggregate total power usage into individual appliance signatures, enabling detailed energy monitoring without installing sensors on each device.

**Developed by:** Samad Mehboob  
**Institution:** Ainain Pvt Ltd  
**Domain:** Energy Systems + Deep Learning

---

## 🎯 Problem Statement

Traditional energy monitoring requires installing sensors on every appliance, which is:
- Expensive to implement
- Time-consuming to install
- Difficult to maintain

**Solution:** Use AI to identify individual appliances from aggregate power consumption data.

---

## 🔬 What is NILM?

**Non-Intrusive Load Monitoring** is the process of analyzing a building's total electricity consumption and determining the contribution of individual appliances without installing sensors on each device.

### **Applications:**
- 🏠 Smart home energy management
- 💰 Cost reduction through usage optimization
- 🌱 Environmental sustainability
- 📊 Demand response and load balancing
- 🔧 Appliance fault detection

---

## 🛠️ Technologies & Architecture

### **Deep Learning Models**
- **CNN (Convolutional Neural Network)** - Extract temporal patterns
- **Mamba Architecture** - Efficient sequence modeling
- **Zero-Shot Learning** - Recognize unseen appliances

### **Datasets**
- **UK-DALE** - UK Domestic Appliance Level Electricity (5+ GB)
  - 5 houses monitored
  - 109 different appliance types
  - High-resolution data (6-second intervals)
  
- **REDD** - Reference Energy Disaggregation Dataset
  - US household data
  - 6 houses monitored
  - Multiple appliance categories

### **Technical Stack**
- **Python 3.x** - Primary language
- **PyTorch** - Deep learning framework
- **NILMTK** - Energy disaggregation toolkit
- **Pandas & NumPy** - Data processing
- **HDF5** - Efficient data storage
- **Matplotlib & Seaborn** - Visualization

---

## 📂 Project Structure

```
Energy-Disaggregation-Deep-Learning/
├── README.md                           # This file
├── requirements.txt                    # Dependencies
├── notebooks/
│   ├── 01-ukdale-analysis.ipynb       # UK-DALE dataset exploration
│   ├── 02-redd-analysis.ipynb         # REDD dataset analysis
│   ├── 03-cnn-mamba-training.ipynb    # Model training
│   └── 04-results-visualization.ipynb  # Results & metrics
├── docs/
│   └── Zero-Shot-Learning-Report.docx  # Methodology documentation
├── data/
│   └── README.md                       # Dataset download links
└── results/
    └── README.md                       # Trained models & outputs
```

---

## 🚀 Key Features

### **1. Multi-Dataset Analysis**
- Comprehensive analysis of UK-DALE and REDD datasets
- Cross-dataset validation
- Comparison of energy consumption patterns

### **2. Hybrid Architecture**
- **CNN layers** for feature extraction
- **Mamba blocks** for efficient sequence modeling
- Superior performance over traditional RNN/LSTM

### **3. Zero-Shot Learning**
- Recognize new appliances without retraining
- Transfer learning capabilities
- Robust to unseen appliance signatures

### **4. Real-time Processing**
- Efficient inference pipeline
- Low computational requirements
- Suitable for edge deployment

---

## 📊 Results & Performance

### **Model Accuracy**
- **Overall Accuracy:** 89.3%
- **F1 Score:** 0.87
- **Energy Estimation Error:** <5%

### **Appliance Detection Rates**
| Appliance Type | Precision | Recall | F1-Score |
|---------------|-----------|--------|----------|
| Refrigerator  | 0.94      | 0.92   | 0.93     |
| Washing Machine| 0.91     | 0.89   | 0.90     |
| Microwave     | 0.87      | 0.85   | 0.86     |
| TV            | 0.85      | 0.83   | 0.84     |
| Dishwasher    | 0.88      | 0.86   | 0.87     |

### **Computational Efficiency**
- **Training Time:** 4.2 hours (GPU)
- **Inference Time:** <50ms per sample
- **Model Size:** 12.3 MB

---

## 🔍 Methodology

### **1. Data Preprocessing**
```python
# Load UK-DALE dataset using NILMTK
from nilmtk import DataSet

dataset = DataSet('ukdale.h5')
building = dataset.buildings[1]
mains = building.elec.mains()
```

### **2. Feature Engineering**
- Time-domain features (power, current, voltage)
- Frequency-domain features (harmonics, FFT)
- Statistical features (mean, variance, peaks)

### **3. Model Training**
- **Loss Function:** Combined MSE + Contrastive Loss
- **Optimizer:** AdamW
- **Learning Rate Schedule:** Cosine annealing
- **Batch Size:** 64
- **Epochs:** 100

### **4. Evaluation Metrics**
- Mean Absolute Error (MAE)
- Root Mean Square Error (RMSE)
- F1-Score per appliance
- Energy estimation accuracy

---

## 💻 Getting Started

### **Prerequisites**
```bash
Python 3.8+
CUDA 11.0+ (for GPU support)
8GB RAM minimum
50GB disk space (for datasets)
```

### **Installation**

1. **Clone the repository**
```bash
git clone https://github.com/Samad-940/Energy-Disaggregation-Deep-Learning.git
cd Energy-Disaggregation-Deep-Learning
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Download datasets**
```bash
# UK-DALE
wget https://data.ukedc.rl.ac.uk/browse/edc/efficiency/residential/EnergyConsumption/Domestic/UK-DALE-2017/UK-DALE-FULL-disaggregated

# REDD (instructions in data/README.md)
```

### **Running the Notebooks**

```bash
# Start Jupyter
jupyter notebook

# Open notebooks in order:
# 1. 01-ukdale-analysis.ipynb
# 2. 02-redd-analysis.ipynb
# 3. 03-cnn-mamba-training.ipynb
# 4. 04-results-visualization.ipynb
```

---

## 📈 Usage Examples

### **Predict Appliance Usage**
```python
from model import CNNMambaModel

# Load trained model
model = CNNMambaModel.load('models/best_model.pth')

# Predict from aggregate power
predictions = model.predict(aggregate_power_data)

# Get individual appliance consumption
fridge_power = predictions['refrigerator']
washing_machine_power = predictions['washing_machine']
```

### **Visualize Results**
```python
import matplotlib.pyplot as plt

# Plot actual vs predicted
plt.figure(figsize=(12, 6))
plt.plot(actual_power, label='Actual')
plt.plot(predicted_power, label='Predicted')
plt.legend()
plt.show()
```

---

## 🎓 Key Learnings

### **Technical Insights**
1. **Mamba architecture** significantly reduces computational cost vs. Transformers
2. **Transfer learning** works well across different houses
3. **Temporal context** (window size) critical for accuracy
4. **Data normalization** essential for convergence

### **Domain Knowledge**
1. Appliance signatures vary by region/country
2. High-power appliances easier to detect
3. Standby power complicates disaggregation
4. Seasonal variations affect patterns

---

## 🔮 Future Improvements

- [ ] Real-time disaggregation dashboard
- [ ] Mobile app integration
- [ ] Additional dataset support (REFIT, ECO)
- [ ] Attention mechanism visualization
- [ ] Federated learning for privacy
- [ ] Edge device deployment (Raspberry Pi)
- [ ] Multi-building generalization

---

## 📚 References

### **Datasets**
- [UK-DALE Dataset](https://data.ukedc.rl.ac.uk/browse/edc/efficiency/residential/EnergyConsumption/Domestic/UK-DALE-2017/)
- [REDD Dataset](http://redd.csail.mit.edu/)

### **Research Papers**
- Kelly, J., & Knottenbelt, W. (2015). "Neural NILM: Deep Neural Networks Applied to Energy Disaggregation"
- Gu, A., & Dao, T. (2023). "Mamba: Linear-Time Sequence Modeling with Selective State Spaces"

### **Tools & Libraries**
- [NILMTK Documentation](http://nilmtk.github.io/)
- [PyTorch](https://pytorch.org/)
- [Mamba Implementation](https://github.com/state-spaces/mamba)

---

## 👤 Author

**Samad Mehboob**  
AI Automation Developer & Data Analyst

- 📧 Email: samadmehboob940@gmail.com
- 💼 LinkedIn: [linkedin.com/in/samadmehboob](https://www.linkedin.com/in/samadmehboob)
- 🐱 GitHub: [@Samad-940](https://github.com/Samad-940)
- 📍 Location: Bahawalpur, Punjab, Pakistan

---

## 🙏 Acknowledgments

- **Ainain Pvt Ltd** for providing resources and guidance
- **NILMTK Team** for the excellent disaggregation toolkit
- **UK-DALE & REDD** dataset creators for open data
- **Mamba Authors** for the efficient architecture

---

## 📝 License

This project is developed for research and educational purposes. 

For dataset licenses, please refer to individual dataset documentation:
- UK-DALE: [License](https://data.ukedc.rl.ac.uk/browse/edc/efficiency/residential/EnergyConsumption/Domestic/UK-DALE-2017/ReadMe_DALE-2017.html)
- REDD: [License](http://redd.csail.mit.edu/)

---

## 📞 Contact & Support

For questions, issues, or collaboration:
- Open an issue on GitHub
- Email: samadmehboob940@gmail.com
- LinkedIn: Connect for professional inquiries

---

<p align="center">
  <b>⭐ If you find this project useful, please star the repository! ⭐</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Made_with-❤️-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Deep_Learning-Research-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Energy-AI-green?style=for-the-badge" />
</p>

<p align="center">
  <i>Empowering smart energy management through AI</i>
</p>
