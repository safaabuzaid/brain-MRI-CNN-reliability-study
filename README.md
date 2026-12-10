# Evaluating the Clinical Reliability of Deep Learning Models for Brain Tumor Classification Using MRI

This repository explores **whether deep learning models that achieve high accuracy on brain tumor MRI classification actually make clinically meaningful decisions.**
The project combines CNN models with **explainable AI technique** to understand *where the model looks and whether that focus aligns with real medical features.*

<img width="1020" height="249" alt="Image" src="https://github.com/user-attachments/assets/1e3ba5e9-e9e1-4037-a6f6-d52a44cc080c" />

---

## Introduction

Deep learning models achieve impressive accuracy in medical imaging tasks, but most still operate as “black boxes,” making clinicians hesitant to trust them. In domains like brain MRI diagnosis—where decisions must be transparent—explainability is essential.

This project explores how reliably a CNN model classifies brain tumors by combining performance evaluation with interpretability tools such as Grad-CAM. The goal is simple:

to check whether the model is truly learning tumor-related features or relying on irrelevant patterns.

By visualizing the regions that influence the model’s predictions, the project compares:

- What the model focuses on, vs.
- What actually matters clinically.
  
This helps reveal whether high accuracy reflects real understanding or just statistical shortcuts.

### Research Question

**Does high classification accuracy in CNN models for brain tumor MRI represent real clinical understanding, or does the model depend on non-diagnostic image regions?**

---

## Goals of the Project

1. Build a baseline **CNN model** (ResNet18 + EfficientNet) for multi-class brain tumor MRI classification.
2. Improve performance and robustness through preprocessing, handling class imbalance, and model architecture improvements.
3. Use **Grad-CAM** to visualize the model’s attention during predictions.
4. Compare correct vs. incorrect predictions to understand model failure modes.
5. Look at where the model's attention actually lands, and note the cases where it drifts to the skull edge or the background.
6. Show why accuracy on its own is not enough to judge a model in medical imaging.

---

## Methodology

<img width="1345" height="417" alt="Image" src="https://github.com/user-attachments/assets/057383e1-9c3d-4377-94a7-1c7ad2e2bcd9" />

1. **Data Exploration**
    - Inspect dataset structure, class balance, MRI quality, and artifacts.
2. **Preprocessing**
    - Normalization, resizing, augmentation, class balancing strategies.
3. **Model Training**
    - Baseline model: ResNet-18
    - Modified model: EfficientNet
    - Compare accuracy and general performance.
4. **Explainability Analysis**
    - Apply Grad-CAM on test images.
    - Inspect model attention and save annotated heatmaps.
5. **Error Analysis**
    - Create a CSV (gradcam_analysis.csv) summarizing predictions, errors, focus regions, and clinical insights.
    - Manual review to understand whether the model looked at tumor regions or misleading areas.
6. **Interpretation & Insights**
    - Analyze cases where the model performs well but for the wrong reasons.
    - Highlight why such models are unreliable for clinical deployment.

---

## Results so far

EfficientNet-B0 reaches **96.80%** test accuracy on the held-out Kaggle split (1,311 images), with per-class F1 of 0.950 for glioma, 0.935 for meningioma, 0.999 for no tumor and 0.977 for pituitary.

The Grad-CAM review covers 20 test images, five from each class. Attention settled on the lesion in most glioma and meningioma cases. The no-tumor images spread across brain tissue with no focal point, which is what you would expect when there is no lesion, and the pituitary class showed the weakest localisation, drifting into the skull base and the neck in three of five cases.

---

## Repository Structure

```markdown             
├── README.md
├── gradcam_analysis.csv             # Grad-CAM review table, 20 images
│
├── Notebooks/
│   ├── 01_DataExploration.ipynb
│   ├── 02_DataPreprocessing.ipynb
│   ├── 03_Augmentation_CNN_model.ipynb
│   ├── 04_Model_Improvement.ipynb
│   └── 05_ExplainableAI.ipynb
│
├── Models/
│   ├── brain_tumor_resnet18.pth
│   └── efficient_full_model.pth
│
└── Gradcam_results/
    ├── glioma/  meningioma/  notumor/  pituitary/
    └── examples/                    # the three images shown below
```

---

## Example Output

**Example explanation of model prediction using Grad-CAM:**

<img width="500" height="300" alt="4_20261210_153642_0000" src="https://github.com/user-attachments/assets/236ff13d-7db6-4400-a0a9-c6a23ef96ee6" />

- Model correctly detected **Glioma**; the heat covers most of the left hemisphere, **including** the lesion, and also traces a band along the top of the skull.
  

<img width="500" height="300" alt="5_20261210_153643_0001" src="https://github.com/user-attachments/assets/d48fca52-96fe-457f-b179-b44a1b5b4312" />

- Model correctly detected **Pituitary**; the heat sits along the **skull base** and down **the neck** rather than on the pituitary region.
  

<img width="500" height="300" alt="6_20261210_153643_0002" src="https://github.com/user-attachments/assets/6506229a-2c33-47af-b954-03c29f894b3b" />

- Model correctly detected **Glioma**; the heat spreads across **the centre of the brain**, with the lesion at its edge rather than at its centre.

---

## Future Work

- Test additional explainability tools (Integrated Gradients, SHAP).
- Investigate training changes (segmentation-guided models, tumor masks).
- Explore clinically grounded evaluation metrics.

---

## Author

**Safaa Osman**  
MSc in Biomedical Engineering— Medical Image Processing  
Interested in AI for medical imaging and interpretable deep learning.

---

## License

You are welcome to use and adapt the code with proper attribution.
