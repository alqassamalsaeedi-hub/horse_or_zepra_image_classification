🐴 Horse/Zebra Image Classification
This project aims to build and train a deep learning model to classify images of equids, specifically determining whether an image contains a Horse or a Zebra.

✨ Key Features
Transfer Learning: Utilizes a pretrained ResNet model to accelerate training and achieve high accuracy.

External Dataset Link: Dataset is hosted on Kaggle, keeping the repository lightweight.

🛠️ Prerequisites
Python: Version 3.7 or newer.

Jupyter Notebook or Google Colab.

Install libraries: pip install torch torchvision pandas numpy matplotlib

📂 Project Structure
Since the dataset is hosted externally, the data/ folder is not included in this repository. The structure is simplified:

.
├── model/
│   └── final_resnet_model.pth  # Model weights file
├── notebooks
│   └──HorseZebra_Classifier.ipynb  # Main code file (Jupyter Notebook)
└── README.md
└──requirments.txt
⚙️ Getting Started
1. Download the Dataset
The complete dataset for this project is hosted on Kaggle.

Navigate to the dataset link:

 (https://www.kaggle.com/datasets/balraj98/horse2zebra-dataset)

Download the dataset archive (usually a ZIP file).

Unzip the contents and place them in a folder named data/ at the root of your project directory, ensuring the following structure for training:

data/
├── train/
│   ├── horse/
│   └── zebra/
└── validation/
    ├── horse/
    └── zebra/
2. Model Setup and Training
Open the HorseZebra_Classifier.ipynb file. The code will automatically look for the data/ directory you created locally.

The code initializes the pretrained ResNet model.

The classification layer is modified for binary classification.

The model is trained using the data you downloaded.

(Continue with the rest of the Results and Contributing sections as before.)

⚙️ Getting Started
1. Data PreparationEnsure your training and validation images are correctly organized within the data/ directory, separated into horse and zebra subdirectories for each set.
2. Model Setup and TrainingOpen the HorseZebra_Classifier.ipynb file (or your main Python script) and follow the steps.Key Coding Steps:Load Pretrained ResNet: The ResNet model (e.g., ResNet-50) is loaded from the chosen framework's model zoo. The pre-trained weights are used to initialize the model.Core Code Snippet (PyTorch Example):Python# Load ResNet-50 and freeze initial layers
model = models.resnet50(weights=models.ResNet50_Weights.DEFAULT)
for param in model.parameters():
    param.requires_grad = False

# Modify the final fully connected layer for 2 classes
num_ftrs = model.fc.in_features
model.fc = nn.Linear(num_ftrs, 2)
Training: Only the newly added classification layers are trained for a few epochs.Saving Weights: The trained model weights are saved to the model_weights/ folder.3. InferenceTo make predictions on a new image:Python# Example Inference:
# Load the saved model weights
model.load_state_dict(torch.load('model_weights/final_resnet_model.pth'))
# Preprocess the new image and pass it through the model for prediction
prediction = model(preprocessed_image)
📈 ResultsMetricValueTraining 
Accuracy98.5%
Note: The high initial accuracy is largely attributed to the powerful feature extraction capabilities of the pretrained ResNet backbone.🤝 Contributing
Contributions are welcome! If you have suggestions for performance improvement (e.g., fine-tuning more layers, using different ResNet variants, or employing better augmentation techniques), please:Fork the repository.Create a new feature branch: git checkout -b feature/AmazingFeature.Commit your changes: git commit -m 'Add some AmazingFeature'.Push to the branch: git push origin feature/AmazingFeature.Open a Pull Request.