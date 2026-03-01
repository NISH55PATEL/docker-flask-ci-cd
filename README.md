# Docker Flask CI/CD Project

## Overview
This project demonstrates containerizing a Python Flask application and automating Docker image builds using GitHub Actions.

## Tech Stack
- Python
- Flask
- Docker
- GitHub Actions

## Project Structure
docker-flask-ci-cd/
│
├── app/
│   ├── app.py
│   └── requirements.txt
│
├── Dockerfile
├── .dockerignore
├── .gitignore
├── .github/workflows/ci.yml
└── README.md

## CI/CD Flow
Push to main → GitHub Actions builds Docker image automatically.

## Future Improvements
- Push image to Docker Hub
- Deploy to AWS ECS
- Add automated testing
