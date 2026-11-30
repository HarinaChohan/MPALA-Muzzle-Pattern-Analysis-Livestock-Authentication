# MPALA-Muzzle-Pattern-Analysis-Livestock-Authentication
## By Harina Chohan (666983) and Sylvia Njane (669203)

IMPALA is a computer-vision project that investigates whether cattle can be identified from the unique ridge and bead patterns visible on their muzzles. The project develops an end-to-end biometric-style pipeline: annotated image ingestion, animal-level data partitioning, image quality filtering, muzzle localisation, crop enhancement, deep feature extraction, similarity-based identification, and robustness and latency evaluation.

The final dataset used in the implemented pipeline contains 4,428 usable muzzle photographs representing 242 cattle. The data were separated by animal identity into 170 training animals (3,169 images), 36 validation animals (556 images), and 36 test animals (703 images). The notebook verifies zero animal-ID overlap across the three partitions. This is central to the project's validity because the objective is to recognise animals not encountered during model training.

A YOLOv5 detector localises the muzzle before the identification model processes a standardised crop. On the held-out test split, the detector achieved mAP@0.5 of 0.936 and mAP@0.5:0.95 of 0.530; the overall mean IoU reported in the project summary was 0.821. Five model configurations were trained for 30 epochs. The best validation-selected configuration was E6, a VGG16_BN backbone trained with weighted cross-entropy and triplet loss. It achieved test Rank-1 identification accuracy of 77.5% using three enrolment images, Rank-5 of 93.0%, ROC-AUC of 0.975, and equal error rate (EER) of 8.6%.

The results suggest that combining a dedicated muzzle detector with an embedding-based recognition approach can support open-set cattle enrolment. Three-shot enrolment improved performance over one-shot enrolment, JPEG quality reduction to 50% had little observed effect, and GPU inference was substantially faster than CPU inference. The system remains a research prototype: further field validation, broader capture conditions, improved representation of difficult animals, threshold calibration, and operational testing are required before deployment.

<img width="748" height="257" alt="image" src="https://github.com/user-attachments/assets/a4f02a14-8870-464e-ac12-e14618f95c4d" />

### Week-by-Week Methodology
4-Week Milestone Roadmap
#### Week 1: Field Protocol, Dataset Ingestion & Strict ID Partitioning
● Field Protocol and Image Review: Analyze field capture constraints,and images captured using smartphone cameras under early morning and afternoon natural light.
● Data Hygiene & Partitioning: Implement a custom PyTorch Dataset loader that iterates over individual cattle folders and splits data 70% Train / 30% Test strictly by animal_id. Verify that zero images from a training animal appear in validation/test sets to prevent data leakage.
● Deliverable: EDA notebook detailing class frequencies per animal, image resolution distribution, and a data-splitter script guaranteeing zero ID overlap across splits.
#### Week 2: Preprocessing, YOLO ROI Detection & Model Development
● Preprocessing Pipeline: Apply Contrast-Limited Adaptive Histogram Equalization (CLAHE) with a clipping limit and unsharp mask sharpening filters to highlight minute dermatoglyphic bead and ridge structures.
● YOLO ROI Extraction: Integrate a pre-trained or custom-trained YOLO model (e.g., YOLOv5/v7) to detect bounding boxes around muzzle patterns, automatically cropping and resizing images to pixels. 300×300
● Model Development: Set up transfer learning using pre-trained ImageNet weights on VGG16_BN and ResNet50 architectures. Fine-tune custom fully connected classification heads using SGD or Adam optimizers with dynamic learning rate decay.
● Deliverable: Modular PyTorch preprocessing module, cropped YOLO ROI output samples, and baseline training loss/accuracy curves across 30–50 epochs.
#### Week 3: Class Imbalance & Deep Embedding Learning
● Weighted Cross-Entropy (WCE): Implement a weighted loss function that dynamically scales loss penalization inversely proportional to class image counts, boosting accuracy for minority cattle classes with few images.
● Heavy Data Augmentation: Apply randomized rotations ( to ), horizontal flipping, −15◦15◦brightness jittering, Gaussian blur, blackout masks, and salt-and-pepper noise to simulate real-world farm conditions.
● Metric Learning / FaceNet (Advanced Extension): Implement Triplet Loss (Anchor, Positive, Negative) to train a ResNet50 backbone to output normalized 128-dimensional biometric embedding vectors.
● Deliverable: Comparative ablation table showing accuracy gains before and after WCE loss and augmentation.
#### Week 4: Robustness Testing, Latency & Final Evaluation
● Lossy Compression Experiments: Evaluate model accuracy under discrete levels of lossy JPEG image compression (retaining 100%, 50%, and 25% of original quality using Pillow/DCT) to simulate low-bandwidth rural or mobile deployment.
● Inference Speed Benchmarking: Compute mean processing latency per image (ms/image) and model loading times on CPU vs. GPU hardware.
● Visualizations & Report: Generate t-SNE plots mapping 128-d feature embeddings into 2D space to display clear cluster separation between individual animals. Submit your report and a live demo notebook.

<img width="1118" height="166" alt="image" src="https://github.com/user-attachments/assets/c8aca14d-67b9-4889-90ab-3af446a64362" />
