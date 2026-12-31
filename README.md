# StudyBuddy

StudyBuddy answers questions from your own class files. Upload PDFs or Word documents, ask questions in plain English, and turn the material into study notes or a practice test you can save as a PDF.

I built it solo, with a Flask API and a React and TypeScript frontend.

![StudyBuddy with two documents uploaded to a session](app.png)

## What it does

- **Chat with your files:** answers are based on the passages in your documents that best match the question.
- **Separate sessions:** keep each class or topic in its own session, with its own files and chat history.
- **Study notes:** turn a session's documents into short notes, exported as a PDF.
- **Practice tests:** generate practice questions from the same material, exported as a PDF.

## How it works

StudyBuddy uses retrieval-augmented generation (RAG):

```mermaid
flowchart LR
    A[PDF or Word file] --> B[Extract text]
    B --> C[Split into chunks]
    C --> D[OpenAI embeddings]
    D --> E[(FAISS index)]
    Q[Your question] --> E
    E --> F[Best matching chunks]
    F --> G[GPT-3.5]
    G --> H[Answer]
```

1. The backend pulls the text out of each file and splits it into chunks of about 1,000 characters. Chunks overlap by up to 200 characters so ideas aren't cut off.
2. Each chunk is embedded and stored in a FAISS index. Every session has its own index.
3. When you ask a question, the closest chunks are sent to the model along with it.

## Built with

| Part | Tools |
| --- | --- |
| Backend | Python, Flask |
| AI | LangChain, OpenAI API, FAISS |
| Files | PyPDF2, python-docx, FPDF |
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui |

## Run it yourself

You need Python 3, Node.js, and an [OpenAI API key](https://platform.openai.com/api-keys). OpenAI charges for API use.

**1. Start the backend**

```bash
git clone https://github.com/udivya1202/NotesApp.git
cd NotesApp/Backend
python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
echo "OPENAI_API_KEY=your-key-here" > .env
python server.py
```

The API runs at `http://localhost:8080`.

**2. Start the frontend** in a second terminal, from the `NotesApp` folder

```bash
cd Frontend/text-to-study-ai-main
npm install
npm run dev
```

Open `http://localhost:3000`.

## API

| Method | Route | What it does |
| --- | --- | --- |
| `POST` | `/sessions/create` | Create a session |
| `GET` | `/sessions/<user_id>` | List a user's sessions |
| `GET`, `PUT`, `DELETE` | `/sessions/<user_id>/<session_id>` | Get, rename, or delete a session |
| `POST` | `/upload` | Add PDF or DOCX files to a session |
| `POST` | `/chat` | Ask a question |
| `GET` | `/chat-history/<user_id>/<session_id>` | Get past questions and answers |
| `POST` | `/generate-notes` | Create study notes |
| `POST` | `/generate-practice-test` | Create a practice test |
| `GET` | `/download/<filename>` | Download a generated PDF |

## Limits

StudyBuddy is made to run on your own computer. It doesn't have user accounts, a SQL database, automated tests, or a Docker setup yet, and sessions are saved as local files, so it isn't ready to be hosted publicly.
