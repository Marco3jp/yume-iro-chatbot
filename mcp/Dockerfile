FROM python:3.11-slim

RUN pip install --no-cache-dir uv

EXPOSE 8000

CMD ["uvx", "mcp-server-qdrant", "--transport", "sse"]
