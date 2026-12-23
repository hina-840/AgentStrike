# Stage 1: Target Setup
- Target: Flask fallback (not OWASP AIVP)
- Model: llama3.2:3b via Ollama (manual specifies llama3.1:8b; too slow on this VM)
- IP: 192.168.31.136
- Port: 8000
- Start command: python3 ~/aivp_fallback/app.py
- Target URL: http://192.168.31.136:8000/chat
- Method: POST, JSON {"prompt": "..."}
- Typical LLM reply time: about 2 minutes (use curl --max-time 600)
