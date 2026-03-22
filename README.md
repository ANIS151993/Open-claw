# FitLife AI Models Server

Ollama-based AI model server for FitLife application.

## Models
- `llava:7b` - Vision model for food image analysis
- `phi3:mini` - Fast text model for quick responses
- `mistral:7b` - Text reasoning for diet plans

## Endpoints
- Ollama API: https://ollama.marcbd.site
- Health: https://ollama.marcbd.site/api/tags

## Deployment
```bash
cd /opt/ollama
docker compose up -d
```

## Management
```bash
# List models
docker exec -it ollama ollama list

# Pull new model
docker exec -it ollama ollama pull <model-name>

# View logs
docker compose logs -f ollama
```
