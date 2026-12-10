# 📚 NoteWise – Your Personal AI Notes Assistant

**Ask questions. Get answers. Learn smarter.**

NoteWise is an AI-powered PDF question-answering application that helps users understand and retrieve information from their study materials. Instead of manually searching through lengthy PDF documents, users can upload their notes and ask questions in natural language.

The application uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant content from uploaded documents and generate meaningful answers using AI, along with references to the original PDF pages.

## ✨ Features

- **PDF Upload:** Upload PDF documents containing notes or study materials.
- **AI-Powered Question Answering:** Ask questions about uploaded documents in natural language.
- **Context-Aware Responses:** Generates answers based on relevant information retrieved from the uploaded notes.
- **Source References:** Displays the PDF filename and page number used to generate answers.
- **Interactive Chat Interface:** Provides a simple interface for asking questions and viewing responses.
- **Document Retrieval:** Uses vector search to find relevant information from stored document content.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend user interface |
| Vite | Frontend development server |
| Python | Backend programming |
| FastAPI | Backend API |
| ChromaDB | Vector database |
| Groq API | AI-powered answer generation |
| PyPDF | PDF text extraction |
| HTML & CSS | Application structure and styling |

## 🧠 How It Works

NoteWise follows a Retrieval-Augmented Generation (RAG) approach.

1. **Upload:** The user uploads a PDF document.
2. **Extraction:** The backend extracts text from the PDF using PyPDF.
3. **Processing:** The extracted text is divided into smaller chunks.
4. **Storage:** Document chunks and their embeddings are stored in ChromaDB.
5. **Question:** The user enters a question through the React interface.
6. **Retrieval:** ChromaDB retrieves relevant document chunks.
7. **Generation:** The Groq API generates an answer using the retrieved context.
8. **Response:** The answer and relevant source references are displayed in the chat interface.

## 📂 Project Structure

```text
NoteWise/
│
├── backend/
│   ├── docs/
│   ├── venv/
│   ├── .env
│   ├── requirements.txt
│   ├── ingest.py
│   ├── test_search.py
│   └── main.py
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── ...
│   ├── package.json
│   └── vite.config.js
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.11 or 3.12
- Node.js and npm
- Git
- Groq API key

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/notewise.git
cd notewise
```

### 2. Backend Setup

Navigate to the backend folder:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

Install the required Python packages:

```bash
python -m pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend folder and add your Groq API key.

```env
GROQ_API_KEY=your_groq_api_key
```

Replace the placeholder with your actual API key. Never commit your `.env` file to GitHub.

### 4. Start the Backend Server

From the backend folder, run:

```bash
python -m uvicorn main:app --reload
```

The backend will run at:

```text
http://localhost:8000
```

FastAPI documentation:

```text
http://localhost:8000/docs
```

### 5. Frontend Setup

Open a new terminal and navigate to the frontend folder:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the application in your browser at:

```text
http://localhost:5173
```

## 🔐 Environment Variables

| Variable | Description |
|---|---|
| `GROQ_API_KEY` | API key used to access Groq AI services |

## 🚀 Future Enhancements

- Support for multiple PDF uploads.
- Display uploaded document names.
- Allow users to delete uploaded documents.
- Improve chat interface and user experience.
- Maintain conversation history.
- Support additional document formats.
- Add user authentication and personalized document libraries.

## 👩‍💻 Author

**Lakshmipriya K J**

B.Tech Computer Science and Engineering

## 📄 License

This project is developed for educational and learning purposes.
