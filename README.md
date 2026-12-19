# Image Captioning

A Gradio app that generates image captions with Salesforce's pretrained
BLIP image-captioning model.

## Setup

Create and activate a virtual environment in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Run

```powershell
python image_captioning_app.py
```

The first run downloads the model from Hugging Face. The app runs locally by
default.
