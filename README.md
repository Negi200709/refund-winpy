# Windows Python — In-store refund check

Checks the customer before a cash refund over a limit. This repo is the Windows Python version (Python).

Till staff capture a face and match it to the loyalty photo for refunds above the threshold.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Running it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

## Related

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Rough edges are mine; let me know and I'll patch them.
