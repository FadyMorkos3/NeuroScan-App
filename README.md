# NeuroScan - Brain Tumor Analysis System

[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)](https://streamlit.io/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

Advanced MRI brain scan analysis system using deep learning for automated tumor detection and classification. Built with TensorFlow and Streamlit for clinical assessment and diagnosis support.

## 🔬 Features

- **AI-Powered Analysis**: Deep learning model trained on brain MRI scans
- **4-Class Classification**: Glioma, Meningioma, Pituitary tumors, and No Tumor detection
- **Clinical Workflow**: Patient intake forms, symptom assessment, and risk calculation
- **Interactive Reports**: Generate, edit, and download detailed medical reports
- **Professional UI**: Clean, medical-grade interface with data visualization
- **Real-time Processing**: Instant MRI scan analysis with confidence scores

## 🧠 Tumor Types Detected

| Tumor Type | Description |
|------------|-------------|
| **Glioma** | Tumors originating from glial cells, ranging from low to high-grade |
| **Meningioma** | Benign tumors arising from meningothelial cells in the dura |
| **Pituitary** | Adenomas affecting endocrine function and vision |
| **No Tumor** | Normal findings or non-neoplastic disease |

## 🚀 Live App

Visit the deployed application: [NeuroScan on Streamlit Cloud](https://neuroscan-app-lzbsggtrdfpu3dveh4mkkm.streamlit.app/)

## 📋 Requirements

- Python 3.11+
- TensorFlow 2.15+
- Streamlit 1.28+
- NumPy 1.24+ (2.x for Python 3.13)
- Git LFS (for model files)

## 🛠️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/FadyMorkos3/Neuroscan.git
cd Neuroscan
```

### 2. Install Git LFS

The trained model files are tracked using Git LFS. Install and initialize:

```bash
# Install Git LFS (if not already installed)
git lfs install

# Pull LFS objects
git lfs pull
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## 📦 Model Files

The repository includes pre-trained models stored via Git LFS:

- `Final_Model_SavedModel/` - TensorFlow SavedModel format (340MB)
- `Final_Model.keras` - Keras format backup (240MB)
- `Final_Model_SavedModel.zip` - Compressed archive

**Total LFS Objects**: 6 files (~581MB)

### Model Architecture

- **Base Model**: Xception (transfer learning)
- **Input Size**: 299×299×3 RGB images
- **Output Classes**: 4 (Glioma, Meningioma, No Tumor, Pituitary)
- **Training Dataset**: Optimized MRI brain tumor dataset

## 🖥️ Usage

### Local Deployment

```bash
streamlit run FINALAPP.py
```

The app will open in your default browser at `http://localhost:8501`

### Cloud Deployment (Streamlit Cloud)

1. Fork this repository
2. Go to [Streamlit Cloud](https://streamlit.io/cloud)
3. Create new app pointing to your fork
4. Deploy automatically with Git LFS support

## 📊 Application Workflow

1. **Patient Information**: Enter patient demographics and medical history
2. **Clinical Assessment**: Record symptoms and clinical findings
3. **MRI Upload**: Upload brain MRI scan (JPG/PNG format)
4. **AI Analysis**: Automatic tumor detection and classification
5. **Results Review**: View predictions with confidence scores and visualizations
6. **Report Generation**: Create, edit, and download medical reports

## 🔐 Configuration

### Environment Variables (Optional)

- `MODEL_DOWNLOAD_URL`: Remote URL for model download if not using LFS
- `NEUROSCAN_REPORTS_DIR`: Custom directory for saving reports (default: `./reports`)

### Streamlit Secrets (Optional)

Create `.streamlit/secrets.toml`:

```toml
MODEL_DOWNLOAD_URL = "https://your-model-storage-url.com/model.zip"
```

## 📁 Project Structure

```
Neuroscan/
├── FINALAPP.py                 # Main Streamlit application
├── requirements.txt            # Python dependencies
├── .gitattributes              # Git LFS tracking configuration
├── .gitignore                  # Git ignore patterns
├── .python-version             # Python version specification
├── Final_Model_SavedModel/     # TensorFlow SavedModel (LFS)
├── Final_Model.keras           # Keras model backup (LFS)
├── Final_Model_SavedModel.zip  # Model archive (LFS)
├── .streamlit/
│   ├── config.toml             # Streamlit configuration
│   └── secrets.toml.example    # Secrets template
└── reports/                    # Generated medical reports
    ├── Glioma/
    ├── Meningioma/
    ├── Pituitary/
    └── No_Tumor/
```

## 🎨 Features in Detail

### Patient Management
- Comprehensive intake forms
- Medical history tracking
- Referring physician information
- Family history assessment

### Clinical Assessment
- Symptom tracking (headaches, seizures, visual disturbances, motor weakness, cognitive changes)
- Clinical risk calculation
- Automated risk stratification (Low/Moderate/High)

### AI Analysis
- TensorFlow-based deep learning inference
- Confidence score visualization
- Probability distribution charts (Plotly/Matplotlib)
- Real-time processing

### Report System
- Automated report generation
- Editable text reports
- Classification by tumor type
- Download functionality (TXT format)
- Report history and search

## 🔧 Troubleshooting

### Git LFS Issues

If model files aren't downloading:

```bash
git lfs install
git lfs pull
```

### Model Loading Errors

If the model fails to load, use the "Model Controls" in the sidebar to manually initialize.

### Dependency Conflicts

For Python 3.13, ensure NumPy 2.x is installed:

```bash
pip install "numpy>=2.1.0"
```

## 👨‍💻 Author

**Fady Morkos**
- GitHub: [@fadymorkos3](https://github.com/fadymorkos3)

## 📄 License

This project is developed for educational and research purposes. Please ensure compliance with medical software regulations before clinical use.

## ⚠️ Medical Disclaimer

This software is intended for research and educational purposes only. It is NOT approved for clinical diagnostic use. Always consult qualified medical professionals for medical diagnosis and treatment decisions.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## 📝 Citation

If you use this project in your research, please cite:

```bibtex
@software{neuroscan2025,
  author = {Morkos, Fady},
  title = {NeuroScan: Brain Tumor Analysis System},
  year = {2025},
  url = {https://github.com/FadyMorkos3/Neuroscan}
}
```

## 🙏 Acknowledgments

- Transfer learning based on Xception architecture
- Streamlit framework for rapid deployment
- TensorFlow for deep learning inference
- Medical imaging community for dataset contributions

---

**Made with ❤️ for advancing medical AI diagnostics**
