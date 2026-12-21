# 🖼️ SnapCaption: AI-Powered Image Captioning System

## 🌐 Live Demo
Try the live demo on Hugging Face Spaces:
👉 [SnapCaption Live Demo](https://huggingface.co/spaces/anuraggupta9/SnapCaption)

---

## 📌 Overview
SnapCaption is a deep learning-based image captioning system that automatically generates meaningful natural language descriptions for images. The project combines a pretrained CNN model (VGG16) for visual feature extraction with an LSTM-based decoder for sequence generation.
The model is trained on the Flickr8k dataset and learns to generate captions that describe the content of unseen images.

---

## 🚀 Features
- Automatic image caption generation
- Transfer Learning using pretrained VGG16
- LSTM-based sequence decoder
- Text preprocessing and tokenization
- BLEU score evaluation
- End-to-end image-to-text pipeline

---

## 🏗️ Model Architecture

### Encoder (CNN)
- Pretrained VGG16 network
- Final classification layer removed
- Extracts high-level visual features
- Generates a **4096-dimensional feature vector**

### Decoder (LSTM)
- Embedding Layer
- LSTM Layer
- Dense Output Layer with Softmax activation
- Predicts one word at a time until the caption is completed

### Architecture Flow
```text
Input Image
      │
      ▼
   VGG16
      │
      ▼
Image Features
      │
      ▼
 Embedding + LSTM
      │
      ▼
Generated Caption
```

---

## 📂 Dataset

### Flickr8k Dataset
- 8,000 Images
- 5 Captions per Image
- Total ≈ 40,000 Captions

Dataset contains real-world images with human-written descriptions.

---

## 🛠️ Tech Stack
| Technology | Purpose |
|------------|----------|
| Python | Programming Language |
| TensorFlow/Keras | Deep Learning Framework |
| NumPy | Numerical Computation |
| Pandas | Data Processing |
| NLTK | Text Processing |
| Matplotlib | Visualization |
| Kaggle P100 GPU | Model Training |

---

## 📊 Results
| Metric | Score |
|---------|---------|
| BLEU-1 | 0.4318 |
| BLEU-2 | 0.2477 |

### Evaluation Summary
The model achieved a BLEU-1 score of **43.18%** and a BLEU-2 score of **24.77%** on the test dataset, demonstrating its ability to generate meaningful and contextually relevant image captions. The results indicate that the model effectively learns visual-semantic relationships using the CNN-LSTM architecture.

### Sample Output
```text
Input:  [Image of a dog running in grass]
Output: a dog is running through the grass
```

---

## 📁 Project Structure
```text
SnapCaption/
│
├── Image_Caption_Generator.ipynb
├── README.md
├── tokenizer.pkl
├── best_model.keras
├── features.pkl
└── sample_outputs/
```

---

## ⚙️ Installation
Clone the repository:
```bash
git clone https://github.com/anuraggupta9/SnapCaption.git
cd SnapCaption
```

Install dependencies:
```bash
pip install tensorflow numpy pandas nltk matplotlib tqdm
```

---

## ▶️ How to Run
1. Open the notebook in Kaggle or Jupyter Notebook.
2. Add the Flickr8k dataset.
3. Run all preprocessing cells.
4. Extract image features using VGG16.
5. Train the LSTM caption generator.
6. Evaluate the model using BLEU scores.
7. Generate captions for custom images.

Example:
```python
generate_caption("sample.jpg")
```

Output:
```text
a dog is running through the grass
```

---

## 📈 Future Improvements
- Attention Mechanism
- Transformer-based Decoder
- Vision Transformer (ViT)
- Larger datasets (MS COCO, Flickr30k)
- Streamlit Web Application
- REST API Deployment

---

## 👨‍💻 Author
**Anurag Kumar**
Integrated Mtech(Btech+Mtech) in Mathematics and Computing
Indian Institute of Technology (ISM) Dhanbad

---

## ⭐ Acknowledgements
- Flickr8k Dataset
- TensorFlow/Keras
- Kaggle GPU Resources
- VGG16 Pretrained Model
