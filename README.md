# Jargon Popup AI — Contextual Explanation Layer for Digital Content

## 1. Project Overview

**Jargon Popup AI** is an AI-powered browser extension that automatically detects difficult jargon, technical terms, abbreviations, and domain-specific language inside online content and turns them into interactive explanation cards.

The goal is simple:

> Help users understand complex content without leaving the page.

When a user reads an article, watches a YouTube video, studies a PDF, or goes through technical documentation, the system identifies hard terms and shows popup cards with simple explanations, examples, related concepts, and useful learning links.

This is not just a dictionary. It is a **context-aware understanding layer**.

---

## 2. Problem Statement

Modern digital content is filled with complex terminology.

Examples:

- AI papers use terms like `RAG`, `self-attention`, `embeddings`, `transformer architecture`.
- Finance content uses terms like `EBITDA`, `liquidity ratio`, `cost of capital`.
- Legal documents use terms like `indemnity`, `arbitration clause`, `force majeure`.
- Medical content uses terms like `hypertension`, `contraindication`, `pathophysiology`.
- Developer docs use terms like `hydration`, `middleware`, `static rendering`, `webhook`.

The problem is that users often pause, search the term separately, open multiple tabs, lose focus, and break their learning flow.

Current solutions are limited:

- Google search gives too much information.
- Dictionaries are not contextual.
- Chatbots require users to manually ask.
- Glossaries only work for predefined terms.
- YouTube/videos rarely explain technical vocabulary in real time.

---

## 3. Proposed Solution

Jargon Popup AI automatically understands which words or phrases are difficult and explains them directly inside the user’s current content.

### Example

Original text:

> The model uses Retrieval-Augmented Generation with a vector database and cross-attention mechanisms.

Detected jargon:

- Retrieval-Augmented Generation
- vector database
- cross-attention mechanisms

The browser extension highlights these terms.

When the user clicks on `Retrieval-Augmented Generation`, a popup card appears:

```text
Retrieval-Augmented Generation

Simple Meaning:
An AI technique where the model first searches external information before generating an answer.

Why it matters here:
It helps the system give more accurate and updated responses.

Example:
Like an open-book exam, where the AI checks notes before answering.

Related Concepts:
- Embeddings
- Vector search
- Semantic retrieval

Learn More:
- LangChain RAG docs
- Beginner video on RAG
- Research paper link
```

---

## 4. Core Product Idea

The product acts as a universal comprehension assistant.

It has three main jobs:

1. **Detect jargon automatically**
2. **Explain jargon contextually**
3. **Show explanations inside the user’s current experience**

The user should not need to copy-paste text into ChatGPT or Google.

The explanation appears exactly where the confusion happens.

---

## 5. Key Features

### 5.1 Automatic Jargon Detection

The ML layer scans the text and identifies words or phrases that may be difficult for the reader.

It can detect:

- Technical terms
- Acronyms
- Abbreviations
- Domain-specific vocabulary
- Rare words
- Complex phrases
- Concepts that need background knowledge

Example output:

```json
[
  {
    "term": "Retrieval-Augmented Generation",
    "difficulty_score": 0.94,
    "domain": "Artificial Intelligence"
  },
  {
    "term": "vector database",
    "difficulty_score": 0.87,
    "domain": "Software Engineering"
  }
]
```

---

### 5.2 Context-Aware Explanation Cards

The same term can mean different things in different contexts.

Example:

`token` in AI means a unit of text.

`token` in security means an authentication credential.

`token` in blockchain means a digital asset.

The system should understand the surrounding sentence before generating the explanation.

---

### 5.3 Popup Cards

Each detected term becomes clickable or hoverable.

Popup cards can include:

- Simple meaning
- Contextual explanation
- Example
- Analogy
- Related concepts
- Difficulty level
- External links
- “Explain simpler” button
- “Go deeper” button
- “Show example” button

---

### 5.4 YouTube and Video Support

For YouTube or any video platform, the system works through captions/transcripts.

Pipeline:

```text
Video Captions / Transcript
        ↓
Text Extraction
        ↓
Jargon Detection
        ↓
Timestamp Mapping
        ↓
Subtitle Highlight / Side Panel Card
```

Example:

At 04:31, a professor says:

> Transformer architectures rely heavily on self-attention.

The system detects:

- Transformer architectures
- self-attention

The extension can show these terms in a side panel or highlight them in the transcript.

When clicked, the user gets an explanation card.

---

### 5.5 Personalized Difficulty

Not every word is jargon for every user.

For example:

- `API` may be easy for a developer.
- `API` may be difficult for a biology student.

Future versions can personalize detection based on:

- User’s field
- Reading level
- Past clicks
- Preferred explanation depth
- Known/unknown concepts

---

## 6. Browser Extension MVP

The first version should be a browser extension because it is the most practical execution layer.

It can work on:

- Websites
- Blogs
- Documentation pages
- PDFs opened in browser
- YouTube transcripts
- Online courses
- Research papers
- News articles

---

## 7. Browser Extension Architecture

```text
Webpage / YouTube / PDF
        ↓
Content Script extracts visible text
        ↓
Backend API receives text
        ↓
ML model detects jargon
        ↓
LLM generates explanation cards
        ↓
Extension injects highlights into webpage
        ↓
User clicks term
        ↓
Popup card appears
```

---

## 8. Main Components

### 8.1 Content Script

Runs inside the webpage.

Responsibilities:

- Read page text
- Detect selected paragraphs
- Extract YouTube captions/transcripts
- Wrap detected terms in highlight spans
- Handle click/hover events
- Render popup cards

---

### 8.2 Background Script

Handles extension-level logic.

Responsibilities:

- Manage API calls
- Store user preferences
- Control extension activation
- Communicate between content script and backend

---

### 8.3 Backend API

Can be built using FastAPI or Node.js.

Responsibilities:

- Receive text from extension
- Run jargon detection
- Generate explanation content
- Return structured JSON
- Cache repeated terms
- Manage resource links

Example endpoint:

```http
POST /analyze
```

Request:

```json
{
  "text": "The system uses Retrieval-Augmented Generation with a vector database.",
  "user_level": "beginner",
  "domain": "AI"
}
```

Response:

```json
{
  "terms": [
    {
      "term": "Retrieval-Augmented Generation",
      "start_index": 16,
      "end_index": 47,
      "difficulty_score": 0.96,
      "explanation": {
        "simple": "An AI method where the model searches external information before answering.",
        "context": "Here, it means the system improves answers by retrieving relevant data first.",
        "example": "Like an open-book exam where the AI checks notes before responding.",
        "related_terms": ["embeddings", "vector search", "semantic retrieval"],
        "links": [
          {
            "title": "LangChain RAG Guide",
            "url": "https://python.langchain.com/docs/tutorials/rag/"
          }
        ]
      }
    }
  ]
}
```

---

### 8.4 ML Jargon Detection Layer

This is the main intelligence of the project.

Possible approaches:

#### Approach 1: LLM-based Detection

Use an LLM to identify hard terms directly.

Pros:

- Fast to build
- Context-aware
- Good for MVP

Cons:

- API cost
- May be slower
- Needs prompt tuning

---

#### Approach 2: Transformer Classifier

Train/fine-tune a model to classify whether a word or phrase is jargon.

Pros:

- More scalable
- More controllable
- Can become cheaper later

Cons:

- Needs dataset
- Needs model training
- More ML work

---

#### Approach 3: Hybrid System

Best long-term approach.

Use:

- Term frequency
- Domain vocabulary
- Named entity recognition
- Acronym detection
- User difficulty profile
- LLM validation

This gives better accuracy and reduces unnecessary highlights.

---

## 9. Frontend Popup Card Design

Basic card structure:

```text
┌────────────────────────────────────┐
│ Retrieval-Augmented Generation      │
│ AI / Machine Learning               │
├────────────────────────────────────┤
│ Simple Meaning                      │
│ AI searches external information    │
│ before generating an answer.        │
│                                    │
│ Example                             │
│ Like an open-book exam for AI.      │
│                                    │
│ Related                             │
│ Embeddings · Vector Search · RAG    │
│                                    │
│ [Explain Simpler] [Go Deeper]       │
└────────────────────────────────────┘
```

Design goals:

- Minimal
- Non-intrusive
- Fast
- Readable
- Works on any webpage
- Mobile responsive later

---

## 10. Browser Extension Execution Plan

### Phase 1: Basic Extension

Build a Chrome extension that:

- Runs on normal webpages
- Extracts paragraph text
- Sends text to backend
- Receives detected jargon
- Highlights those terms
- Shows popup explanation cards

Minimum working flow:

```text
User opens article
        ↓
Clicks extension button
        ↓
Extension scans page
        ↓
Hard terms are highlighted
        ↓
User clicks term
        ↓
Popup explanation appears
```

---

### Phase 2: YouTube Support

Add support for:

- YouTube transcript extraction
- Caption scanning
- Timestamp-based explanations
- Side panel glossary for video

Possible YouTube UI:

```text
Current Video Concepts

04:31 — Self-attention
05:12 — Transformer
07:45 — Positional Encoding
10:02 — Fine-tuning
```

Clicking a term opens the explanation card.

---

### Phase 3: PDF and Documentation Support

Add support for:

- Browser PDFs
- Research papers
- Technical documentation
- Academic notes

This can be useful for students, researchers, and developers.

---

### Phase 4: Personalization

Add user profiles:

```json
{
  "field": "Computer Science",
  "level": "beginner",
  "known_terms": ["API", "database", "frontend"],
  "preferred_style": "simple examples"
}
```

The system will avoid over-explaining known terms and focus only on genuinely difficult concepts.

---

## 11. Suggested Tech Stack

### Browser Extension

- JavaScript / TypeScript
- Chrome Extension Manifest V3
- React for popup/sidebar UI
- Tailwind CSS for styling

### Backend

- FastAPI or Node.js
- REST API
- PostgreSQL / SQLite for term cache
- Redis for faster repeated lookups

### AI / ML

- LLM API for explanation generation
- Small transformer model for jargon detection later
- Embeddings for related concept matching
- Vector database for saved explanations/resources

### Data Storage

- Term cache
- User preferences
- Domain-specific glossary
- Resource links
- Click history for personalization

---

## 12. Basic Folder Structure

```text
jargon-popup-ai/
│
├── extension/
│   ├── manifest.json
│   ├── content.js
│   ├── background.js
│   ├── popup.html
│   ├── popup.js
│   ├── styles.css
│   └── components/
│       ├── PopupCard.jsx
│       └── Sidebar.jsx
│
├── backend/
│   ├── main.py
│   ├── routes/
│   │   └── analyze.py
│   ├── services/
│   │   ├── jargon_detector.py
│   │   ├── explanation_generator.py
│   │   └── link_recommender.py
│   ├── database/
│   │   └── models.py
│   └── requirements.txt
│
├── ml/
│   ├── dataset/
│   ├── experiments/
│   └── model_training.ipynb
│
├── docs/
│   ├── architecture.md
│   ├── api.md
│   └── product-roadmap.md
│
└── README.md
```

---

## 13. Sample MVP API Logic

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class AnalyzeRequest(BaseModel):
    text: str
    user_level: str = "beginner"
    domain: str = "general"

@app.post("/analyze")
def analyze(data: AnalyzeRequest):
    terms = [
        {
            "term": "Retrieval-Augmented Generation",
            "difficulty_score": 0.96,
            "explanation": {
                "simple": "An AI method where the model searches external information before answering.",
                "example": "Like an open-book exam for AI.",
                "related_terms": ["embeddings", "vector search"]
            }
        }
    ]

    return {"terms": terms}
```

---

## 14. Sample Extension Highlighting Logic

```javascript
const textNodes = document.querySelectorAll("p, span, article");

const terms = [
  {
    term: "Retrieval-Augmented Generation",
    explanation: "An AI method where the model searches external info before answering."
  }
];

textNodes.forEach(node => {
  let html = node.innerHTML;

  terms.forEach(item => {
    const regex = new RegExp(`\\b${item.term}\\b`, "gi");
    html = html.replace(
      regex,
      `<span class="jargon-highlight" data-explanation="${item.explanation}">${item.term}</span>`
    );
  });

  node.innerHTML = html;
});
```

---

## 15. Use Cases

### Students

Understand textbooks, lecture notes, research papers, and YouTube lectures faster.

### Developers

Read documentation without constantly searching technical terms.

### Researchers

Understand unfamiliar domain-specific papers.

### Professionals

Read legal, finance, business, and technical documents with less friction.

### Content Platforms

Educational platforms can integrate this to improve course completion and comprehension.

---

## 16. Why This Is Valuable

This product reduces the gap between content availability and content understanding.

The internet already has information.

The real problem is comprehension.

Jargon Popup AI helps users stay in flow while learning.

Instead of opening 10 tabs to understand 5 terms, users get the explanation exactly where they need it.

---

## 17. What Makes It Different

| Existing Tool | Limitation |
|---|---|
| Google Search | Breaks reading flow |
| Dictionary | Not contextual |
| ChatGPT | User must manually ask |
| Glossary | Predefined terms only |
| YouTube captions | No concept explanation |

Jargon Popup AI is different because it is:

- Automatic
- Context-aware
- Interactive
- Personalized
- Works across content types
- Designed as an overlay layer, not a separate app

---

## 18. Team Requirements

This project needs people across product, AI, frontend, backend, and design.

### Frontend / Extension Developer

Responsibilities:

- Build Chrome extension
- Inject highlights into webpages
- Build popup cards and side panel
- Handle YouTube transcript UI

### Backend Developer

Responsibilities:

- Build API endpoints
- Manage request/response flow
- Store cached explanations
- Handle authentication and user settings later

### ML / AI Engineer

Responsibilities:

- Build jargon detection logic
- Design prompts or train classifier
- Improve accuracy
- Add personalization model

### UI/UX Designer

Responsibilities:

- Design popup cards
- Design browser extension popup
- Design side panel for videos
- Keep experience non-intrusive

### Product / Research Lead

Responsibilities:

- Define user personas
- Test with students and professionals
- Collect feedback
- Prioritize roadmap

---

## 19. Initial Milestones

### Milestone 1

Working browser extension for normal webpages.

### Milestone 2

Backend API detects jargon and returns explanation cards.

### Milestone 3

Clickable highlights and popup UI.

### Milestone 4

YouTube transcript support.

### Milestone 5

User difficulty personalization.

### Milestone 6

PDF/research paper support.

---

## 20. Future Layers Beyond Browser Extension

The browser extension is the best MVP layer, but the project can expand into other layers.

---

### 20.1 Browser Extension Layer

Most practical starting point.

Works on:

- YouTube
- Blogs
- PDFs in browser
- Documentation
- Online learning platforms
- News articles

This is the recommended first version.

---

### 20.2 OS-Level Overlay Layer

A desktop app that works across the entire operating system.

It could read visible screen text using OCR or accessibility APIs.

Works on:

- Zoom lectures
- VLC videos
- Desktop PDFs
- Local files
- IDEs
- Any app with visible text

Pipeline:

```text
Screen Capture / Accessibility API
        ↓
OCR or Text Extraction
        ↓
Jargon Detection
        ↓
Floating Popup Overlay
```

This is more powerful but harder because it needs permissions, OCR, screen capture, and native overlay rendering.

---

### 20.3 Video Platform Integration Layer

Direct integration with platforms like:

- YouTube
- Coursera
- Udemy
- Khan Academy
- LMS platforms

This gives the best user experience because the platform itself can provide transcripts, timestamps, and player controls.

But it requires partnerships or official APIs.

---

### 20.4 Document Reader Layer

A dedicated PDF/document reader where users upload files and get highlighted explanations.

Works for:

- Research papers
- Legal contracts
- Finance reports
- Medical reports
- Academic notes

This can become a standalone web app.

---

### 20.5 API Layer for Other Products

The jargon detection and explanation engine can be offered as an API.

Other platforms can use it to add explanation cards inside their own apps.

Example:

```http
POST /detect-jargon
POST /generate-explanation
POST /recommend-resources
```

This turns the project into infrastructure for comprehension.

---

## 21. Long-Term Vision

The long-term vision is to build a universal semantic understanding layer for digital content.

Not just a browser extension.

A layer that helps people understand anything they read, watch, or listen to.

In the future, this can become:

- AI learning companion
- Accessibility tool
- Research assistant
- Education platform plugin
- Video comprehension assistant
- Developer documentation helper
- Enterprise knowledge assistant

The mission:

> Make complex knowledge instantly understandable.

---

## 22. One-Line Pitch

**Jargon Popup AI is an AI-powered browser extension that automatically detects difficult terms in articles, videos, PDFs, and documentation, then explains them through contextual popup cards without making users leave the page.**

---

## 23. Short Pitch

People do not struggle because information is unavailable. They struggle because information is difficult to understand.

Jargon Popup AI solves this by acting as a real-time explanation layer over digital content.

It detects complex terms, highlights them, and gives users simple contextual explanations through popup cards.

The first version is a browser extension for websites and YouTube. Future versions can work at the OS layer, video platform layer, document reader layer, and API layer.

---

## 24. Final Goal

Build a product that makes learning feel frictionless.

No switching tabs.

No breaking focus.

No getting stuck on jargon.

Just click, understand, and continue.
