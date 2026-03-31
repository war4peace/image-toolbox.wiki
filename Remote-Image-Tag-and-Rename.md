# Remote Tag and Rename with RunPod
 
This page covers running the AI image tagger and renamer on a remote GPU pod via [RunPod](https://runpod.io), using `remote-tag-rename.ps1`.
 
Remote tagging is intended for users who do not have a local GPU capable of running `llava:34b` (requires ~20 GB VRAM). If you own an RTX 3090 or better, local tagging will be cheaper — see the [cost comparison](#cost-comparison-local-vs-remote) section below.
 
---
 
## How it works
 
`remote-tag-rename.ps1` automates the session workflow:
 
1. Connects to your RunPod pod via SSH
2. Detects whether Ollama is already running, and starts it if not
3. Verifies the required model is available on the pod
4. Opens a local SSH tunnel (`localhost:11434 → pod:11434`)
5. Updates `config.json` to point at the tunnel
6. Runs `tag_and_rename.py` in the same window (blocking)
7. Sends a Discord completion notification with cost and timing
8. Counts down 60 seconds, then stops the pod via the RunPod API
9. Restores `config.json` to local settings
 
Your source images stay on your local machine (or NAS). They are sent to the remote Ollama instance one at a time for analysis, and only the text description travels back. The pod never stores your images.
 
---
 
## Cost comparison: local vs remote
 
Based on measured results using `llava:34b`, analysing 2880×2160px images:
 
| Images | Local RTX 3090 | Remote RTX 5090 | Remote cost |
|-------:|---------------:|----------------:|------------:|
| 10 | 30 sec | 18 sec | $0.01 |
| 100 | 5 min | 3 min | $0.04 |
| 1,000 | 50 min | 30 min | $0.45 |
| 10,000 | 8.3 h | 5.0 h | $4.45 |
| 30,000 | 25 h | 14.8 h | $13.20 |
 
**Notes:**
- Local RTX 3090: 3 seconds per image (steady state)
- Remote RTX 5090: 1.77 seconds per image (EU datacenter, negligible network overhead)
- Remote cost at $0.89/h for RTX 5090 on RunPod (price may vary)
- Local electricity cost excluded (negligible at typical residential rates)
 
**Conclusion:** The remote RTX 5090 is actually 41% faster than a local RTX 3090 for this workload. Unlike image upscaling, tagging sends only small text responses back — network overhead is negligible. Remote tagging makes economic sense even for users who own a local RTX 3090, particularly for large batches or unattended overnight runs.
 
---
 
## Prerequisites
 
Complete these steps before running the script for the first time. You only need to do this once per pod — if you stop and restart the same pod with its volume intact, skip to [Starting a session](#starting-a-session).
 
### 1. RunPod account and API key
 
1. Create an account at [runpod.io](https://runpod.io) and add funds
2. Go to **Settings → API Keys** and create a new API key
3. Save the key — you will enter it into `config.json` on first run
 
### 2. SSH key
 
Generate a dedicated SSH key for RunPod (leave the passphrase empty for unattended use):
 
```powershell
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\id_ed25519_runpod"
```
 
Copy the public key:
 
```powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_runpod.pub"
```
 
Add it to RunPod: **Settings → SSH Public Keys → Add Key**
 
### 3. Create a pod
 
In the RunPod dashboard, create a new pod with these settings:
 
- **Template:** `runpod/pytorch:1.0.2-cu1281-torch280-ubuntu2404` (or search "Pytorch 2.8")
- **GPU:** RTX 5090 recommended ($0.89/h). RTX 4090 is a good alternative ($0.59/h)
- **Container disk:** 30 GB
- **Volume disk:** 50 GB minimum (mounted at `/workspace`) — the `llava:34b` model is ~20 GB and stored here
 
Start the pod and note the **SSH host and port** from the Connect tab.
 
> **Note:** If you already have a pod set up for image upscaling (`remote-image-upscale.ps1`), you can reuse the same pod for tagging. Both scripts share the same `runpod` section in `config.json`.
 
### 4. Install Ollama on the pod
 
SSH into the pod:
 
```powershell
ssh root@<host> -p <port> -i "$env:USERPROFILE\.ssh\id_ed25519_runpod"
```
 
**Install Ollama:**
 
```bash
curl -fsSL https://ollama.com/install.sh | sh
```
 
**Create the model directory on the volume disk:**
 
```bash
mkdir -p /workspace/ollama/models
```
 
**Start Ollama pointing at the volume model directory:**
 
```bash
OLLAMA_HOST=0.0.0.0:11434 OLLAMA_MODELS=/workspace/ollama/models ollama serve > /workspace/ollama.log 2>&1 &
sleep 5
```
 
**Pull the model** (~20 GB, stored on the volume disk):
 
```bash
OLLAMA_MODELS=/workspace/ollama/models ollama pull llava:34b
```
 
> **Note:** Download speed varies between pods. EU datacenter pods typically achieve 200-400 MB/s from HuggingFace, completing the download in under 2 minutes. US datacenter pods may be slower.
 
**Verify the model is available:**
 
```bash
ollama list
```
 
You should see `llava:34b` in the output. Installation is complete.
 
---
 
## Starting a session
 
From your local machine, run:
 
```powershell
powershell -ExecutionPolicy Bypass -File remote-tag-rename.ps1 "X:\Source\Path"
```
 
With force flags:
 
```powershell
# Tag all images regardless of resolution or prior tagging
powershell -ExecutionPolicy Bypass -File remote-tag-rename.ps1 "X:\Source\Path" -ftag
 
# Rename all images regardless of filename pattern
powershell -ExecutionPolicy Bypass -File remote-tag-rename.ps1 "X:\Source\Path" -frename
 
# Force both
powershell -ExecutionPolicy Bypass -File remote-tag-rename.ps1 "X:\Source\Path" -ftag -frename
```
 
**On first run**, the script will prompt for:
- RunPod Pod ID (from the dashboard)
- RunPod API key
- SSH host and port
- SSH key path (default: `C:\Users\<you>\.ssh\id_ed25519_runpod`)
 
These are saved to `config.json` under the `runpod` section and shared with `remote-image-upscale.ps1`.
 
**On subsequent runs**, the script uses the saved values and only prompts for the hourly rate (with a 15-second timer that auto-accepts the last used value).
 
---
 
## Force flags
 
By default, `tag_and_rename.py` only processes images that meet the resolution threshold and have not been previously tagged, and only renames files with camera-default names (`IMG_`, `DSC_`, etc.).
 
| Flag | Effect |
|------|--------|
| `-ftag` | Tag all images regardless of resolution or prior tagging |
| `-frename` | Rename all images regardless of filename pattern |
 
The flags can be used independently or combined.
 
---
 
## Session flow
 
```
remote-tag-rename.ps1
├── Verifies SSH connectivity and GPU
├── Prompts for hourly rate (15s timer, auto-accepts last value)
├── Detects whether Ollama is already running on the pod
│   └── Starts it if not, waits up to 30 seconds
├── Verifies the required model is available on the pod
├── Opens SSH tunnel (localhost:11434)
├── Updates config.json: ollama.url = http://127.0.0.1:11434
├── Runs tag_and_rename.py (blocking)
│   └── Scans images, tags with EXIF description, renames if applicable
├── Sends Discord notification with:
│   └── Duration, images processed, avg time/image, cost, pod ID
├── 60-second countdown (press Escape to cancel pod stop)
├── Stops pod via RunPod REST API
└── Restores config.json: ollama.url = original value
```
 
---
 
## Resuming an interrupted session
 
If the session was interrupted:
 
1. Verify the pod is still running in the RunPod dashboard
2. Re-run `remote-tag-rename.ps1` with the same source path
3. Already-tagged images are automatically skipped (unless `-ftag` is specified)
 
---
 
## GPU performance reference
 
All measurements use `llava:34b`, analysing 2880×2160px upscaled images.
 
| GPU | Location | Seconds/image | Notes |
|-----|----------|:-------------:|-------|
| RTX 3090 24GB | Local | 3.0s | Baseline |
| RTX 5090 32GB | RunPod EU | 1.77s | 41% faster than local |
 
EU datacenter pods show negligible network overhead for this workload — only small text responses are returned, not image data.
 
---
 
## Troubleshooting
 
**Ollama fails to start**
Check the log on the pod:
```bash
tail -30 /workspace/ollama.log
```
 
**Model not found on pod**
The model needs to be pulled with the correct `OLLAMA_MODELS` path:
```bash
OLLAMA_MODELS=/workspace/ollama/models ollama pull llava:34b
ollama list
```
 
**SSH connection refused**
Verify the pod is running and your SSH public key is registered in RunPod Settings. If you added the key after creating the pod, use the RunPod web terminal to add it manually:
```bash
echo "YOUR_PUBLIC_KEY" >> ~/.ssh/authorized_keys
```
 
**Timeout errors during tagging**
The default `ollama_timeout` in `config.json` is 120 seconds. If the model is slow to respond (e.g. on a lower-end GPU), increase this value.
 
**Pod stop failed**
The RunPod REST API call failed. Stop the pod manually from the dashboard to avoid unexpected charges. Pod ID is shown in the session summary.