LDD-Guided Transfer Learning for Fault Diagnosis

This repository contains a PyTorch implementation of Layer-wise Domain Discrepancy (LDD) Guided Transfer Learning using the ScaloNet architecture for fault diagnosis in rotating machinery. The method selectively fine-tunes only the layers with large domain mismatch, enabling strong generalization across unseen RPM conditions.

🔍 Highlights

Lightweight CNN architecture (ScaloNet)

Layer-wise Domain Discrepancy calculation

Selective fine-tuning based on domain alignment

Faster transfer learning

High accuracy at unseen RPM speeds

Includes scalogram preprocessing and comparison experiments

⚙️ Project Structure
Python Code/
│
├── Models/
├── Python Code/
│   ├── Comparison/
│   ├── ScaloNet/
│   ├── Examples/
│   ├── Results/
│   ├── Scalogram/
│   └── *.ipynb

🧠 How It Works

Convert vibration signals → scalogram images

Extract features using ScaloNet

Compute Layer-wise Domain Discrepancy

Fine-tune only the layers needing adaptation

Perform classification across machine fault types

⚙ Requirements
torch
torchvision
numpy
scipy
pandas
matplotlib
pytorch-lightning
scikit-learn


(Install using pip or conda)

▶️ Train the Model
ScaloNet_Pretraining.ipynb
Layer_wise_tsne.ipynb
Fine_tuning.ipynb



📊 Dataset

Real milling machine experiment

Multiple operating speeds (RPM)

Multiple fault categories (BF/GF/TF/Normal)

Balanced source and target domain

(dataset not included — contact author for access)

📌 Applications

Rotating machinery monitoring

Industrial IoT

Predictive maintenance

Fault classification

Condition monitoring

📖 Reference

To be updated after publication.

✍️ Author

Wasim Zaman
University of Ulsan
Email: wasim94@mail.ulsan.ac.kr