# EduTube Summarizer — Project Documentation & Flow

This document provides a comprehensive overview of the EduTube Summarizer project, including flowcharts, database logic cycles, and reading material for your DBMS academic project submission.

## 1. Overall System Flow (Application Cycle)

This flowchart illustrates how data moves through the application, from the user interface to the backend processing and database storage.

```mermaid
flowchart TD
    A[User] -->|Accesses Website| B(Login / Signup Page)
    B -->|Authenticates| C{Flask Backend\nSession Management}
    C -->|Invalid| B
    C -->|Valid| D[Dashboard Workspace]
    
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

## 2. Database Logic Cycle

The project demonstrates core Relational Database Management System (RDBMS) concepts, primarily focusing on Entity-Relationship mapping, referential integrity, and CRUD (Create, Read, Update, Delete) operations.

```mermaid
erDiagram
    USER ||--o{ SUMMARY : "has many (One-to-Many)"
    USER {
        int id PK "Auto-incrementing Primary Key"
        string username "Unique, Not Null"
        string password_hash "Not Null, securely hashed"
    }
    SUMMARY {
        int id PK "Auto-incrementing Primary Key"
        int user_id FK "Foreign Key to User.id"
        text original_text "The input text"
        text summary_text "Plain text structured notes"
        datetime created_at "Default UTC timestamp"
    }
```

### Database Operations Lifecycle:

1.  **Registration (INSERT):**
    When a new user signs up, the application performs an `INSERT INTO user (username, password_hash) VALUES (...)`. A uniqueness constraint ensures no duplicate usernames.
2.  **Authentication (SELECT):**
    On login, a `SELECT * FROM user WHERE username = ?` is executed. The password hash is verified before granting a session.
3.  **Data Creation (INSERT with Foreign Key):**
    When a summary is generated, an `INSERT INTO summary (user_id, original_text, summary_text) VALUES (...)` is performed. The `user_id` enforces **Referential Integrity**, ensuring every note belongs to a valid user.
4.  **Data Retrieval (SELECT with ORDER BY):**
    To populate the sidebar history, the app runs `SELECT * FROM summary WHERE user_id = ? ORDER BY created_at DESC`.
5.  **Data Filtering (SQL LIKE):**
    When the user searches their notes, the app uses the `LIKE` operator: `SELECT * FROM summary WHERE user_id = ? AND summary_text LIKE '%keyword%'`.
6.  **Data Deletion (DELETE with CASCADE):**
    Users can delete individual notes (`DELETE FROM summary WHERE id = ?`). Furthermore, if a `User` is deleted, SQLAlchemy's `cascade='all, delete-orphan'` automatically removes all associated `Summary` records, preventing orphaned data.

## 3. Reading Material: Key Concepts

### Extractive Text Summarization
The core engine relies on **Extractive Summarization**. Unlike generative AI (which writes new sentences), our algorithm identifies and extracts the most important existing sentences from the text.
- **Stopword Filtering:** Common words (like "the", "and", "is") are removed because they lack semantic value.
- **Word-Frequency Scoring:** Words that appear frequently (after stopword removal) indicate the main topics of the text. Sentences containing many high-frequency words receive a higher score.
- **Clustering:** By identifying the "dominant keyword" in a high-scoring sentence, the algorithm groups related sentences into thematic sections.

### Relational Database Management Systems (RDBMS)
- **Primary Keys (PK):** Unique identifiers for each record (e.g., `id` in both tables).
- **Foreign Keys (FK):** A column in one table that links to the primary key of another. `user_id` in the `Summary` table is a foreign key pointing to the `User` table.
- **One-to-Many Relationship:** The fundamental relationship where one entity (User) can be associated with multiple entities (Summaries), but each Summary belongs to exactly one User.
- **Object-Relational Mapping (ORM):** We use Flask-SQLAlchemy, an ORM that allows us to interact with the SQL database using Python classes instead of writing raw SQL strings. This prevents SQL injection attacks and simplifies database management.

### Flask Web Framework
Flask is a lightweight Python web framework. It uses:
- **Routing:** Mapping URLs (like `/dashboard`) to Python functions.
- **Jinja2 Templating:** Dynamically generating HTML by injecting variables and using loops (e.g., looping over database results to render the history sidebar).
- **Session Management:** Storing user state (like `user_id`) in secure, signed browser cookies to keep users logged in.
