FROM python

RUN apt-get update && apt-get install -y --no-install-recommends git   && rm -rf /var/lib/apt/lists/*

RUN git clone https://github.com/mmenapace/SomeBankingApp /app

WORKDIR /app/backend

RUN git switch develop

RUN pip install -r requirements.txt

ENTRYPOINT ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

##NOTA --> Utilizzo di AI per la riga 3, ossia per i comandi di installazione di git. 
