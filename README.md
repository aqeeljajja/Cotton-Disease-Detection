Cotton Disease Detection using Deep Learning

A deep learning pipeline for cotton crop disease classification trained 
simultaneously on two datasets from Pakistan and Turkey using EfficientNet-B0.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_GITHUB_USERNAME/cotton-disease-detection/blob/main/Cotton_Combined_Training.ipynb)

1. Overview

- combines two datasets from different countries into one unified pipeline
  7 disease classes detected across Pakistani and Turkish cotton crops
- Handles class imbalance automatically using weighted sampling
- Trained on Google Colab with T4 GPU
- Saves best model automatically to Google Drive


2. Datasets


 Class Labels
 ID     Class                                                Dataset 

 0 \ Diseased Cotton Leaf                                   Pakistani 
 1  Diseased Cotton Plant                                   Pakistani 
 2  Fresh Cotton Leaf                                       Pakistani 
 3  Fresh Cotton Plant                                      Pakistani 
 4 Kus Gozu Mantari (Bird's Eye Fungus)                     Turkish 
 5  Pas Akari (Rust Mite)                                   Turkish 
 6  Saglikli (Healthy)                                      Turkish 


Model Architecture

Base Model: EfficientNet-B0 (pretrained on ImageNet)
Parameters: 5.3 million
Input Size: 224 × 224
Loss Function: CrossEntropyLoss with Label Smoothing (0.1)
Optimizer: Adam (lr=1e-4, weight_decay=1e-4)
Scheduler: Cosine Annealing LR

 Results
![Training Curves](outputs/training_curves.png)
![Per Class Accuracy](outputs/per_class_accuracy.png)


How to Run

On Google Colab (Recommended)
1. Click the **Open in Colab** badge above
2. Go to **Runtime → Change runtime type → T4 GPU**
3. Run **Step 1** to mount your Google Drive
4. Update the folder paths in **Step 3**
5. Click **Runtime → Run all**

Requirements
```bash
pip install torch torchvision torchinfo matplotlib
```

---


## 📄 Related Publication

This project is based on and extends the following published work:

> Jajja, A.I., Abbas, A., Khattak, H.A., Niedbała, G., Khalid, A., Rauf, H.T., 
> & Kujawa, S. (2022). **Compact Convolutional Transformer (CCT)-Based Approach 
> for Whitefly Attack Detection in Cotton Crops.**
> *Agriculture (MDPI)*, 12(10), 1529.
> DOI: [10.3390/agriculture12101529](https://doi.org/10.3390/agriculture12101529)

---

 Dataset

The AgriPK dataset used in the related publication is publicly available:



## 👤 Author

**Aqeel Iftikhar Jajja**  
Johannes Kepler University linz, Austria  
aqeeljajjaemail@gmail.com  
 
[Google Scholar]https://scholar.google.com/citations?hl=en&user=Sh_34mkAAAAJ



## 📜 License

This project is licensed under the MIT License.
