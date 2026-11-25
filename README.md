# AVDM

This repository contains the plots used for the 2026 course "Analysis and Visualisation of Massive Data" of the MsC programme in Complex Systems and Biophysics of Universitat de Barcelona. 

The subject studied was the dataset of serious car accidents in Catalunya from 2010 to 2023, titled ''Accidents de trànsit amb morts o ferits greus a Catalunya''.

**Students**:    
Frank Ioannis Papadakis Wood   
Daniel-José Romero Meraner   
Raúl Rafael Ramirez Nethersole    

## Requirements
Conda (Anaconda or Miniconda)

## Setup 
First create the enviroment:
```bash
conda env create -f environment.yml
conda activate avdm
```

## Run
To run the notebooks that generate the plot:
```bash
jupyter lab 
```
And then open any of the files in the notebooks folder to generate the plots, which are in the figures folder.

## Data
Data are already included in the repository. Original source:
[Accidents de trànsit amb morts o ferits greus a Catalunya](https://analisi.transparenciacatalunya.cat/Transport/Accidents-de-tr-nsit-amb-morts-o-ferits-greus-a-Ca/rmgc-ncpb/about_data)

## AI usage note
-AI tools like Claude and ChatGPT were used to edit and improve some of the figures in the notebooks and to help create some of the code. 
-The research ideas and concepts of the figures were our own creation
