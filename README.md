# Urdu AI-Generated Text Detector (FYP)

Superior University Lahore, Faculty of CS&IT.
Team: Umair Tahir, Rana Ali Husnain, Ali Raza.

The tool checks Urdu text, labels each sentence as human-written or AI-generated,
and shows the AI percentage of the whole text.

## Folders
| Folder | What goes here |
|---|---|
| `data/raw/books/` | PDF files of Urdu books published before AI tools (NOT uploaded to GitHub) |
| `data/raw/ai/` | AI-generated Urdu text files (NOT uploaded to GitHub) |
| `data/external/` | Supporting public datasets: Zain Ali (UrduHMFND2024) and M4 Urdu (NOT uploaded to GitHub) |
| `data/processed/` | Cleaned CSV dataset files (NOT uploaded to GitHub) |
| `data/metadata/` | `books.csv` and `topics.csv`: details of every book and topic (uploaded) |
| `dataset_tools/` | Scripts that extract text, make chunks and build the dataset |
| `notebooks/` | Jupyter/Colab notebooks for exploring data and experiments |
| `training/` | Baseline and XLM-RoBERTa training scripts |
| `models/` | Trained model files (NOT uploaded to GitHub) |
| `backend/` | FastAPI server |
| `frontend/` | React web interface |
| `docs/` | Report and notes |

## Rules
- Book PDFs and dataset files stay out of GitHub (copyright). Share them through a private Google Drive folder.
- Every book used must have one row in `data/metadata/books.csv`.
- Never put API keys in code; keep them in a `.env` file.
