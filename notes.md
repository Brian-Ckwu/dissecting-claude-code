## Intercept API Traffics with `mitmproxy`

### Data Persistence
Setup a reverse proxy to intercept API traffics and save the data to a file.
```bash
mitmdump \
    --listen-port 8000 \
    --mode reverse:https://api.anthropic.com \
    --set save_stream_file=./mitmdump_captures/test_persistence.mitm
```

Change the API endpoint to the reverse proxy.
```bash
export ANTHROPIC_BASE_URL="http://localhost:8000"
```

Open Claude Code as usual, then the API requests will be intercepted by the reverse proxy and saved to the file.