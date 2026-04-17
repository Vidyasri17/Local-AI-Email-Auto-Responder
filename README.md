# Local AI Email Auto-Responder

This project deploys a fully local AI email auto-responder using n8n for orchestration and Ollama for hosting large language models.

## Setup Instructions

1. Start all services using Docker Compose:
```bash
docker-compose up -d --build
```

2. Wait a few moments for the model to be automatically pulled. If you ever need to manually pull the model, run:
```bash
docker exec -it ollama_responder ollama pull llama3:8b
```

3. Import `workflow.json` into n8n and configure the IMAP and SMTP credentials.
