# Local Setup

These instructions use the selected local backend and Firefox extension.

They are not instructions for a public deployment.

## 1. Create a Python environment

From the repository root, in Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

The requirements file does not yet pin the original training environment.
Serialized-model compatibility must be verified.

## 2. Prepare runtime artifacts

The repository root should contain:

```text
app1.py
background1.js
manifest.json
blocked.html
blocked.js
warning.html
warning.js
FINAL_HARD_RETRAINED_PHISHING_MODEL.pkl
top_1m_domains.pkl
```

Use the trusted original artifacts from E:\Project.

Do not replace the final model with an older model renamed to the expected
filename.

Verify the final model checksum:

```powershell
Get-FileHash -LiteralPath ".\FINAL_HARD_RETRAINED_PHISHING_MODEL.pkl" -Algorithm SHA256
```

Compare it with models/README.md.

## 3. Start the backend

Run from the repository root:

```powershell
.\.venv\Scripts\python.exe app1.py
```

The backend uses:

```text
http://127.0.0.1:5000
```

Review startup messages to confirm model loading succeeded.
A running Flask server does not by itself prove that the model loaded.

The current code enables Flask debug mode. Keep this setup local.

## 4. Check the prediction endpoint

In another PowerShell terminal:

```powershell
$body = @{
    url = "https://example.com"
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://127.0.0.1:5000/predict" `
    -Method Post `
    -ContentType "application/json" `
    -Body $body
```

The returned classification is a model/policy result, not proof that a
destination is safe.

The request may update the local blocklist if classified as dangerous.
Keep demonstration state separate from evaluation state.

## 5. Load the Firefox extension

1. Open Firefox.
2. Visit about:debugging#/runtime/this-firefox.
3. Select Load Temporary Add-on.
4. Choose manifest.json from the project folder.
5. Keep the local backend running.
6. Use a separate demonstration browser profile.

The supplied manifest uses a background-script configuration.
Do not claim Chromium support without a separate compatible manifest
and browser testing.

## 6. Verify browser behavior

Use controlled test inputs and inspect extension/backend logs.

Check:

- Prediction requests reach the backend.
- Warning and blocked pages display the intended URL.
- Proceed bypass applies to the intended destination.
- Cached domains follow the documented policy.
- Backend-unavailable behavior is visible and documented.
- Slow requests and navigation changes do not produce incorrect redirects.

The asynchronous navigation handler has not been established as a
guarantee that all destination contact is prevented before classification.

## 7. Notebook experiments

Start JupyterLab:

```powershell
.\.venv\Scripts\python.exe -m jupyterlab
```

Read notebooks/README.md before executing training cells.

The two included notebooks are historical alternative experiments.
They do not automatically reproduce the final deployed artifact.

## 8. Preserve the working environment

After a successful run, record the verified environment:

```powershell
.\.venv\Scripts\python.exe -m pip freeze > requirements-lock.txt
```

Review the lockfile before publishing. Remove private package URLs or
machine-specific references if present.

## Current verification status

Source files and notebook cells were inspected.

The model was not deserialized, notebooks were not retrained, and a complete
browser-to-backend workflow was not executed during preparation of these
instructions.
