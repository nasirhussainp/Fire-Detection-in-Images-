# Fire-Detection-in-Images-
Fire Detection in Images 
Project Overview  
This project uses a computer-vision / deep-learning model to detect fire in images. The main goal is to train/evaluate a model capable of identifying fire (and possibly non-fire) across diverse image settings (indoor/outdoor) and produce reliable detections.

Dataset  
Source: The dataset used (e.g., fire vs non-fire images from Kaggle or other source).  
Note: The dataset is not included in this repository due to size/storage constraints.  
You should provide a link or instructions where the dataset can be downloaded.  
Format: Images labeled as “fire” vs “non-fire” (or possibly bounding boxes if detection rather than classification).  
Important characteristics: varied backgrounds, lighting conditions, indoor vs outdoor settings, possibly different fire types (flame, smoke).  
If you used a specific dataset like the “Fire Detection Dataset” or “Fire & Smoke Dataset” from Kaggle, please mention it.

Notebook / Code  
The notebook (`fire_detection_in_images.ipynb` or your naming) contains the full pipeline:  
  1. Data loading & preprocessing (image resizing/normalization, train/val/test split)  
  2. Model architecture (for example CNN classifier or object detector)  
  3. Training loop, hyperparameter settings (epochs, batch size, optimizer)  
  4. Evaluation: metrics such as accuracy, precision, recall, confusion matrix (or mAP if detection)  
  5. Visualisation of example outputs (images with fire detected / not detected)  
Ensure the notebook has explanations (via markdown) for each step and clearly states your design choices.

