FROM pytorch/pytorch:2.5.0-cuda11.8-cudnn9-runtime

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV PORT=5000
ENV RELOAD=false

COPY backend/requirements.deploy.txt /tmp/requirements.deploy.txt

RUN pip install --no-cache-dir -r /tmp/requirements.deploy.txt

COPY backend /app

EXPOSE 5000

CMD ["uvicorn", "server:app", "--host", "0.0.0.0", "--port", "5000"]
