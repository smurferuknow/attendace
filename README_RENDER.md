# Deploying to Render (Backend)

This folder contains the production-ready Python backend.

## Instructions:

1. **ZIP the contents**: Compress all files and folders *inside* this `deploy_backend/` folder.
2. **Create a New Web Service on Render**:
   - Go to [Dashboard](https://dashboard.render.com/).
   - Click "New +" -> "Web Service".
   - Connect your GitHub (if you were using it) or use the **Blueprints** or **Manual Deployment** options.
   - Since you want a manual deployment, you can upload the ZIP if Render supports it (Note: Render typically pulls from GitHub/GitLab).
   - **Alternative (Manual)**: If Render doesn't support ZIP uploads directly in the UI, you can create a private GitHub repository, upload these files there, and then connect Render to it.

## Configuration on Render:

- **Runtime**: Python 3
- **Build Command**: `pip install -r requirements.txt`
- **Start Command**: `uvicorn main:app --host 0.0.0.0 --port 10000`
- **Port**: 10000 (Ensure this is set in Render's environment settings if needed)

## Important Note on Storage:
Render's filesystem is **ephemeral**. This means any students registered or attendance logged will be lost when the server restarts or redeploys.
To keep your data, you should:
1. Attach a **Render Disk** (Paid feature) to the `/student_data` directory.
2. Or use a real database (like PostgreSQL) instead of JSON files.

Currently, this is configured for demo purposes using the local JSON storage.
