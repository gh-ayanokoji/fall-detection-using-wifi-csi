# Deep Learning-Based Fall Detection Using WiFi CSI

 Project Overview

This project focuses on developing a **Deep Learning-Based Fall Detection System using WiFi Channel State Information (CSI)**. It uses WiFi CSI signals to identify and detect human fall activities without requiring wearable sensors or physical devices attached to the human body.

The project is implemented in a Jupyter Notebook and demonstrates how deep learning techniques can be applied to WiFi signal data for human activity recognition and fall detection.

 📊 Dataset Information

The project uses the **WiFall dataset**, which contains WiFi Channel State Information (CSI) data for fall detection and human activity recognition.

One of the main advantages of this implementation is that you do not need to manually download or upload the dataset.

- A built-in data pipeline automatically downloads the dataset.
- The dataset is automatically extracted and processed.
- Data is divided into training and testing sets.
- The pipeline prepares the data for deep learning model training.

You can also experiment with other WiFi CSI datasets. However, you may need to modify the preprocessing pipeline, data loading functions, and model input configurations according to the structure and format of the selected dataset.
 Deep Learning Architecture

This project uses a combination of **Custom CNN (Convolutional Neural Network) and BiGRU (Bidirectional Gated Recurrent Unit)** for fall detection.

1. Custom CNN
- Extracts important spatial features from WiFi CSI data.
- Learns meaningful patterns from the input signals.
- Helps identify variations in WiFi signal characteristics.

 2. BiGRU
- Captures sequential and temporal information from CSI signals.
- Processes information in both forward and backward directions.
- Helps understand signal variations over time.

 3. Combined CNN-BiGRU Model

The CNN and BiGRU architectures work together to learn spatial and temporal features from WiFi CSI data, making the system suitable for recognizing fall-related signal patterns.

 ⚙️ Key Features

- Deep learning-based fall detection.
- WiFi CSI-based human activity recognition.
- Automated dataset downloading and preprocessing.
- Built-in data splitting pipeline.
- Custom CNN and BiGRU architecture.
- Training and testing workflow.
- Performance evaluation of the trained model.
- Easy-to-understand Jupyter Notebook implementation.
- Support for experimentation with different datasets.

 Implementation

The complete implementation is provided in a Jupyter Notebook.

The notebook covers the following steps:

1. Importing the required Python libraries.
2. Automatically downloading the WiFall dataset.
3. Extracting and preprocessing WiFi CSI data.
4. Splitting the dataset into training and testing sets.
5. Building the Custom CNN-BiGRU architecture.
6. Training the deep learning model.
7. Evaluating the model's performance.
8. Analyzing the fall detection results.

📈 Model Training and Accuracy

The model is trained using the available WiFall dataset. You can experiment with different hyperparameters to improve the model's performance.

For example:
- Increase the number of epochs for longer training.
- Experiment with different batch sizes.
- Adjust the learning rate.
- Tune CNN and BiGRU architecture parameters.

**Note:** Increasing the number of epochs does not guarantee better accuracy. Monitor validation performance to avoid overfitting.

💻 Technologies Used

- Python
- Jupyter Notebook
- Deep Learning
- Custom CNN
- BiGRU
- WiFi Channel State Information (CSI)
- NumPy
- Pandas
- TensorFlow / Keras or PyTorch (according to implementation)

 Dataset

**Dataset Name:** WiFall

The project includes an automated pipeline to download and prepare the dataset, so manual dataset uploading is not required.

You can explore other WiFi CSI datasets by modifying the existing data pipeline.

 Project Objective

The main objective of this project is to explore how WiFi Channel State Information combined with deep learning techniques can be used to develop a non-intrusive human fall detection system.

This approach demonstrates the potential of WiFi sensing technology in applications such as smart homes, elderly care monitoring, and intelligent healthcare environments.

  Contribution

Contributions, suggestions, and improvements are welcome. Feel free to fork this repository and experiment with different deep learning architectures or WiFi CSI datasets.

 Acknowledgment

This project is developed for learning and research purposes to demonstrate the application of deep learning in WiFi CSI-based human fall detection.

If you find this project useful, consider giving the repository a star!
