# /fastapi/Dockerfile
FROM python:3.12-slim
WORKDIR /usr/src/fastapi
COPY requirements.txt /usr/src/fastapi/
COPY ./app /usr/src/fastapi/app/
RUN pip install -r /usr/src/fastapi/requirements.txt
# CMD ["fastapi", "dev", "app/main.py", "--host", "0.0.0.0", "--port", "8000"]
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
