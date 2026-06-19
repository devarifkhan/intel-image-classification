# Intel-Image-Classification-with-PyTorch

#### Language and Libraries

<p>
<a><img src="https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=darkgreen" alt="python"/></a>
<a><img src="https://img.shields.io/badge/Pandas-2C2D72?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas"/></a>
<a><img src="https://img.shields.io/badge/Numpy-777BB4?style=for-the-badge&logo=numpy&logoColor=white" alt="numpy"/></a>
<a><img src="https://img.shields.io/badge/opencv-%23white.svg?style=for-the-badge&logo=opencv&logoColor=white" alt="opencv"/></a>
<a><img src="https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white" alt="pytorch"/></a>
<a><img src="https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)" alt="docker"/></a>
<a><img src="https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)" alt="aws"/></a>
</p>

## Problem Statement

In this project, I have created an API which predicts a different type of Natural Scenes around the world.

## Solution Proposed

The solution I proposed for the above problem is that I have used Computer Vision to solve the above problem to detect different types of natural scenes.
I have used the PyTorch framework to solve the above problem and also created a custom object detection network with the help of PyTorch.
Then I created an API that takes in the images and predicts what type of natural scene it is. Then I dockerized the application and deployed the model on the AWS cloud.

## Dataset Used

This Data contains around 25k images of size 150x150 distributed under 6 categories.

```text
{'buildings' -> 0, 'forest' -> 1, 'glacier' -> 2, 'mountain' -> 3, 'sea' -> 4, 'street' -> 5}
```

The Train, Test and Prediction data is separated in each zip files. There are around 14k images in Train, 3k in Test and 7k in Prediction.

## API

![Screenshot](static/snip1.png)
![Screenshot](static/snip2.png)
![Screenshot](static/snip3.png)
![Screenshot](static/snip4.png)

## How to Run

### Option A: Run Locally (without AWS)

#### Step 1 - Clone the repository

```bash
git clone <repository-url>
```

#### Step 2 - Create a conda environment

```bash
conda create -p env python=3.8 -y
conda activate env
```

#### Step 3 - Install the requirements

```bash
pip install -r requirements.txt
pip install torch torchvision pillow
```

#### Step 4 - Download the dataset manually

Download `data.zip` from [Kaggle Intel Image Classification](https://www.kaggle.com/datasets/puneet6060/intel-image-classification) and place it at:

```
artifacts/DataIngestion/data.zip
```

Create the folder first if it doesn't exist:

```bash
mkdir -p artifacts/DataIngestion
```

#### Step 5 - Set LOCAL_MODE environment variable

Linux/Mac:

```bash
export LOCAL_MODE=true
```

Windows (PowerShell):

```powershell
$env:LOCAL_MODE = "true"
```

Windows (CMD):

```cmd
set LOCAL_MODE=true
```

#### Step 6 - Run the application server

```bash
python app.py
```

#### Step 7 - Train the model

```
http://localhost:5000/train
```

#### Step 8 - Run prediction

```
http://localhost:5000/predict
```

---

### Option B: Run with AWS

#### Step 1 - Clone the repository

```bash
git clone <repository-url>
```

#### Step 2 - Create a conda environment

```bash
conda create -p env python=3.8 -y
conda activate env
```

#### Step 3 - Install the requirements

```bash
pip install -r requirements.txt
```

#### Step 4 - Export the environment variables

```bash
export AWS_ACCESS_KEY_ID=<AWS_ACCESS_KEY_ID>
export AWS_SECRET_ACCESS_KEY=<AWS_SECRET_ACCESS_KEY>
export AWS_DEFAULT_REGION=<AWS_DEFAULT_REGION>
```

Before running the server application make sure your `s3` bucket is available and contains the dataset.

#### Step 5 - Run the application server

```bash
python app.py
```

#### Step 6 - Train the model

```
http://localhost:5000/train
```

#### Step 7 - Run prediction

```
http://localhost:5000/predict
```

---

## Run with Docker

1. Check if the Dockerfile is available in the project directory

2. Build the Docker image

```
docker build --build-arg AWS_ACCESS_KEY_ID=<AWS_ACCESS_KEY_ID> --build-arg AWS_SECRET_ACCESS_KEY=<AWS_SECRET_ACCESS_KEY> --build-arg AWS_DEFAULT_REGION=<AWS_DEFAULT_REGION> .
```

3. Run the Docker image

```
docker run -d -p 5000:5000 <IMAGEID>
```

## Tech Stack Used

1. Python
2. Flask
3. PyTorch
4. Docker
5. Computer Vision

## Infrastructure Required (for AWS deployment)

1. AWS S3
2. AWS EC2
3. AWS ECR
4. GitHub Actions

## Project Structure

**Artifact** : Stores all artifacts created from running the application

**Components** : Contains all components of the Machine Learning Project

- DataIngestion
- DataValidation
- ModelTrainer
- ModelEvaluation
- ModelPusher

**Custom Logger and Exceptions** are used in the project for better debugging purposes.

## Conclusion

I have created an API which predicts the different types of Natural Scenes around the world.

=====================================================================
