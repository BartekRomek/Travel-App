FROM python:3.10-slim

# Katalog roboczy w kontenerze
WORKDIR /app

# Kopiowanie listy bibliotek z głównego folderu
COPY requirements.txt .

# Instalacja bibliotek
RUN pip install --no-cache-dir -r requirements.txt
RUN pip install psycopg2-binary

# Kopia backendu
COPY backend/ ./backend/

# FastAPI
CMD ["uvicorn", "backend.main:app", "--host", "0.0.0.0", "--port", "8000"]