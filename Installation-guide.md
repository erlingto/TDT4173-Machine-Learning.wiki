# TDT4137 Machine Learning

## Project Description
This is the main project of the NTNU course TDT4137 - Machine Learning.
The purpose of this project is to compare classic Convolutional Neural Network (CNN) to the new Capsule neural network (Capsnet) on the same dataset.
We developed a program with our implementation of CNN based and an adaptation of a Capsnet implementation, both based on the Pythorch framework.
The original Capsnet implementation (All rights to jindongwang) can be found here: https://github.com/jindongwang/Pytorch-CapsuleNet
The runtime of this project is configurable by choosing witch classifier utilize (CNN or Capsnet) and a mode between "train and evaluate" or "conduct a study".

Both the implementations supports the use of a CUDA enabled graphic card for speeding up the training process.

### Train and Evaluate
In this mode, the program will train the selected model on the whished parameters. The program gives the possibility to save and load trained classifier weights. There are options for plotting statistics about the training prosess like the loss plot per epoch. 
### Conduct a study 
In this mode, the program will conduct a study on the selected classifier for finding the best hyperparameters. Both the number of trials and hyperparameters' value range is configurable.
A study is then saved as a CSV file and as a object dump. Graphs are generating visualising importance of each hyperparameter in the final score, trial-score and a empirical distribution of all the results. 
Parameter optimalization is implemented with the Optuna library
### Dataset
Dataset is composed of 4242 pictures of flowers divided in 5 categories: Sunflower, Rose, Dendelion, Daisy and Tulip.
Source of the dataset : https://www.kaggle.com/rishitchs/final-flowers-course-project-dataset

## Installation Guide

## User Guide
Run "main.py" for starting the program. "main.py" accepts parameters for d