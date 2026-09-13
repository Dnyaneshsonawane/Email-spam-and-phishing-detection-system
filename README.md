# 📧 Email Spam & Phishing Detection Using Machine Learning

> An intelligent email security system that automatically fetches emails using **IMAP**, securely authenticates the email account using **2-Step Verification / App Password**, and classifies emails as **Spam, Phishing, or Legitimate** using Machine Learning.

---

## 📌 About The Project

Email has become one of the most common communication methods, but it is also widely used for **spam, phishing, scams, and malicious attacks**.

This project provides a Machine Learning-based solution for detecting suspicious emails.

The system connects to an email account using **IMAP (Internet Message Access Protocol)**, retrieves email messages, processes the email content using Natural Language Processing techniques, and uses a **Naive Bayes classifier** to identify suspicious messages.

The project was developed as a **team project for a hackathon** with the goal of improving email security through automation and Machine Learning.

---

## 🎯 Objectives

* 📩 Automatically retrieve emails from an email account
* 🔐 Provide secure email authentication using **2-Step Verification / App Password**
* 🧹 Clean and preprocess email text
* 🔤 Convert email text into Machine Learning features
* 🤖 Detect spam emails automatically
* 🎣 Identify potentially phishing emails
* 📊 Evaluate the performance of the Machine Learning model
* 🛡️ Provide an additional layer of email security

---

# ✨ Key Features

### 📥 1. Automatic Email Fetching

The system uses **IMAP** to connect to the email server and retrieve emails from the user's mailbox.

```text
Email Account
      ↓
    IMAP
      ↓
Fetch Emails
      ↓
Extract Email Content
```

---

### 🔐 2. Secure Authentication

The project uses **2-Step Verification** for improved account security.

When supported by the email provider, an **App Password** can be generated after enabling 2-Step Verification and used for IMAP authentication instead of the normal account password.

```text
Email Account
      ↓
2-Step Verification
      ↓
App Password
      ↓
IMAP Authentication
      ↓
Secure Email Access
```

> ⚠️ **Security Note:** Never upload your email password, App Password, API key, or other credentials to GitHub. Store sensitive values in environment variables or a `.env` file and add `.env` to `.gitignore`.

---

### 🧹 3. Email Preprocessing

Before classification, email content is cleaned and prepared for the Machine Learning model.

Typical preprocessing includes:

* Converting text to lowercase
* Removing unnecessary characters
* Removing unwanted spaces
* Tokenization
* Removing stop words
* Text normalization

---

### 🔤 4. Feature Extraction

The processed email text is converted into numerical features that can be understood by the Machine Learning algorithm.

**TF-IDF (Term Frequency–Inverse Document Frequency)** can be used for converting text into numerical feature vectors.

```text
Raw Email
    ↓
Text Cleaning
    ↓
Tokenization
    ↓
TF-IDF Vectorization
    ↓
Numerical Features
```

---

### 🤖 5. Naive Bayes Classification

The project uses the **Naive Bayes algorithm** for text classification.

Naive Bayes is particularly useful for text-based classification problems because it is simple, fast, and effective for high-dimensional textual data.

The model learns patterns from previously labeled emails and uses those patterns to classify new emails.

---

# 🔄 Complete System Workflow

```text
                 EMAIL ACCOUNT
                       │
                       ▼
              2-Step Verification
                       │
                       ▼
                  App Password
                       │
                       ▼
                IMAP Connection
                       │
                       ▼
                 Fetch Emails
                       │
                       ▼
              Extract Email Text
                       │
                       ▼
              Text Preprocessing
                       │
                       ▼
               Feature Extraction
                  (TF-IDF)
                       │
                       ▼
              Naive Bayes Model
                       │
                       ▼
                Email Prediction
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
        HAM          SPAM       PHISHING
     Legitimate
```

---

# 🧠 Machine Learning Pipeline

The Machine Learning pipeline can be represented as:

```text
Dataset
   ↓
Data Cleaning
   ↓
Text Preprocessing
   ↓
Train / Test Split
   ↓
TF-IDF Vectorization
   ↓
Naive Bayes Training
   ↓
Model Evaluation
   ↓
Prediction
```

---

# 🛠️ Technologies & Tools

| Technology             | Usage                      |
| ---------------------- | -------------------------- |
| 🐍 Python              | Core Programming           |
| 🤖 Scikit-learn        | Machine Learning           |
| 🧠 NLP                 | Email Text Processing      |
| 📊 Pandas              | Data Processing            |
| 🔢 NumPy               | Numerical Operations       |
| 📧 IMAP                | Email Retrieval            |
| 🔐 2-Step Verification | Account Security           |
| 🔑 App Password        | Secure IMAP Authentication |
| 📈 Matplotlib          | Visualization              |
| 📓 Jupyter Notebook    | Model Development          |

---

# 📂 Project Structure

```text
Email-Spam-Phishing-Detection/
│
├── dataset/
│   └── email_dataset.csv
│
├── src/
│   ├── preprocessing.py
│   ├── model.py
│   ├── email_fetcher.py
│   └── main.py
│
├── notebooks/
│   └── spam_detection.ipynb
│
├── requirements.txt
├── .gitignore
├── README.md
└── .env.example
```

> Adjust the folder names above to match your actual repository structure.

---

# ⚙️ Installation & Setup

## 1️⃣ Clone the Repository

```bash
git clone <your-github-repository-url>
```

Move into the project directory:

```bash
cd Email-Spam-Phishing-Detection
```

---

## 2️⃣ Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔐 Email Configuration

If the project uses Gmail or another provider that supports App Passwords:

1. Enable **2-Step Verification** on the email account.
2. Generate an **App Password**.
3. Use the App Password for IMAP authentication.
4. Do **not** put the App Password directly into the source code.
5. Store credentials securely using environment variables or `.env`.

Example:

```text
EMAIL_ADDRESS=your_email@example.com
EMAIL_APP_PASSWORD=your_app_password
```

### ⚠️ Important

Do not commit:

```text
.env
```

to GitHub.

Add it to `.gitignore`:

```text
.env
venv/
__pycache__/
*.pyc
```

---

# 📩 IMAP Email Retrieval

The system establishes an IMAP connection with the email server and retrieves messages from the mailbox.

Conceptually:

```text
Connect to Mail Server
        ↓
Authenticate
        ↓
Select Mailbox
        ↓
Search Emails
        ↓
Fetch Email
        ↓
Extract Subject / Body
        ↓
Send Text to ML Model
```

This makes the project more practical than a simple dataset-based spam classifier because it can work with **actual email messages**.

---

# 🔍 Email Classification

After an email is retrieved:

```text
Email
  ↓
Subject + Body
  ↓
Preprocessing
  ↓
TF-IDF
  ↓
Naive Bayes
  ↓
Prediction
```

Example:

### Input

```text
Congratulations! You have won a cash prize.
Click the link below to claim your reward.
```

### Prediction

```text
⚠️ Suspicious Email
Category: Spam / Phishing
```

---

### Legitimate Email

```text
Hello,

The meeting has been scheduled for tomorrow at 10 AM.

Regards
```

### Prediction

```text
✅ Legitimate Email
```

---

# 📊 Model Evaluation

The Machine Learning model can be evaluated using:

### Accuracy

Measures the overall percentage of correctly classified emails.

### Precision

Measures how many emails predicted as spam/phishing were actually spam/phishing.

### Recall

Measures how many actual spam/phishing emails were successfully detected.

### F1-Score

Provides a balance between Precision and Recall.

### Confusion Matrix

Helps visualize correct and incorrect predictions.

```text
                Predicted
             Spam     Ham

Actual Spam   TP       FN

Actual Ham    FP       TN
```

---

# 🔒 Security Considerations

Security is an important part of this project because it interacts with an email account.

The project follows these principles:

* 🔐 Use 2-Step Verification
* 🔑 Use App Password where required
* 🚫 Never hard-code credentials
* 🚫 Never upload `.env`
* 🚫 Never commit passwords or API keys
* 🔒 Keep authentication information private

---

# 🌟 What Makes This Project Different?

Many beginner spam detection projects only train a model on a dataset.

This project goes one step further by combining:

```text
Machine Learning
       +
Natural Language Processing
       +
Email Automation
       +
IMAP
       +
Secure Authentication
       +
Cybersecurity
```

This makes it a more practical **real-world email security project**.

---

# 📚 Concepts Used

This project demonstrates knowledge of:

* Python Programming
* Machine Learning
* Natural Language Processing
* Text Classification
* Naive Bayes
* TF-IDF
* Data Preprocessing
* Model Evaluation
* Email Protocols
* IMAP
* Email Authentication
* Cybersecurity Fundamentals

---

# 🚀 Future Enhancements

The project can be further improved by adding:

* 🌐 Web-based dashboard
* ⚡ Real-time email monitoring
* 🔗 Malicious URL detection
* 🧠 Deep Learning-based classification
* 📱 Mobile notification system
* 📊 Email analytics dashboard
* 🗂️ Automatic spam folder management
* 🔍 Sender reputation analysis
* 🛡️ Attachment-based threat detection
* 🤖 Multiple ML model comparison

---

# 👥 Project Information

**Project:** Email Spam & Phishing Detection

**Type:** Team Project

**Event:** Hackathon

**Domain:** Machine Learning + Cybersecurity

**Primary Language:** Python

**Primary Algorithm:** Naive Bayes

---

# 👨‍💻 Skills Demonstrated

```text
Python
Machine Learning
Natural Language Processing
Naive Bayes
TF-IDF
Data Preprocessing
Email Automation
IMAP
Secure Authentication
Cybersecurity
Problem Solving
Team Collaboration
```

---

# 🏁 Conclusion

The **Email Spam & Phishing Detection** project demonstrates how Machine Learning can be combined with email communication protocols and security practices to solve a real-world cybersecurity problem.

The system securely accesses emails using **IMAP**, processes their content using NLP techniques, and applies a **Naive Bayes classifier** to identify suspicious and legitimate messages.

The project provides practical experience in **Machine Learning, NLP, email automation, authentication, and cybersecurity**, making it a strong academic and portfolio project.

---

### 📌 Disclaimer

This project is developed for **educational and research purposes**. Always follow the security and usage policies of your email service provider when accessing email accounts programmatically.


