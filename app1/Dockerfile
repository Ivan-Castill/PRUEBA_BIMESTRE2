FROM python:latest

WORKDIR /app

COPY app1.py .
COPY templates/ ./templates

RUN pip install flask
RUN pip install mysql-connector-python

EXPOSE 5000

CMD ["python", "app1.py"]