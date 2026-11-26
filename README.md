# Core Python Practice

A collection of Python programming exercises and notebooks covering core language concepts, NumPy, file handling, MySQL connectivity, and a data-analysis case study.

## Repository Structure

- `test*.py` — core Python practice programs.
- `myfiles/` — text-file handling exercises.
- `numpy/` — NumPy exercises and a case-study folder.
- `db01.py`–`db04.py` — MySQL connector practice.
- `Case studies/` — `Suicides_in_India.ipynb` and supporting documentation.

## Technologies

Python, NumPy, Jupyter Notebook, and MySQL Connector/Python.

## Getting Started

1. Install Python 3.
2. Install the libraries needed by the exercise you want to run.
3. For a basic program:

   ```bash
   python test01.py
   ```

4. For a NumPy exercise:

   ```bash
   python numpy/test01.py
   ```

5. Open `Case studies/Suicides_in_India.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.

## MySQL Connection Configuration

The database examples use environment variables rather than storing a password in the source file.

Set the following variables in your local environment before running a database example:

- `MYSQL_HOST` — database host (defaults to `localhost` in `db01.py`).
- `MYSQL_USER` — database username.
- `MYSQL_PASSWORD` — database password.

Never commit real passwords, API keys, or other credentials to Git. Keep local environment files excluded from version control.

Install the connector when required:

```bash
python -m pip install mysql-connector-python
```

## Learning Areas

Core Python syntax, file handling, NumPy, notebook-based analysis, and database connectivity.

## Author

**Sruthi Laya Perla**
