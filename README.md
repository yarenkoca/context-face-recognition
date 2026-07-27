# README

# Context and Face Recognition

A behavioral experiment software collecting accuracy recognizing faces after exposure to identities in different contexts + pre-processing data. 

---

## Overview

This repository contains the partial workflow for investigating the effects of context on face recognition.

The project includes:

- experiment implementation
- stimulus presentation logic
- data collection procedures
- data preprocessing

NOTE: This project is not readily replicable as stimuli were removed due to copyright issues and the experiment is designed to be run on the Pavlovia platform. Preprocessing should run with no issues.
This is created for portfolio purposes and it does not thus include the commit history.

---

## My Role

**Sole developer of experiment software**

Responsibilities included:

- collaboratively designing and programming the experiment
- implementing experimental logic
- managing version-controlled code
- developing data preprocessing pipelines

---

## Technologies

### Programming Languages
- JavaScript / R

### Tools & Libraries
- jsPsych
- Pavlovia
- data.table


---

# Repository Structure

# Directories

- `data-analysis`:
  - `data`: data files (`raw` and `clean`)
  - `src`: source code or scripts for project
  - Project structure inspired by [Wilson et al. 2017](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005510) and [Max Shinn](https://maxshinnpotential.com/).

- `experiment-files`
  - `index.html`: main experiment code
  - `jspsych`: jspsych required files and plugins
  - `detect-min.js` : jspsych requirement
  - `libb`: jspsych requirement - it's normally "lib" but I call it "libb" because I edited the code to ignore some of the metadata that I didn't want in the data output
  - `styleetc.css`: css for stimulus presentation styles (e.g., image size)
  - `LU_Consent_Form.pdf`, `LU_consent.png`: Consent form for participants (to view and download)
  - `debriefing.png`: Debriefing form for participants.
  
  
# Data Collection

- Participants are presented with identities depicted in various contexts. They are later asked to report whether they recognize the same identities in new contexts.
- Collected participant data (e.g., age, gender), responses, subset of images they saw, which images they saw on a given trial, etc.
- Data are collected in long form, as a .csv file, with one data file per participant that are concatenated during preprocessing.

---

# Data Analysis Pipeline

The analysis workflow includes:

## 1. Data preprocessing

- Read and concatenate files.
- Fix any errors during data collection (e.g., remove duplicates)
- Exclude subjects that did not meet the manipulation requirements.
- Exclude those that reported experiencing technical issues.
- Separate different phases of the experiment into different data tables.
- Separate qualitative and quantitative responses.
- Calculate sensitivity scores (d') for each participant based on their accuracy.
- Remove unnecessary columns (e.g., some metadata)
- Generate descriptives based on specific conditions.

---

# Reproducibility

To reproduce the experiment stimuli should be added and filenames in the code should be updated accordingly. Email me at yarennkoca@gmail.com if you need help.
To reproduce the preprocessing install the dependencies. "logan-analysis.Rmd" is the prerocessing file.

