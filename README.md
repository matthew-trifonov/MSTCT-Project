# Video Action Analyzer

This project combines:

- a React + Vite frontend in `frontend/`
- a FastAPI backend in `backend/`
- a local ML inference pipeline using PyTorch and OpenCV

## Local development

Frontend:

```sh
cd frontend
npm install
npm run dev
```

Backend:

```sh
python backend/server.py
```

The frontend defaults to `http://localhost:5000` for API requests when `VITE_API_BASE_URL` is not set.

## Deployment

The recommended production setup is:

- `frontend/` on Vercel
- `backend/` on a GPU-capable container host such as RunPod

Deployment instructions live in [DEPLOYMENT.md](DEPLOYMENT.md).

## Model weights

https://drive.google.com/file/d/1dBiVs7q9fJRd7FIWCh7vs4x_5cEvASpB/view?usp=drive_link
