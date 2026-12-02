# 🌿 AgriVision : Transformer-Based Crop Disease Classification & Pest Detection

> Spot crop problems early. Act in time.

![PyTorch](https://img.shields.io/badge/PYTORCH-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/HUGGING%20FACE-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Ultralytics](https://img.shields.io/badge/RT--DETR-111F68?style=for-the-badge&logo=ultralytics&logoColor=white)
![Streamlit](https://img.shields.io/badge/STREAMLIT-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Colab](https://img.shields.io/badge/COLAB-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

---

## 🌍 What is AgriVision?

AgriVision is an **AI-powered crop health web app** for grape and corn farmers. Upload one photo and it checks the image quality, **classifies the leaf disease** with a Vision Transformer, **detects and counts pests** with a detection transformer, and shows a **suggested action** — all in one simple result.

Built for **UN SDG 2: Zero Hunger** — early detection reduces crop loss.

---

## ✨ Features

- 🔍 **Image Quality Check** — rejects blurry or non-crop photos before they reach the models
- 🍇 **Disease Classification** — DINOv2 + LoRA classifies 5 grape and corn leaf classes
- 🐛 **Pest Detection & Counting** — RT-DETR finds each pest, draws a box and counts them
- 🏷️ **Auto-Labelled Pest Data** — Grounding DINO generates boxes for images that had none
- 💡 **Suggested Action** — treatment guidance based on the disease and pests found
- 🌐 **Simple Web App** — upload a photo, read the result
- 🧪 **Field-Ready Evaluation** — deduplicated data, group-based splits and a separate field test set

---

## 🔗 Quick Links

| | Link |
|---|---|
| 🎬 Prototype demo video (Google Drive) | [Watch the demo](ADD_LINK_HERE) |
| 📁 Prototype files: app + trained weights (Google Drive) | [Open the folder](ADD_LINK_HERE) |
| 📓 Notebook 1 — Data preparation & split | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](ADD_LINK_HERE) |
| 📓 Notebook 2 — Disease classifier (DINOv2 + LoRA) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](ADD_LINK_HERE) |
| 📓 Notebook 3 — Pest auto-labelling (Grounding DINO) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](ADD_LINK_HERE) |
| 📓 Notebook 4 — Pest detector (RT-DETR) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](ADD_LINK_HERE) |
| 📓 Notebook 5 — Evaluation & error analysis | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](ADD_LINK_HERE) |

---

## 🏗️ Architecture

![High-level design](
https://github.com/kmammu-stack/AgriVision/blob/main/AgriVision_HLD_v2.png)

| Disease classification | Pest detection |
|:---:|:---:|
| ![Disease LLD](https://github.com/kmammu-stack/AgriVision/blob/main/AgriVision_Disease_LLD_simple.png) | ![Pest LLD](https://github.com/kmammu-stack/AgriVision/blob/main/AgriVision_Pest_LLD_simple.png) |

---

## 🤖 Models

| Component | Model | Why |
|---|---|---|
| Disease classifier | **DINOv2 + LoRA** | Strong pretrained features; LoRA trains only about 1% of the weights |
| Pest detector | **RT-DETR** | Real-time detection transformer, no NMS step |
| Pest labelling (training only) | **Grounding DINO** | Text-prompted boxes for unannotated images |
| Quality gate | Blur + feature-distance check | Filters unusable or out-of-scope images |

**Disease classes:** Grape — Healthy, Black Rot · Corn — Grey Leaf Spot, Leaf Blight, Rust

---

## 📚 Datasets

| Branch | Datasets |
|---|---|
| 🍃 Disease | PlantVillage, PlantDoc, Maize disease field image dataset |
| 🐛 Pest | IP102, Roboflow maize pest, ICAR Maize, LeAF Pest Detection |
| 📸 Field test | Our own phone photos |

Datasets are not redistributed here. Check each source's licence before reuse.

---

## 📊 Results

> Results will be added after training and evaluation.

| Model | Test set | Metric | Result |
|---|---|---|---|
| DINOv2 + LoRA | In-domain | Macro-F1 | TBD |
| DINOv2 + LoRA | Field test | Macro-F1 | TBD |
| RT-DETR (real boxes only) | Hand-verified boxes | mAP@0.5 | TBD |
| RT-DETR (real + Grounding DINO boxes) | Hand-verified boxes | mAP@0.5 | TBD |

---

## 🛠️ Tech Stack

`Python` `PyTorch` `Hugging Face Transformers` `PEFT` `Ultralytics` `Grounding DINO` `scikit-learn` `OpenCV` `Albumentations` `Streamlit` `Google Colab / Kaggle`

---

## 🚀 Getting Started

```bash
git clone ADD_LINK_HERE
cd AgriVision
pip install -r requirements.txt

# download the trained weights from the Google Drive folder into ./weights
streamlit run app/app.py
```

To retrain, run the notebooks in order (1 to 5) on a Colab or Kaggle GPU.

---

## ⚠️ Limitations

- Some pest boxes come from Grounding DINO and may contain errors; evaluation uses hand-verified boxes only.
- Tiny or hidden pests are hard to detect.
- Covers grape and corn and the listed classes only.
- Suggested actions are guidance, not a replacement for a local agriculture officer.

---

## 👩‍💻 Team

**Team 13** — B.M.S. College of Engineering, Dept. of Machine Learning (A.Y. 2026-27)

| Name | Links |
|---|---|
| Padmavathi K M | [GitHub]([ADD_LINK_HERE](https://github.com/kmammu-stack)) · [LinkedIn](www.linkedin.com/in/padmavathi-k-m) |
| Poorvika H | [GitHub](ADD_LINK_HERE) · [LinkedIn](ADD_LINK_HERE) |
| Nameeta M | [GitHub](ADD_LINK_HERE) · [LinkedIn](ADD_LINK_HERE) |

**Faculty in-charge:** Dr. Sanket S. Kulkarni

---

## 📖 References

DINOv2 (Oquab et al., 2023) · LoRA (Hu et al., 2021) · RT-DETR (Zhao et al., 2023) · Grounding DINO (Liu et al., 2023) · PlantDoc (Singh et al., 2020) · IP102 (Wu et al., 2019) · PlantVillage (Hughes & Salathé, 2015)

---

## 📄 License

Add a `LICENSE` file for the code. Datasets and pretrained models keep their own licences.
