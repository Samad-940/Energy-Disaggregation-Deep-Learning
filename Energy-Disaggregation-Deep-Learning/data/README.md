# 📊 Datasets

This folder contains links and instructions for downloading the energy datasets used in this project.

## 📥 Download Instructions

### **UK-DALE Dataset**

**Size:** ~5GB  
**Houses:** 5  
**Appliances:** 109 types

**Download:**
```bash
# Option 1: Direct download
wget https://data.ukedc.rl.ac.uk/browse/edc/efficiency/residential/EnergyConsumption/Domestic/UK-DALE-2017/UK-DALE-FULL-disaggregated/ukdale.zip

# Option 2: Manual download
# Visit: https://data.ukedc.rl.ac.uk/browse/edc/efficiency/residential/EnergyConsumption/Domestic/UK-DALE-2017/
```

**After Download:**
```bash
# Extract here
unzip ukdale.zip
mv ukdale.h5 ./data/
```

---

### **REDD Dataset**

**Size:** ~2GB  
**Houses:** 6  
**Format:** HDF5

**Download:**
```bash
# Visit: http://redd.csail.mit.edu/
# Or use NILMTK converter
```

**Convert to NILMTK format:**
```python
from nilmtk.dataset_converters import convert_redd

convert_redd(
    redd_path='/path/to/redd/low_freq',
    output_filename='redd.h5'
)
```

---

## 📁 Expected Folder Structure

After downloading, your data folder should look like:

```
data/
├── README.md (this file)
├── ukdale.h5
├── redd.h5
├── processed/  (created during preprocessing)
└── samples/    (small test samples)
```

---

## ⚠️ Important Notes

1. **Large Files:** Datasets are NOT included in Git repository (see .gitignore)
2. **Storage:** Ensure you have at least 10GB free space
3. **License:** Check individual dataset licenses before use
4. **Format:** All datasets are in HDF5 format for efficient storage

---

## 🔗 Dataset References

- **UK-DALE:** [Official Page](https://data.ukedc.rl.ac.uk/browse/edc/efficiency/residential/EnergyConsumption/Domestic/UK-DALE-2017/)
- **REDD:** [MIT Page](http://redd.csail.mit.edu/)
- **NILMTK Docs:** [Dataset Converters](http://nilmtk.github.io/nilmtk/master/index.html)
