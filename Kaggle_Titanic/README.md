# Kaggle Titanic Submission Guide

Follow these steps to submit your Kaggle Titanic solution via a Pull Request (do **not** push directly to `main`).

## 1. Clone the Repository

If you haven't cloned the repository yet, run:

```bash
git clone <repository-url>
cd <repository-folder>
```

## 2. Pull Latest Changes

Ensure your local `main` branch is up to date before creating a new branch:

```bash
git checkout main
git pull origin main
```

## 3. Create a New Branch

Create and switch to a new branch using your name:

```bash
git checkout -b submit-Your_Name
```

## 4. Rename and Add Your File

Rename your submission file to your full name (e.g., `Nguyen_Van_A.ipynb`) and place it inside the repository folder:

```bash
mv your_notebook.ipynb Your_Name.ipynb
```

## 5. Commit and Push Your Branch

Stage, commit, and push your changes to your new branch (not `main`):

```bash
git add Your_Name.ipynb
git commit -m "Add Titanic submission for Your_Name"
git push origin submit-Your_Name
```

## 6. Create a Pull Request (PR)

1. Go to the repository on **GitHub**.
2. Click the **"Compare & pull request"** button next to your recently pushed branch (`submit-Your_Name`).
3. Ensure the base branch is `main` and the compare branch is `submit-Your_Name`.
4. Add a brief title/description and click **"Create pull request"**.