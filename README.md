# disease_prediction
# Disease Prediction System

A web-based **Disease Prediction System** that predicts possible diseases based on user-provided symptoms using a machine learning model. The system also provides information such as disease descriptions, precautions, medications, diets, and recommended activities.

## Features

* User login and signup pages
* Guest login
* Symptom-based disease prediction
* Machine learning prediction using a trained SVC model
* Disease description
* Precautions
* Medication information
* Diet recommendations
* Workout/activity recommendations
* Web-based user interface
* Python ML prediction integrated with a Node.js server

## Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend

* Node.js
* Express.js
* Body Parser

### Machine Learning

* Python
* Scikit-learn
* Pandas
* NumPy
* SciPy
* Support Vector Classifier (SVC)

### Data

* CSV datasets
* JSON files
* Pre-trained machine learning model (`svc.pkl`)

## System Architecture

The system follows a **hybrid architecture** combining a web application with a machine learning backend.

### Architecture Flow

```text
User Interface (HTML/CSS/JS)
            ↓
     Node.js Server (Express)
            ↓
   API Request Handling Layer
            ↓
   Python ML Service (predict.py)
            ↓
   Pre-trained SVC Model (svc.pkl)
            ↓
   Prediction + Medical Data Lookup
            ↓
   Response Sent Back to Node.js
            ↓
   Display Results on Web UI
```

### Architecture Components

* **Frontend Layer**

  * Handles user interaction
  * Collects symptoms from users
  * Displays prediction results

* **Backend Layer (Node.js + Express)**

  * Acts as middleware between frontend and ML model
  * Sends symptom data to Python script
  * Receives prediction results

* **Machine Learning Layer (Python)**

  * Loads trained SVC model
  * Processes input symptoms
  * Predicts disease

* **Data Layer**

  * CSV and JSON files store:

    * Disease descriptions
    * Medications
    * Precautions
    * Diet plans
    * Workout suggestions

## Project Structure

```text
Disease-Prediction/
│
├── venv/
│
├── description.csv
├── diets.csv
├── diseases_list.json
├── medications.csv
├── precautions_df.csv
├── Symptom-severity.csv
├── symptoms_dict.json
├── symtoms_df.csv
├── Training.csv
├── workout_df.csv
│
├── svc.pkl
│
├── predict.py
├── generate_svc.py
│
├── server.js
│
├── project.html
├── main.html
├── main1.html
├── login.html
├── signup.html
├── guest-login.html
├── google-login.html
│
├── script.js
├── styles.css
│
└── README.md
```

## Requirements

Install the following before running the project:

* Python 3.13 or compatible Python version
* Node.js
* npm
* Visual Studio Code (recommended)

Check the installations:

```bash
python --version
node --version
npm --version
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/aishwarya23s/Disease-Prediction.git
```

Move into the project directory:

```bash
cd Disease-Prediction
```

### 2. Create a Python virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

#### Windows PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

If blocked:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

Then activate again:

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install Python dependencies

```bash
pip install pandas numpy scikit-learn flask flask-cors
```

## Node.js Setup

Install dependencies:

```bash
npm install express body-parser
```

## Running the Project

### Step 1 — Activate virtual environment

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 2 — Start Node.js server

```bash
node server.js
```

Server runs at:

```text
http://localhost:5000
```

### Step 3 — Open in browser

```text
http://localhost:5000
```

## Testing the Machine Learning Model

Example input:

```powershell
python predict.py '{\"symptoms\":[\"itching\",\"skin_rash\"]}'
```

Example output:

```json
{
  "disease": "Fungal infection",
  "description": "Fungal infection is a common skin condition caused by fungi.",
  "precautions": [],
  "medications": [],
  "diets": [],
  "workouts": []
}
```

## Machine Learning Model

The system uses a pre-trained **Support Vector Classifier (SVC)** stored in:

```text
svc.pkl
```

### Prediction Flow

```text
Symptoms Input
      ↓
Node.js Server
      ↓
Python ML Script
      ↓
SVC Model Prediction
      ↓
Medical Data Mapping
      ↓
Final Response to UI
```

## Important Notes

* `venv` should not be uploaded to GitHub
* Use relative paths only
* `svc.pkl` is pre-trained and included
* Do not use system-specific file paths

## Troubleshooting

### Python not recognized

Reinstall Python and enable PATH option.

### Virtual environment issue

```bash
python -m venv venv
```

### PowerShell restriction

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

### Express not found

```bash
npm install express body-parser
```

### Port issue

Stop existing server and rerun:

```bash
node server.js
```

## Disclaimer

This project is for **educational purposes only** and should not be used as a medical diagnostic tool.

## Authors

Developed as a academic project.

## License

For academic and educational use only.
