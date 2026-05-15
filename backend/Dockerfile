FROM python:alpine
WORKDIR /app
#COPY backend/requirements.txt ./requirements.txt
COPY . .
RUN pip install -r ./requirements.txt
CMD ["python", "app.py"]