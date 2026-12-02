# Desktop integration

Windows is the development baseline. Reported prototypes include a FastAPI loopback service, React/Vite command center and separate Qt watch interface. Example development endpoints are 127.0.0.1:8765 and 127.0.0.1:5173; these are not public services.

## Interface goals

- Clear idle, listening, thinking, speaking and error states.
- Central assistant orb and accessible interruption controls.
- Model and background-job status.
- Memory, settings and authorized workflow controls.
- Watch-sized time, battery and heart-rate display; mock sensor values must be labeled.

Remote pairing requires authentication, encryption, firewall boundaries and authorization. Do not expose a development API merely by changing its bind address.

The portfolio contains no desktop executable or private application code. Clean Windows installation and integration tests remain release gates.
