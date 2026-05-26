# EduTube Summarizer

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/framework-Flask-lightgrey.svg)](https://flask.palletsprojects.com/)
[![Database](https://img.shields.io/badge/database-SQLite-green.svg)](https://www.sqlite.org/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

An intelligent, extractive text-summarization web application built with **Flask** and **SQLite**. Designed specifically as a **Relational Database Management System (RDBMS) Academic Project**, **EduTube Summarizer** provides a split-screen dashboard where users can paste long educational texts (such as transcripts, articles, or chapters) and instantly generate structured, thematic study notes. It features secure authentication, keyword-based topic clustering, full-text pattern matching, and professional PDF exports.

---

## 📸 Interface Preview
- **Glassmorphism Dark Theme**: Modern dark workspace tailored for students.
- **Split-Screen Workspace**: Side-by-side view showing the original text on the left and structured notes (with highlights and stats) on the right.
- **Dynamic Sidebar**: Instantly displays past summary history with responsive keyword search and quick download/delete actions.

---

## 🚀 Key Features

*   **🔒 Secure Authentication & Session Management**
    *   Fully functional user signup and login routes protected by `werkzeug.security` (using secure PBKDF2 password hashing).
    *   Custom decorators (`@login_required`) to prevent unauthorized access to user dashboards.
*   **✍️ Extractive Text Summarization Engine**
    *   A pure Python natural language processing (NLP) workflow that runs instantly without resource-heavy machine learning models (no PyTorch/transformers needed).
    *   **Stopword Filtering**: Strips common words (like *the, is, and*) to isolate content-bearing nouns and verbs.
    *   **Frequency Analysis**: Scores sentences by normalizing word counts using Python's `collections.Counter` module.
    *   **Thematic Clustering**: Identifies the dominant keyword in high-scoring sentences to group key details into numbered, themed study sections.
*   **📂 Full CRUD History & RDBMS Architecture**
    *   Saves original text, plain-text summaries, timestamps, and ownership records to a relational SQLite database.
    *   Automatic session history reloading, sorted reverse-chronologically.
*   **🔍 SQL Pattern-Matching Search**
    *   Allows users to query past summaries using a search bar mapped directly to SQL `LIKE` wildcard operators via SQLAlchemy's `.contains()`.
*   **📄 ReportLab PDF Export**
    *   Generates a print-ready, professionally typeset PDF study sheet on-the-fly containing both original materials and structured notes, complete with timestamps and custom headers.

---

## 🛠️ Tech Stack

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Backend Framework** | [Flask](https://flask.palletsprojects.com/) | Lightweight Python micro-framework for routing and logic. |
| **Database** | [SQLite](https://www.sqlite.org/) | Single-file SQL relational database, ideal for lightweight, serverless deployment. |
| **Database ORM** | [Flask-SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/) | Object-Relational Mapper to bridge pythonic classes with SQL queries. |
| **PDF Engine** | [ReportLab](https://www.reportlab.com/) | Programmatic flowable document engine for dynamic PDF layout generation. |
| **Frontend Styling** | [Bootstrap 5](https://getbootstrap.com/) & Vanilla CSS | Modern, animated dark theme UI utilizing glassmorphism and custom animation effects. |
| **Icons & Typography** | Bootstrap Icons & Inter Google Font | Elegant icon integration and typography styles. |

---

## 📐 System Architecture & Database Design

### 1. Application Flow
This flowchart maps the user session flow from authentication to text summarization, database transactions, and file export:

```mermaid
flowchart TD
    A[User] -->|Accesses Website| B(Login / Signup Page)
    B -->|Authenticates| C{Flask Backend\nSession Management}
    C -->|Invalid Credentials| B
    C -->|Valid Credentials| D[Dashboard Workspace]
    
    D -->|Pastes Text & Clicks Generate| E(app.py : /summarize route)
    
    subgraph Summarization Engine [summarizer_logic.py]
        E --> F[clean_text]
        F --> G[tokenize_sentences]
        G --> H[get_word_frequencies\nFilter Stopwords]
        H --> I[score_sentences]
        I --> J[cluster_sentences_by_topic]
        J --> K[Format HTML Summary]
        J --> L[Format Plain Text Summary]
    end
    
    K --> M(Dashboard UI Update)
    L --> N[(SQLite Database\nSummary Table)]
    E -->|INSERT| N
    
    D -->|Searches Notes| O[Search Route with SQL LIKE]
    O --> N
    N -->|Returns Filtered Notes| D
    
    D -->|Clicks Download PDF| P(app.py : /download_pdf)
    N -->|Fetch Note by ID| P
    P --> Q[ReportLab Engine]
    Q -->|Returns PDF File| A
```

### 2. Relational Database Schema
The database configuration demonstrates standard **Entity-Relationship mapping** and rules of referential integrity using two primary tables:

```mermaid
erDiagram
    USER ||--o{ SUMMARY : "has many (One-to-Many)"
    USER {
        int id PK "Auto-increment Primary Key"
        string username "Unique, Not Null"
        string password_hash "Not Null, Securely Hashed"
    }
    SUMMARY {
        int id PK "Auto-increment Primary Key"
        int user_id FK "Foreign Key to User.id"
        text original_text "The input text"
        text summary_text "Plain text structured notes"
        datetime created_at "Default UTC timestamp"
    }
```

### 3. Core DBMS Concepts Demonstrated

*   **Primary Keys (PK):** Unique auto-incrementing integer identifiers for user profiles and summaries (`user.id` and `summary.id`).
*   **Foreign Keys (FK) & Referential Integrity:** The `summary.user_id` column acts as a foreign key pointing to `user.id`. The DBMS enforces that summaries cannot exist without belonging to a valid registered user profile.
*   **One-to-Many Relationship:** A classic structural schema where one `User` record maps to multiple `Summary` records, but each `Summary` resolves back to exactly one parent `User`.
*   **CASCADE Deletion:** If a user account is deleted, the cascade behavior (`cascade='all, delete-orphan'`) triggers an automatic clean up, running `DELETE FROM summary WHERE user_id = <id>` to prevent orphan rows.
*   **Transactional CRUD Queries:** 
    *   **CREATE**: Account registration (`INSERT INTO user...`) and saving notes (`INSERT INTO summary...`).
    *   **READ**: Fetching user specific notes in reverse order (`SELECT * FROM summary WHERE user_id = ? ORDER BY created_at DESC`).
    *   **UPDATE**: Handled seamlessly by SQLAlchemy context managers.
    *   **DELETE**: Clearing specific notes (`DELETE FROM summary WHERE id = ?`).
*   **Pattern-Matching Logic (SQL LIKE):** Filters summaries by searching text strings via custom queries (`SELECT * FROM summary WHERE user_id = ? AND summary_text LIKE '%keyword%'`).

---

## 📂 Project Structure

```text
edutube_DBMS/
├── edutube_summarizer/
│   ├── app.py                     # Main Flask Application (Routes, Database Models, Sessions)
│   ├── summarizer_logic.py         # Summarization Algorithm & ReportLab PDF Layout Engine
│   ├── generate_pdf_material.py    # Standalone script to compile academic reading materials
│   ├── requirements.txt           # Python dependencies
│   ├── edutube.db                 # SQLite Relational Database (Generated automatically on startup)
│   ├── templates/                 # Jinja2 HTML Templates
│   │   ├── base.html              # Global page wrapper with layout, JS/CSS bundles
│   │   ├── login.html             # Multi-mode Authentication Form (Login/Signup)
│   │   └── dashboard.html         # Main workspace (Sidebar, Editor, Summaries, PDF, Search)
│   └── venv/                      # Local Python Virtual Environment (Optional)
└── project_documentation.md       # Full documentation and markdown notes for DBMS submission
```

---

## ⚙️ Installation & Running Locally

Follow these steps to set up and run the project locally on your machine:

### Prerequisite
*   **Python 3.8 or higher** installed on your system.

### Step-by-Step Setup

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/your-username/edutube_DBMS.git
    cd edutube_DBMS/edutube_summarizer
    ```

2.  **Create and Activate a Virtual Environment**
    *   **On Windows (PowerShell/CMD):**
        ```powershell
        python -m venv venv
        .\venv\Scripts\activate
        ```
    *   **On macOS/Linux:**
        ```bash
        python3 -m venv venv
        source venv/bin/activate
        ```

3.  **Install Required Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the Flask Application**
    ```bash
    python app.py
    ```
    On execution, the application will:
    *   Automatically check and compile the relational tables inside the SQLite file `edutube.db` (if it does not exist yet).
    *   Start a local web server at `http://127.0.0.1:5000/`.

5.  **Access the App**
    Open your browser and navigate to `http://127.0.0.1:5000/`. Create an account on the signup panel, log in, and begin compiling notes!

---

## 🎓 Academic Submission Material
For project evaluations and submissions, a compiled PDF copy containing detailed reading materials, core RDBMS definitions, and system flow guides is available. 

If you want to recompile the academic guide directly, run:
```bash
python generate_pdf_material.py
```
This writes a publication-grade PDF file named `EduTube_Summarizer_Reading_Material.pdf` to your project folder.

---

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
