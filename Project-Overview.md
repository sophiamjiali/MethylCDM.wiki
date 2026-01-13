# Overview

The project overview page is intended for informal documentation of exact experimental procedure during project development to aid manuscript writing upon its completion. Please feel welcome to record information in bullet-points.

# Developer Notes

## Current Progress
- developed MethylTrain for DNA methylation preprocessing (pending deployment, manuscript after this project is done)
- first pass of β-VAE done 

## Next Steps
- revamping DNA methylation - WSI matching as per Hayden's suggestions (sample-type level)
- initial PCA of DNA methylation data for exploration and intuition regarding latent space
- adjusting β-VAE architecture to mitigate KL divergence collapse
- characterizing DNA methylation latent embeddings and evaluating fidelity
- downloading, processing, and performing patch extraction from the WSI into AnnData objects
     - requires sample manifest from DNA methylation data (or just do the full cohort and subset later)
     - split train-val-test AnnData objects and send to H4H cluster
- implement CDM architecture in PyTorch Lightning (see RNA-CDM code) in PyTorch Lightning
     - see β-VAE source code in this GitHub for example layout (just for reference)

# Methods

## 1. Data Acquisition

### 1.1 DNA Methylation
- pan-cancer approach with 10 datasets from TCGA; ~1200 samples post-processing

### 1.2 Whole-slide Images

## 2. Data Preprocessing

### 2.1 DNA Methylation
- sample QC, probe QC, imputation, clipping (I forgot exact details)

### 2.2 Whole-slide Images

## 3. β-VAE

### 3.1 Model Overview

### 3.2 Training Approach
- pan-cancer dataset of x size

## 4. MethylCDM

### 3.1 Model Overview

### 3.2 Training Approach