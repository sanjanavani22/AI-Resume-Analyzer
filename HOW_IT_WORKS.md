# How the AI Resume Analyzer Works

## Overview

This project uses **Natural Language Processing (NLP)** and **Machine Learning** to analyze resumes against job descriptions. It provides:
- **Overall Match Score**: How well the resume matches the job description
- **Skill Score**: Percentage of required skills found in the resume
- **Skill Gap Analysis**: Missing skills categorized by importance

---

## Architecture & Workflow

### 1. **Resume Upload & Parsing** (`parser_service.py`)

**What happens:**
- User uploads a PDF or DOCX resume file
- The system extracts raw text from the file
- Basic information is extracted:
  - Email addresses (using regex)
  - Phone numbers (using regex)
  - Technical skills (keyword matching against predefined list)

**Technologies:**
- `PyPDF2` for PDF parsing
- `python-docx` for Word document parsing

**Output:**
```json
{
  "name": null,
  "email": "john@example.com",
  "phone": "+1234567890",
  "skills": ["python", "sql", "aws"],
  "text": "Full resume text...",
  "filename": "resume.pdf"
}
```

---

### 2. **NLP Analysis** (`nlp_service.py`)

This is the **core analysis engine** that compares resume text with job description.

#### **Step 1: Skill Extraction using spaCy**

**Technology:** `spaCy` with `en_core_web_sm` model

**Process:**
- Parses both resume text and job description using spaCy NLP model
- Extracts skill candidates from:
  - **Noun chunks**: Multi-word phrases (e.g., "machine learning", "data science")
  - **Named entities**: Organizations, products, facilities
  - **Nouns/Proper nouns**: Individual technical terms

**Example:**
```
Resume text: "Experienced Python developer with AWS and Docker"
Extracted candidates: {"python", "developer", "aws", "docker", "experienced python developer"}
```

#### **Step 2: Semantic Similarity using Sentence Transformers**

**Technology:** `sentence-transformers` with `all-MiniLM-L6-v2` model

**Process:**
- Converts entire resume text and job description into **vector embeddings**
- These embeddings capture semantic meaning (not just keywords)
- Calculates **cosine similarity** between the two embeddings

**Why this matters:**
- Understands context and meaning, not just exact word matches
- Can identify related concepts even if different words are used
- Example: "ML" and "Machine Learning" are recognized as similar

#### **Step 3: Skill Matching**

**Process:**
- Compares extracted skill candidates from resume vs. job description
- Finds **matching skills**: Skills present in both
- Identifies **missing skills**: Skills in job description but not in resume

**Example:**
```
Resume skills: {"python", "sql", "aws", "docker"}
Job skills: {"python", "javascript", "kubernetes", "aws"}
Matching: {"python", "aws"}
Missing: {"javascript", "kubernetes"}
```

#### **Step 4: Score Calculation**

**Two scores are calculated:**

1. **Overall Score** (0-100%):
   - Based on **cosine similarity** of semantic embeddings
   - Measures how well the resume text semantically matches the job description
   - Formula: `cosine_similarity(resume_embedding, job_embedding) * 100`

2. **Skill Score** (0-100%):
   - Based on **exact skill matches**
   - Formula: `(matching_skills / total_job_skills) * 100`
   - Example: If job requires 10 skills and resume has 7, score = 70%

#### **Step 5: Skill Gap Categorization**

Missing skills are categorized into:
- **Critical** (top 3 missing skills)
- **Important** (next 3 missing skills)
- **Nice to Have** (remaining missing skills)

---

## Complete Analysis Flow

```
1. User uploads resume (PDF/DOCX)
   ↓
2. Parser extracts text and basic info
   ↓
3. Resume text stored in database
   ↓
4. User provides job title + job description
   ↓
5. NLP Service analyzes:
   ├─ Extract skills from resume (spaCy)
   ├─ Extract skills from job description (spaCy)
   ├─ Calculate semantic similarity (SentenceTransformers)
   ├─ Match skills (set intersection)
   ├─ Calculate scores
   └─ Categorize skill gaps
   ↓
6. Results stored in database
   ↓
7. User sees:
   - Overall Match Score
   - Skill Score
   - Matching Skills
   - Missing Skills (by category)
```

---

## Technologies Used

### **1. spaCy** (`en_core_web_sm`)
- **Purpose**: Natural Language Processing for skill extraction
- **What it does**: 
  - Tokenizes and parses text
  - Identifies parts of speech (nouns, verbs, etc.)
  - Extracts named entities (organizations, technologies)
  - Finds noun phrases (multi-word concepts)

### **2. Sentence Transformers** (`all-MiniLM-L6-v2`)
- **Purpose**: Convert text into numerical vectors (embeddings)
- **What it does**:
  - Creates 384-dimensional vectors representing text meaning
  - Enables semantic comparison (not just keyword matching)
  - Pre-trained on millions of text pairs

### **3. scikit-learn** (`cosine_similarity`)
- **Purpose**: Calculate similarity between embeddings
- **What it does**:
  - Measures angle between two vectors
  - Returns value between -1 and 1 (1 = identical, 0 = unrelated)

### **4. PyPDF2 & python-docx**
- **Purpose**: Extract text from resume files
- **What it does**: Reads PDF and Word documents to extract raw text

---

## Example Analysis

### Input:
**Resume Text:**
```
John Doe
Software Engineer with 5 years experience in Python, SQL, and AWS.
Worked on machine learning projects using TensorFlow.
```

**Job Description:**
```
We're looking for a Senior Python Developer with experience in:
- Python and JavaScript
- AWS and Docker
- Machine Learning frameworks (TensorFlow or PyTorch)
- Kubernetes for container orchestration
```

### Analysis Process:

1. **Skill Extraction:**
   - Resume: `{"python", "sql", "aws", "machine learning", "tensorflow", "software engineer"}`
   - Job: `{"python", "javascript", "aws", "docker", "machine learning", "tensorflow", "pytorch", "kubernetes"}`

2. **Matching Skills:** `{"python", "aws", "machine learning", "tensorflow"}`

3. **Missing Skills:** `{"javascript", "docker", "pytorch", "kubernetes"}`

4. **Scores:**
   - Skill Score: `4 matching / 8 required = 50%`
   - Overall Score: `~75%` (based on semantic similarity - resume mentions ML which is relevant)

5. **Gap Details:**
   - Critical: `["javascript", "docker", "kubernetes"]`
   - Important: `["pytorch"]`
   - Nice to Have: `[]`

---

## Key Features

### ✅ **Semantic Understanding**
- Not just keyword matching
- Understands context and meaning
- Recognizes synonyms and related concepts

### ✅ **Skill-Based Analysis**
- Extracts technical skills automatically
- Identifies missing skills
- Categorizes gaps by importance

### ✅ **Dual Scoring System**
- **Overall Score**: Semantic match (how well resume fits job)
- **Skill Score**: Exact skill match percentage

### ✅ **Actionable Insights**
- Shows what skills are missing
- Prioritizes gaps (critical vs. nice-to-have)
- Helps candidates improve their resumes

---

## Limitations & Future Improvements

### Current Limitations:
1. **Basic skill extraction**: Uses simple keyword matching and NLP patterns
2. **No experience level detection**: Doesn't analyze years of experience
3. **No education analysis**: Doesn't evaluate educational background
4. **Limited context**: Doesn't understand job seniority requirements

### Potential Enhancements:
1. **NER (Named Entity Recognition)**: Better extraction of technologies, companies, certifications
2. **Experience parsing**: Extract and compare years of experience
3. **Education matching**: Compare educational requirements
4. **Industry-specific models**: Train on domain-specific data
5. **Resume structure analysis**: Understand resume sections better

---

## Performance Considerations

- **Model Loading**: Models are cached using `@lru_cache` to avoid reloading
- **Processing Time**: 
  - Resume parsing: ~1-2 seconds
  - NLP analysis: ~2-5 seconds (depends on text length)
- **Memory**: Models loaded once and reused for all requests

---

## Summary

The AI Resume Analyzer uses a **hybrid approach**:
1. **Rule-based extraction** (spaCy NLP) for skills
2. **ML-based similarity** (Sentence Transformers) for overall match
3. **Set operations** for skill matching
4. **Scoring algorithms** to quantify match quality

This combination provides both **precise skill matching** and **semantic understanding** of how well a resume fits a job description.








