
uv venv -p 3.11

uv pip install -r requirements.txt

set PYTHONPATH=src

uv run python -m csv_profiler.cli profile data/sample.csv --out-dir outputs

set PYTHONPATH=src

uv run streamlit run app.py

