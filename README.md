# Urdu AI Text Detector

Detects AI-generated content in Urdu text. Each sentence is labelled as
human-written or AI-generated with a confidence score, and the tool shows
the AI percentage of the whole text.

## Project structure
| Folder | Purpose |
|---|---|
| `data/raw/books/` | Source PDFs of Urdu books (not tracked in Git) |
| `data/raw/ai/` | AI-generated Urdu text (not tracked in Git) |
| `data/external/` | Public reference datasets (not tracked in Git) |
| `data/processed/` | Cleaned dataset files (not tracked in Git) |
| `data/metadata/` | Source details: `books.csv`, `topics.csv` |
| `dataset_tools/` | Scripts to build the dataset |
| `notebooks/` | Experiments and analysis |
| `training/` | Model training scripts |
| `models/` | Trained model files (not tracked in Git) |
| `backend/` | FastAPI server |
| `frontend/` | React web app |
| `docs/` | Documentation |

## Guidelines
- Source PDFs, datasets and model files are not stored in Git.
- Every source book must have an entry in `data/metadata/books.csv`.
- API keys go in a `.env` file, never in code.