# COVID-19 Data Analysis Dashboard

A Python based web application developed for the CST1510 CW2 at Middlesex University Dubai.

The application allows registered users to explore, analyse and manage COVID-19 data through an interactive dashboard, plus ask an AI assistant questions about dataset summaries.

## Live Application

Local run instructions are in **Installation and Usage** below (no hosted deployment URL is currently published).

## Features

- COVID-19 data collection through an API into `DATA/raw.csv`.
- User registration and login.
- Secure password hashing using bcrypt.
- SQLite database storage.
- Data searching, sorting and filtering.
- Interactive charts and statistics.
- Adding, editing and deleting records.
- AI-assisted data summary chat (`pages/4_Ask_AI.py` and `app_model/ai.py`).
- 11 automated tests using pytest (`tests/test_project.py`).

## Data Source

Country-level COVID-19 dataset (`country`, `continent`, `cases`, `deaths`, `recovered`, `tests`, `population`, `active`) fetched by `fetch_data.py` into `DATA/raw.csv` and loaded into `DATA/app.db` by `load_data.py`.

## Technologies Used

- Python
- Streamlit
- Pandas
- SQLite
- bcrypt
- Requests
- OpenAI SDK (Groq-compatible)
- pytest

## Installation and Usage

Install the required libraries:

```bash
python3 -m pip install -r requirements.txt
