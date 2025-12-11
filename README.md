# 🏛️ Legal RAG System — CaseSumm Dataset

This repository contains notebooks and scripts for building a **Retrieval-Augmented Generation (RAG)** system using the **ChicagoHAI/CaseSumm** dataset.  
The project focuses on legal case opinions and summaries.

Large files such as datasets, embeddings, and FAISS indexes are **stored in Google Drive** and **not included in this repository**.

---

## 📁 Project Structure

legal_rag_casesumm/
├── notebooks/
│ ├── 01_dataset_exploration.ipynb
│ ├── 02_data_preprocessing.ipynb
│ ├── 03_chunking_generation.ipynb
│ └── 04_embedding_generation.ipynb
├── data/ # Stored in Google Drive, ignored in GitHub
├── requirements.txt
├── .gitignore
└── README.md


---

## 🚀 Workflow Phases (Completed)

### **Phase 1 — Dataset Exploration**
- Load CaseSumm dataset via HuggingFace `datasets` library  
- Split data into train/validation/test sets  
- Analyze opinion and syllabus lengths  
- Save raw data as JSON

### **Phase 2 — Data Preprocessing**
- Clean legal text (remove extra whitespace, newlines)  
- Normalize opinion, syllabus, and citation fields  
- Save cleaned dataset as JSON

### **Phase 3 — Chunking**
- Split long opinions into overlapping chunks  
- Keep chunk metadata (case ID, chunk ID, citation, syllabus)  
- Save chunked data as JSON

### **Phase 4 — Embedding Generation**
- Generate embeddings for each chunk using `sentence-transformers/all-mpnet-base-v2`  
- Normalize embeddings  
- Save embeddings as `.npy`  
- Save metadata as JSON

---

## 🛠️ Technologies Used

- Python  
- Google Colab + Google Drive  
- HuggingFace `datasets`  
- Sentence Transformers  
- FAISS (CPU) for vector indexing (Phase 5 upcoming)  
- NumPy / Pandas  
- Matplotlib / Seaborn  

---

## 🔧 Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/legal_rag_casesumm.git
cd legal_rag_casesumm

Install dependencies:

pip install -r requirements.txt

▶️ How to Run

Open the notebooks in order:

01_dataset_exploration.ipynb
02_data_preprocessing.ipynb
03_chunking_generation.ipynb
04_embedding_generation.ipynb

Each notebook is self-contained and runs independently.