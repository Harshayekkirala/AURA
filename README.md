# Course Agent - SCORM Course Generation System

An intelligent course generation system that creates SCORM-compatible courses from educational materials using LangChain, LangGraph, and PostgreSQL with PGVector.

## Features

- **Document Processing**: Extract and analyze content from PDF, DOCX, PPTX, and TXT files
- **Intelligent Syllabus Generation**: AI-powered syllabus creation with structured modules and lessons
- **Lesson Content Generation**: Automated lesson creation with slide-by-slide content
- **HTML to JSON Conversion**: Automatic conversion of generated HTML slides to structured JSON format for flexible rendering
- **Image Generation**: AI-powered image generation using DALL-E with cloud storage
- **Generation Tracking**: Complete tracking of course generation lifecycle with versioning support
- **Vector Search**: Semantic search using PGVector for intelligent content retrieval
- **REST API**: FastAPI-based API for all operations

### Documentation

- **[Image Generation Setup](docs/IMAGE_GENERATION_SETUP.md)**: Guide for setting up AI image generation with DALL-E and Cloudflare R2
- **[Code Generator Enhancement](docs/CODE_GENERATOR_ENHANCEMENT.md)**: Technical details of the 3-node code generator architecture
- **[Integration Guide](INTEGRATION_GUIDE.md)**: Complete API integration guide
- **[API Workflow](docs/API_WORKFLOW_GUIDE.md)**: Detailed API usage examples

## Technology Stack

- **Language**: Python
- **AI Framework**: LangChain & LangGraph
- **Database**: PostgreSQL with PGVector extension
- **Embedding Model**: Qwen/Qwen3-Embedding-0.6B (HuggingFace)
- **LLM Providers**: OpenAI and Google Gemini
- **Document Extraction**: MarkItDown library
- **API Framework**: FastAPI

## Database Schema

### Generation Tracking System

The system uses three interconnected tables to track the complete lifecycle of course generation:

#### 1. `generations` Table
Top-level container for each generation attempt.

```sql
CREATE TABLE generations (
    generation_id SERIAL PRIMARY KEY,
    course_id VARCHAR(255) NOT NULL,
    initial_prompt TEXT NOT NULL,
    approved_syllabus_version_id INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (approved_syllabus_version_id) 
        REFERENCES syllabus_versions(id) ON DELETE SET NULL
);
```

#### 2. `syllabus_versions` Table
Tracks every syllabus iteration with user feedback.

```sql
CREATE TABLE syllabus_versions (
    id SERIAL PRIMARY KEY,
    generation_id INTEGER NOT NULL,
    version_number INTEGER NOT NULL,
    user_feedback TEXT,
    syllabus_json JSONB,
    status VARCHAR(20) DEFAULT 'draft' CHECK (status IN ('draft', 'approved', 'rejected')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (generation_id) 
        REFERENCES generations(generation_id) ON DELETE CASCADE,
    UNIQUE (generation_id, version_number)
);
```

#### 3. `lessons` Table
Stores generated lesson content linked to syllabus versions.

```sql
CREATE TABLE lessons (
    id SERIAL PRIMARY KEY,
    syllabus_version_id INTEGER NOT NULL,
    lesson_uid TEXT NOT NULL,
    lesson_content_json JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (syllabus_version_id) 
        REFERENCES syllabus_versions(id) ON DELETE CASCADE,
    UNIQUE (syllabus_version_id, lesson_uid)
);
```

#### 4. `course_files` Table
Stores uploaded files with structured analysis.

```sql
CREATE TABLE course_files (
    id SERIAL PRIMARY KEY,
    course_id VARCHAR(255) NOT NULL,
    file_name VARCHAR(255) NOT NULL,
    file_path VARCHAR(500),
    file_size INTEGER,
    file_type VARCHAR(50),
    structured_analysis JSONB,
    extracted_text TEXT,
    metadata JSONB,
    upload_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_modified TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Generation Workflow

1. **Start Generation**: User calls `/generate/syllabus` → Creates new `generations` record
2. **Syllabus v1**: System creates `syllabus_versions` record with version_number=1 and status='draft'
3. **Feedback Loop**: User provides feedback → New version created with incremented version_number
4. **Approval**: User approves a version → Updates status to 'approved' and links to `generations.approved_syllabus_version_id`
5. **Lesson Generation**: For each lesson in approved syllabus:
   - Generate lesson content
   - Insert into `lessons` table with `lesson_uid` from syllabus
   - Update `syllabus_json` in `syllabus_versions` to include the database `lesson_id`

## Installation

### Prerequisites

- Python 3.8+
- PostgreSQL 12+ with PGVector extension
- OpenAI API Key or Google Gemini API Key

### Setup

1. **Clone the repository**:
```bash
git clone <repository-url>
cd courseagent
```

2. **Create virtual environment**:
```bash
python -m venv venv
venv\Scripts\activate  # Windows
```

3. **Install dependencies**:
```bash
pip install -r requirements.txt
```

4. **Configure environment variables**:
Create a `.env` file in the root directory:
```env
# Database Configuration
DB_HOST=localhost
DB_PORT=5432
DB_NAME=medimpactorag
DB_USER=postgres
DB_PASSWORD=your_password

# LLM Configuration
LLM_PROVIDER=openai  # or 'gemini'
OPENAI_API_KEY=your_openai_key
GOOGLE_API_KEY=your_gemini_key

# Optional
USE_GPU=false
DEFAULT_COLLECTION=documents
```

5. **Initialize database**:
The database tables will be created automatically on first run.

## API Usage

### Start the API Server

```bash
uvicorn src.api:app --reload
```

The API will be available at `http://localhost:8000`

### API Endpoints

#### Health Check
```bash
GET /health
```

#### Upload and Process File
```bash
POST /process/file
Content-Type: multipart/form-data

Parameters:
- file: File to upload
- course_id: Course identifier (required)
- collection: Collection name (default: "documents")
```

#### Generate File Analysis
```bash
POST /files/summary
Content-Type: multipart/form-data

Parameters:
- file: File to upload
- course_id: Course identifier (required)
- target_audience: Target audience (default: "Post graduates in Medical Science")
```

#### Generate Syllabus
```bash
POST /generate/syllabus
Content-Type: application/json

{
  "course_id": "course_001",
  "target_audience": "Post graduates in Medical Science",
  "quiz_params": {
    "want_quiz": true,
    "quizzes_per_module": 1,
    "assessment_needed": false,
    "assessment_types": ["Multiple Choice"]
  }
}

Response:
{
  "success": true,
  "course_id": "course_001",
  "syllabus": { ... },
  "generation_id": 1,
  "syllabus_version_id": 1,
  "processing_time": 45.2
}
```

#### Search Documents
```bash
POST /search
Content-Type: application/json

{
  "query": "What are the key concepts?",
  "num_results": 5,
  "collection": "documents",
  "use_advanced": true
}
```

### Interactive API Documentation

Visit `http://localhost:8000/docs` for interactive Swagger UI documentation.

## Project Structure

```
courseagent/
├── src/
│   ├── agents/                 # LangGraph agents
│   │   ├── syllabus_generator.py
│   │   ├── lesson_weaver.py
│   │   └── tools/             # Agent tools
│   ├── database/              # Database operations
│   │   ├── connection.py
│   │   ├── vector_store.py
│   │   ├── file_storage.py
│   │   └── generation_tracker.py
│   ├── extractors/            # Document extractors
│   │   ├── markitdown_extractor.py
│   │   ├── pdf_extractor.py
│   │   └── ...
│   ├── chunking/              # Text chunking
│   │   └── semantic_chunker.py
│   ├── embeddings/            # Embedding models
│   │   └── model.py
│   ├── retrieval/             # Retrieval logic
│   ├── services/              # Business logic
│   ├── api_utils/             # API models
│   ├── api.py                 # FastAPI application
│   └── rag_pipeline.py        # RAG pipeline
├── tests/                     # Test files (auto-deleted)
├── requirements.txt
└── README.md
```

## Knowledge Check System

The Knowledge Check system is a specialized component of the Lesson Weaver that creates interactive assessment slides to evaluate learner comprehension throughout lessons.

### Overview

Knowledge Checks are quiz-style slides inserted strategically within lessons to:
- Test understanding of concepts covered
- Reinforce key learning points
- Provide immediate feedback to learners
- Identify knowledge gaps for further review

### Architecture

The Knowledge Check system operates through a dedicated node (`KnowledgeCheckNode`) in the LangGraph workflow, working in coordination with the `ContentWriter` node.

#### Two-Stage Processing

**Stage 1: ContentWriter (Placeholder Creation)**
- When processing the lesson structure outline, `ContentWriter` encounters slides marked as `slide_type: "knowledge_check"`
- Instead of generating content immediately, it creates a **placeholder** object:
  ```python
  {
      "type": "placeholder",
      "slide_type": "knowledge_check",
      "slide_outline": { ... }  # Original outline data
  }
  ```
- This placeholder preserves the position and context for the knowledge check

**Stage 2: KnowledgeCheckNode (Content Generation)**
- Executes after `ContentWriter` completes all slides
- Scans through `detailed_slides` array looking for placeholders
- For each placeholder:
  - Extracts the slide outline and lesson context
  - Generates one or more question slides using LLM
  - Replaces the placeholder with actual knowledge check content
- Renumbers all slides sequentially to maintain proper order

### Knowledge Check Slide Structure

Each knowledge check slide follows this JSON format:

```json
{
  "slide_number": 5,
  "slide_index_in_lesson": 5,
  "slide_type": "knowledge_check",
  "title": "Let's Test Your Knowledge",
  "main_content": [
    {
      "type": "question_block",
      "question": "What is the primary function of mitochondria in a cell?",
      "options": [
        {
          "text": "Energy production through ATP synthesis",
          "is_correct": true
        },
        {
          "text": "Protein synthesis and folding",
          "is_correct": false
        },
        {
          "text": "DNA replication and storage",
          "is_correct": false
        },
        {
          "text": "Cell membrane formation",
          "is_correct": false
        }
      ],
      "explanation": "Mitochondria are the powerhouses of the cell, primarily responsible for producing ATP through cellular respiration, which provides energy for cellular processes."
    }
  ]
}
```

### Content Generation Process

The `KnowledgeCheckNode` uses an AI prompt that:

1. **Receives Context**:
   - Lesson name and objective
   - Target audience
   - Knowledge check topic from outline
   - Source content for factual accuracy

2. **Generates Questions**:
   - Creates clear, concise questions
   - Provides 3-4 multiple choice options
   - Marks exactly ONE option as correct (`is_correct: true`)
   - Includes explanatory feedback for the correct answer

3. **Ensures Quality**:
   - Questions are directly related to lesson content
   - Options are plausible distractors (not obviously wrong)
   - Explanations reinforce learning, not just state correctness
   - Can generate multiple slides for complex topics

### Implementation Details

#### Placeholder Detection

```python
for slide in current_slides:
    if slide.get("type") == "placeholder" and slide.get("slide_type") == "knowledge_check":
        # Generate knowledge check content
        generated_slides = self._generate_knowledge_checks(
            slide["slide_outline"],
            lesson_context,
            formatted_content
        )
```

#### Slide Renumbering

After replacing placeholders with actual content, all slides are renumbered:

```python
for idx, slide in enumerate(final_slides):
    slide["slide_number"] = idx + 1
    slide["slide_index_in_lesson"] = idx + 1
```

This ensures consistent numbering regardless of how many knowledge check slides were generated from a single placeholder.

### Integration with Lesson Flow

Knowledge checks are strategically placed by the `InstructionalDesigner` node based on:
- Natural breaks in content flow
- After covering significant concepts
- Module/section boundaries
- Before transitioning to new topics

### Benefits of the Two-Stage Approach

1. **Separation of Concerns**: Content writing and assessment creation are distinct processes
2. **Flexibility**: Can generate multiple questions from a single placeholder
3. **Context Awareness**: Has access to all previously generated slides for better question design
4. **Error Handling**: Failed knowledge check generation doesn't break the entire lesson
5. **Maintainability**: Specialized logic isolated in dedicated node

### Example Workflow

1. **InstructionalDesigner** creates outline with knowledge_check slide
2. **ContentWriter** sees knowledge_check type → Creates placeholder
3. **ContentWriter** continues processing remaining slides
4. **KnowledgeCheckNode** activates after all content is written
5. **KnowledgeCheckNode** generates actual question slide(s)
6. Final lesson has properly sequenced, numbered slides with assessments

### Error Handling

If knowledge check generation fails:
- The placeholder is skipped (removed from final output)
- A warning is logged
- Lesson generation continues with remaining slides
- No fallback/broken slides are inserted

This ensures robustness and prevents partial or malformed assessments from appearing in the final lesson.

## Development Rules

1. **Database**: Only PGVector is allowed for vector storage
2. **Language**: All code must be in Python
3. **AI Framework**: Only LangChain and LangGraph for agentic behaviors
4. **LLM Providers**: Only OpenAI and Gemini are permitted
5. **Documentation**: No extra documentation files except README.md and INTEGRATION_GUIDE.md
6. **Tests**: Test files must be in `tests/` directory and deleted after execution
7. **Code Quality**: All code must be modular and follow best practices
8. **No Duplication**: Reuse existing solutions instead of creating new ones

## Environment

- **Default Terminal**: PowerShell (Windows)
- **Virtual Environment**: Must activate venv before running commands
- **Shell Compatibility**: All commands must be PowerShell-compatible

## License

[Your License Here]

## Contributing

[Your Contributing Guidelines Here]
#   A U R A  
 