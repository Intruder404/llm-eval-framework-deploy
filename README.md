# LLM Eval Framework (Docker Deployment)

This branch contains everything you need to run the LLM Eval Framework effortlessly via Docker, without needing to download the source code!

## Quick Start Guide

### 1. Rename your Environment File
Rename the `.env.example` file to `.env`. 
Open the newly renamed `.env` file and configure it with your LLM's API keys and Base URL.

### 2. Start the Framework
Open your terminal in this folder and run:
```bash
docker-compose up -d
```
*Docker will automatically download the pre-built backend and frontend images from GitHub Container Registry and start them up.*

### 3. Add your Data
When the containers start up, Docker will automatically create three new folders in your directory: `input`, `output`, and `configs`. 
Simply drag-and-drop your `.csv` files into the `input` folder, and they will instantly become available in the web UI!

### 4. Access the UI
Open your web browser and go to:
[http://localhost:3000](http://localhost:3000)
