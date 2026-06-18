# 🔍 Deep Detective - Détecteur de Deepfakes & Désinformation

Extension navigateur + application web pour détecter les manipulations médiatiques.

## 🛠️ Stack

| Couche               | Technologies                |
| -------------------- | --------------------------- |
| **Backend**          | Flask, Celery, Python       |
| **Frontend**         | React, Tailwind CSS         |
| **Base de données**  | PostgreSQL                  |
| **Cache / Queue**    | Valkey (fork Redis)         |
| **IA**               | Replicate API, Hugging Face |
| **Conteneurisation** | Docker, Docker Compose      |

## 🚀 Installation

```bash
cd docker
docker-compose up -d
pip install -r backend/requirements.txt
python scripts/test_connection.py
```
