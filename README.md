# 📄 Plagiarism Detector using NLP and Machine Learning

**A Python-based web application that detects textual similarity between documents using TF-IDF vectorization and Cosine Similarity.**

## 📌 Project Overview

The Plagiarism Detector is a web-based application developed using Python and Flask to identify similar content between uploaded documents.

The system allows users to upload multiple files, extracts their textual content, and compares the first two uploaded documents to calculate a similarity percentage.

It also identifies potentially matching sentences, provides suggestions based on the similarity score, displays results through a visual dashboard, and generates a downloadable PDF plagiarism report.

The project demonstrates the application of Natural Language Processing (NLP), text processing, machine learning techniques, and web development in document similarity analysis.

## 🎯 Project Objectives

- Detect similarities between two textual documents.
- Extract text from different document formats.
- Apply NLP techniques for text similarity analysis.
- Calculate similarity percentages using TF-IDF and Cosine Similarity.
- Identify potentially matching sentences.
- Provide suggestions based on similarity levels.
- Generate downloadable PDF reports.
- Present similarity results through graphical visualization.

## ✨ Key Features

### 1. Multiple Document Upload
- Upload multiple documents through the web interface.
- Supports PDF, DOCX, CSV, and TXT files.
- Extracts textual content automatically.

### 2. Text Similarity Detection
- Uses TF-IDF vectorization to convert text into numerical representations.
- Applies Cosine Similarity to compare document content.
- Calculates an overall similarity percentage.

### 3. Sentence-Level Similarity Analysis
- Compares individual sentences from both documents.
- Identifies potentially matching sentences.
- Displays similarity scores for matched sentences.

### 4. Plagiarism Suggestions
The system provides suggestions based on the overall similarity score:

| Similarity Score | Result |
|---|---|
| Above 70% | High similarity |
| 41%–70% | Moderate similarity |
| 0%–40% | Low similarity |

### 5. Interactive Result Dashboard
- Displays the overall similarity percentage.
- Provides a doughnut chart representing similar and remaining content.
- Displays matching sentences.
- Shows recommendations based on similarity levels.

### 6. PDF Report Generation
- Generates a plagiarism analysis report.
- Includes the overall similarity score.
- Lists potentially matching content.
- Allows users to download the report.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Flask | Web application framework |
| Scikit-learn | Text vectorization and similarity |
| TF-IDF | Text feature extraction |
| Cosine Similarity | Document similarity calculation |
| PyPDF2 | PDF text extraction |
| Python-docx | DOCX text extraction |
| Pandas | Data processing dependency |
| ReportLab | PDF report generation |
| SpeechRecognition | Speech-to-text module |
| HTML | Frontend structure |
| CSS | User interface styling |
| JavaScript | Interactive functionality |
| Chart.js | Similarity visualization |

## 🧠 Methodology

### Step 1: Document Upload
The user uploads at least two documents through the Flask web interface.

### Step 2: Text Extraction
The application extracts text from the uploaded documents based on their file formats.

Supported formats:
- PDF
- DOCX
- CSV
- TXT

### Step 3: Text Vectorization
The extracted text is converted into numerical vectors using TF-IDF (Term Frequency–Inverse Document Frequency).

### Step 4: Similarity Calculation
Cosine Similarity is applied to calculate the similarity between the two document vectors.

### Step 5: Sentence-Level Comparison
The documents are divided into sentences and compared to identify potentially matching content.

### Step 6: Similarity Classification
The overall similarity percentage is used to generate a high, moderate, or low similarity suggestion.

### Step 7: Visualization
The results are displayed through a dashboard containing a similarity score, chart, and matching sentences.

### Step 8: Report Generation
A PDF report is generated and made available for download.

## 🧮 Mathematical Formula

**Cosine Similarity**

\[
Similarity(A,B)=
\frac{A\cdot B}{\|A\|\|B\|}
\]

Where:

- A and B represent the TF-IDF vectors of two documents.
- A · B represents the dot product.
- ||A|| and ||B|| represent the vector magnitudes.

**Similarity Percentage**

\[
Similarity\ Percentage = Cosine\ Similarity \times 100
\]

## 📂 Project Structure

```text
plagiarism_detector/
│
├── app.py
├── requirements.txt
│
├── modules/
│   ├── __init__.py
│   ├── code_similarity.py
│   ├── highlighting.py
│   ├── report_generator.py
│   ├── similarity.py
│   ├── speech_to_text.py
│   ├── text_preprocessing.py
│   └── translation.py
│
├── templates/
│   ├── index.html
│   └── result.html
│
├── static/
│   ├── style.css
│   └── script.js
│
├── uploads/
│
└── reports/
```

## 🚀 Installation and Execution

### Prerequisites

- Python 3.9 or above
- pip package manager
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/plagiarism-detector.git
```

### Step 2: Navigate to the Project Directory

```bash
cd plagiarism-detector
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Application

```bash
python app.py
```

### Step 6: Open the Application

Visit the following address in your browser:

```text
http://127.0.0.1:5000/
```

### Step 7: Check Document Similarity

1. Select at least two documents.
2. Click on the Check Similarity button.
3. View the overall similarity percentage.
4. Examine the matching sentences.
5. Download the PDF report.

## 📊 Expected Output

The application displays:

- Overall document similarity percentage.
- Similarity visualization using a doughnut chart.
- Potentially matching sentences.
- Similarity-based suggestions.
- Downloadable PDF report.

## 🌍 Applications

- Academic document comparison.
- Assignment similarity checking.
- Research document comparison.
- Content originality analysis.
- Educational institutions.
- Document verification.

## 🔮 Future Enhancements

- Integration of advanced NLP models such as BERT for semantic similarity.
- Comparison against online sources and research databases.
- Support for additional document formats.
- Multilingual plagiarism detection.
- Improved sentence-level highlighting.
- Code plagiarism detection.
- Speech-to-text-based content comparison.
- Translation-based multilingual document comparison.
- Database integration for maintaining comparison history.

## ⚠️ Limitations

- The current application compares only the first two uploaded documents.
- Similarity detection is based on textual similarity, not proof of plagiarism.
- It does not currently search the internet or external academic databases.
- The current implementation uses TF-IDF and Cosine Similarity rather than BERT.
- Sentence matching is based on basic sentence splitting.

## 📌 Project Information

| Attribute | Description |
|---|---|
| Project Name | Plagiarism Detector |
| Domain | Natural Language Processing |
| Subdomain | Text Mining and Similarity Analysis |
| Programming Language | Python |
| Framework | Flask |
| Algorithm | TF-IDF and Cosine Similarity |
| Report Generation | ReportLab |

---
