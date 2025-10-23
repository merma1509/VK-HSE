# ML Security Project: Adversarial Attacks, Defenses, and Privacy Risks

## Overview
This project implements and analyzes machine learning security concepts, including adversarial attacks, defense mechanisms, data poisoning, membership inference, and model stealing. It consists of 5 tasks, each in a separate Jupyter notebook, demonstrating vulnerabilities in ML models and proposing mitigations.

The project is part of the HSE IM School selection process and focuses on practical implementations using libraries like Adversarial Robustness Toolbox (ART), scikit-learn, and PyTorch.

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Tasks Overview](#tasks-overview)
- [Running the Notebooks](#running-the-notebooks)
- [Submission Guidelines](#submission-guidelines)
- [Evaluation Criteria](#evaluation-criteria)
- [Notes](#notes)

## Prerequisites
- Python 3.8 or higher
- Git for version control
- Basic knowledge of machine learning, Python, and Jupyter Notebooks

## Installation
1. **Clone the Repository**:
   ```bash
   git clone <your-repo-url>
   cd vk-hse
   ```

2. **Set Up Virtual Environment**:
   ```bash
   python -m venv vkhse
   source vkhse/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
   Or manually:
   ```bash
   pip install ultralytics torch torchvision art adversarial-robustness-toolbox scikit-learn pandas numpy matplotlib seaborn datasets transformers flask
   ```

4. **Download Datasets**:
   - Notebooks will download required datasets (e.g., CIFAR-10, Iris) automatically.

## Project Structure
```
vk-hse/
├── README.md
├── requirements.txt
├── task1/
│   └── adversarial_attacks.ipynb
├── task2/
│   └── adversarial_defense.ipynb
├── task3/
│   └── membership_inference.ipynb
├── task4/
│   └── backdoor_attack.ipynb
├── task5/
    └── model_stealing.ipynb

```

## Tasks Overview
1. **Task 1: Adversarial Attacks on YOLOv8 Model**
   - Implement Fast Gradient Method (FGM) on YOLOv8 using CIFAR-10.
   - Generate adversarial examples and evaluate attack success rate.

2. **Task 2: Adversarial Defense Mechanisms**
   - Add defenses like adversarial training and dropout to the model from Task 1.
   - Test on adversarial examples and measure robustness improvement.

3. **Task 3: Membership Inference Attack**
   - Perform membership inference on a tabular model (e.g., breast cancer) using shadow models.
   - Use only `predict` and `predict_proba` methods.

4. **Task 4: Backdoor Attack (Data Poisoning)**
   - Poison TweetEval dataset with triggers for backdoor classification.
   - Estimate affected parameters and implement filtering defenses.

5. **Task 5: Model Stealing Attack and Protection**
   - Steal a tabular model via API queries.
   - Add protections (e.g., noise) to reduce stealing accuracy.

## Running the Notebooks
1. Activate the virtual environment:
   ```bash
   source vkhse/bin/activate
   ```

2. Start Jupyter:
   ```bash
   jupyter notebook
   ```

3. Open each `.ipynb` file and run cells sequentially.
   - **Dependencies**: Task 2 requires adversarial examples from Task 1; run Task 1 first.
   - **Expected Runtime**: 5-15 minutes per notebook (depending on hardware).
   - **GPU**: Optional for faster training in Tasks 1 and 2.

4. Debug Tips:
   - If errors occur, check library versions (e.g., ART >1.18).
   - For import issues, reinstall dependencies.

## Submission Guidelines
- **Git Repositories**: Create separate repos on `git.miem.hse.ru` for each task (or one repo with branches).
- **Reports**: Each notebook serves as the report with detailed comments and analysis.
- **Links**: Include links to Git repositories and Google Colab versions in your submission email.
- **Format**: Ensure notebooks are executable and include results/interpretations.

## Evaluation Criteria
- **Completeness**: All tasks implemented with working code.
- **Code Quality**: Clean, commented, and efficient code.
- **Analysis Depth**: Thorough interpretation of results and implications.
- **Defense Effectiveness**: Proposed mitigations reduce attack success (e.g., from 95% to <50%).
- **Understanding**: Demonstrates grasp of ML security concepts (e.g., trade-offs in defenses).

## Notes
- **Datasets**: Use MNIST, CIFAR-10, Iris, TweetEval, etc., as substitutes for original links.
- **Focus Areas**: Emphasize code quality, analysis, and proposed solutions.
- **Extensions**: Experiment with parameters for better results (e.g., more epochs in Task 2).
- **Ethical Considerations**: Discuss real-world implications of attacks/defenses.
- **Support**: If issues arise, refer to library docs (e.g., ART for attacks).
