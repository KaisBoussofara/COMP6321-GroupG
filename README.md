# Courseproject
# README

This README file provides instructions on how to run the code for different tasks in this project. 

## Preprocessing

1. **Data Preparation**
   - Upload the dataset 'Dataset 1.zip' to Google Drive (Home directory).
   - Adjust your directory in the Colab according to the location you saved the file.
   - Make sure that you deleted all non-image-formated files like .DS_Store files as they generate errors during training. 

2. **Running the Code**
   - Execute the 'preprocessing.ipynb' file in  Google Colab

3. **Training & Testing**
   - Execute the 'Training+Testing+tSNE.ipynb' file in  Google Colab.
   - Take care as it exceeds more than 5 hours (T4 GPU) or 1.33 hours (V100 GPU).
   - The model results are saved and shared
   - If you just invoke the model for tSNE visualization only, it takes 3 to 5 minutes approximately.
  
4. **Feature Visualization & Classification using ML models** Applied on dataset 2 and 3.
   - Presuming you uploaded the datasets folders, change the directories to match your drive.
   - Run the 'Feature Visualization Using Pretrained Encoder + ML models (SVM, KNN) Classification.ipynb' cells sequentially.
   - In the uploaded notebook, I have already printed the features size, which is 6000 by 512 for ResNet-18 and 6000 by 1280 for MobileNet-V2 encoders.
   - These features are classified using SVM and KNN models separately.
  
   - Final Note: We tried also VGG-16 in the 'VGG-16_DS2' notebook on dataset 2, but we noticed the feature size was 6000 by 1000, which means the shown features do not represent the internal ones.   
   
