FROM python:3.16.0a3-slim

WORKDIR web-backend

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

ENV MYSQL_DATABASE_HOST localhost
ENV MYSQL_PASSWORD admin
ENV MYSQL_DATABASE phonebook
ENV MYSQL_USER root

EXPOSE 80

CMD ["python", "app.py"]

