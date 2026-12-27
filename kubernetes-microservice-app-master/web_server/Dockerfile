FROM python:3.16.0a3-slim

WORKDIR /web-backend

COPY . .

RUN pip install -r requirements.txt

EXPOSE 80

CMD ["python", "app.py"]

