# AI-Driven Plagiarism Intelligence for Assignments

An adaptive plagiarism detection system powered by **IBM Watsonx.ai** and **Granite Foundation Models**. Designed to detect nuanced and AI-generated plagiarism, while learning from instructor-specific feedback and writing styles.

---

## Overview

Academic institutions struggle with:
- Detecting paraphrased and AI-generated assignments
- Adapting to individual instructor expectations
- Maintaining academic integrity across diverse content

**This project aims to build an intelligent system that:**
- Learns from past submissions and instructor comments
- Identifies AI-generated or paraphrased content
- Flags stylistic deviations based on historical data

---

##  Technology Stack

| Feature                 | Tech / Service                     |
|-------------------------|------------------------------------|
|  AI Model             | IBM Granite (Foundation Model)     |
|  Cloud Infrastructure | IBM Cloud Lite                     |
|  Prompt Engineering   | Watsonx.ai Prompt Lab              |
|  Input                | Student Assignments, Instructor Style |
|  Output               | Similarity %, AI Probability %, Risk Levels |

---

## 🔬 How It Works

### Inputs
-  **Assignment text** from student
-  **Instructor writing style** (tone, rules, feedback)

### Analysis via Watsonx.ai
- Semantic similarity detection
- AI-text generation probability
- Writing style comparison with past submissions

### Outputs
- **Similarity Score:** 0–100%  
- **AI Probability:** 0–100%  
- **Style Deviation:** Low / Moderate / High  
- **Plagiarism Risk:** Low / Moderate / High

---

