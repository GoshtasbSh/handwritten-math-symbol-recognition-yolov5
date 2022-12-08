# Final Project

This is a **group assignment**.

## Code Implementation & Technical Report

The final deliverables include a 4-page IEEE-format report, code implementation and a detailed GitHub readme file.

The final project is due Tuesday, December 6 @ 11:59 PM. Find the complete [rubric](https://ufl.instructure.com/courses/455013/assignments/5244219) in the Canvas assignment.

## Training Data

The training data set is the same for every team in this course.

You can download the training data from the Canvas page:

* ["data_train.npy"](https://ufl.instructure.com/files/72247539/download?download_frd=1)
* ["t_train.npy"](https://ufl.instructure.com/files/72245951/download?download_frd=1)

## Edit this READ-ME

<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#dependencies">Dependencies</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#authors">Authors</a></li>
      </ul>
    
    
  </ol>
</details>



<!-- ABOUT THE PROJECT -->
## About The Project

We developed a machine learning system to classify mathematical symbols. In this project, we used Yolov5 to classify and object detection on the provided training dataset, train the model and evaluate its performances. For this project we used HiPerGator for computation. 

[YOLOv5 github url](https://github.com/ultralytics/yolov5)

Here is the confusion matrix:

<img src="confusion_matrix_object_detection_300epochs.png" alt="Logo" width="300" height="300">

<!-- GETTING STARTED -->
## Getting Started

For using this repository, we attach cloning the github url code in the train.ipynb and only by runnig the Train_MahsaAmini.ipynb you could clone yolov5 in your local directory. Moreover, you could clone it by the following code.
* YOLOv5
  ```sh
  git clone https://github.com/ultralytics/yolov5  # clone
  cd yolov5
  pip install -r requirements.txt  # install
  ```

### Dependencies

The requred libraries can be install by using the upper code and running (pip install -r requirements.txt  # install). Besides that, we used the following libraries for this project.


* OpenCV 4.5.2
  ```sh
  conda install -c conda-forge opencv
  ```
 * Shutill
  ```sh
  pip install shutil
  ```
  * YOLOv5
  ```sh
  pip install yolov5
  ```
  

### Installation

For running this model and project, we have two ipynb files (Train_MahsaAmini.ipynb, Test_MahsaAmini.ipynb). For training the model you can use the Train fiel and the final function is the classification_train for classification task and Object_detection_train for the training the object detection model. As we trained the model, you can use the pretrained model and run it in the Test file. We created two test function, one of them used for the easy test and print predicted labels for the inputs and accuracy. Then, the hard test function, can count the unique characters in each image and show the confidence of each character. Besides the print the unique labels class and names.






<!-- Authors -->
## Authors

Sanaz Motamedi 
<br>
Goshtasb Shahriari Mehr






