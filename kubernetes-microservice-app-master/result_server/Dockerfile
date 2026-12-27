FROM python:3.16.0a3-slim

WORKDIR /web-backend

COPY requirements.txt .
 
RUN pip install -r requirements.txt

COPY . .

EXPOSE 80

CMD ["python", "app.py"]

