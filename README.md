# beta-check

Beta check for Fawkes goal 5 (#2354)

## Development

### Prerequisites

- Python 3.12+
- Docker
- kubectl

### Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run locally
uvicorn app.main:app --reload --port 8000

# Run tests
pytest tests/ -v

# Lint
black app/ tests/
flake8 app/ tests/
```

### API Documentation

Once running, visit:

- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## Deployment

This service is deployed via GitOps using ArgoCD. Push to main branch to trigger deployment.

```bash
# Check deployment status
argocd app get beta-check

# Manual sync
argocd app sync beta-check
```

## Monitoring

- Metrics: https://grafana.fawkes.idp/d/beta-check
- Logs: https://grafana.fawkes.idp/explore?ds=loki
- Traces: https://grafana.fawkes.idp/explore?ds=tempo

<!-- Rebuilt so the image is signed in the legacy cosign format that Kyverno 1.19 verifies. -->
