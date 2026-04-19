#  AI- Powered Skin Facial Condition Diagnosis

This project is a **Deep Learning-based Skin Disease Detection System** that uses a **Vision Transformer (ViT)** model to classify skin diseases from images and provide **causes and precautions**.

It is built using **Flask** for the web interface and **PyTorch + Hugging Face Transformers** for model inference.

---

##  Features

*  Upload skin images for analysis
*  AI-based prediction using Vision Transformer
*  Displays:

  * Predicted disease name
  * Confidence score
  * Causes
  * Precautions
*  Simple and user-friendly web interface

---

##  Project Structure

```
Skin-Disease-Detection/
│
├── app.py
├── vit_model.pth
├── templates/
│   └── index.html
├── static/
│   └── uploads/
├── skin-disease-vit-training.ipynb
├── requirements.txt
└── README.md
```

---

##  Model Details

* **Model**: Vision Transformer (ViT)
* **Pretrained Model**: google/vit-base-patch16-224-in21k
* **Frameworks Used**:

  * PyTorch
  * Hugging Face Transformers

The model is fine-tuned to classify **23 different skin diseases**.

---

##  Supported Disease Categories

* Acne and Rosacea
* Actinic Keratosis
* Atopic Dermatitis
* Bullous Disease
* Cellulitis
* Eczema
* Drug Eruptions
* Hair Loss
* Herpes / HPV
* Pigmentation Disorders
* Lupus
* Melanoma
* Nail Diseases
* Contact Dermatitis
* Psoriasis
* Scabies
* Benign Tumors
* Systemic Diseases
* Fungal Infections
* Urticaria (Hives)
* Vascular Tumors
* Vasculitis
* Viral Infections

---

##  Installation

### 1️ Clone Repository

```
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

---

### 2️ Create Virtual Environment

```
python -m venv venv
```

Activate environment:

**Windows:**

```
venv\Scripts\activate
```

**Linux/Mac:**

```
source venv/bin/activate
```

---

### 3️ Install Dependencies

```
pip install -r requirements.txt
```

If requirements file not available:

```
pip install flask torch torchvision transformers pillow
```

---

##  Run the Application

```
python app.py
```

Open browser and go to:

```
http://127.0.0.1:5000/
```

---

##  How It Works

1. User uploads a skin image
2. Image is resized and normalized
3. Passed into Vision Transformer model
4. Model predicts disease
5. System displays:

   * Disease name
   * Confidence score
   * Cause
   * Precaution

---

##  Example Output

```
Prediction: Eczema  
Confidence: 92.45%  

Cause: Genetics, allergens, and dry skin  
Precaution: Moisturize daily and avoid triggers  
```

---

##  Key Components

* `app.py` → Flask backend
* `vit_model.pth` → Trained model weights
* `index.html` → Frontend UI
* `training.ipynb` → Model training notebook

---

##  Future Enhancements

*  Deploy on cloud (AWS / Azure / GCP)
*  Mobile application integration
*  Real-time detection via camera
*  Improve model accuracy with larger dataset

---

## Disclaimer

This project is for **educational purposes only** and should not be used as a substitute for professional medical advice.

---

##  Author

**G. Nikhil Kumar**

---

##  Links

* GitHub Repository: https://github.com/your-username/your-repo-name
* Demo Video: Add your YouTube link here

---
