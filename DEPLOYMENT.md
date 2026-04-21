# Deployment Guide

This project is set up for a split deployment:

- `frontend/` -> Vercel
- `backend/` -> RunPod GPU container

## Frontend on Vercel

Create a Vercel project with the root directory set to `frontend`.

Set this environment variable in Vercel:

```bash
VITE_API_BASE_URL=https://your-backend-host.example.com
```

Build settings:

- Build command: `npm run build`
- Output directory: `dist`

## Backend on RunPod

Build the backend image from the repository root so Docker can copy the `backend/` folder into the image:

```bash
docker build -f backend/Dockerfile -t video-action-backend .
```

Push that image to a registry RunPod can access, then create a GPU pod using the image.

Set these environment variables on the backend:

```bash
CORS_ORIGINS=https://your-frontend-domain.vercel.app
HOST=0.0.0.0
PORT=5000
RELOAD=false
```

Expose port `5000` from the container.

## Notes

- The frontend automatically converts `VITE_API_BASE_URL` into the matching WebSocket URL for stream analysis.
- Local development still falls back to `http://localhost:5000` when `VITE_API_BASE_URL` is not set.
- The backend Docker image uses a PyTorch CUDA runtime base image so GPU inference can run on a compatible host.
