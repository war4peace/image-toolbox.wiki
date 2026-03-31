<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Remote Image Upscaling with RunPod</h1>
<p>This page covers running the batch image upscaler on a remote GPU pod via <a href="https://runpod.io/">RunPod</a>, using <code>remote-image-upscale.ps1</code>.</p>
<p>Remote upscaling is intended for users who do not have a capable local GPU. If you own an RTX 3090 or better, local upscaling will be faster and cheaper — see the <a href="#cost-comparison-local-vs-remote">cost comparison</a> section below.</p>
<hr>
<h2>How it works</h2>
<p><code>remote-image-upscale.ps1</code> automates the session workflow:</p>
<ol>
<li>Connects to your RunPod pod via SSH</li>
<li>Detects whether ComfyUI is already running, and starts it if not</li>
<li>Opens a local SSH tunnel (<code>localhost:8188 → pod:8188</code>)</li>
<li>Updates <code>config.json</code> to point at the tunnel</li>
<li>Runs <code>batch_upscale.py</code> in the same window (blocking)</li>
<li>Sends a Discord completion notification with cost and timing</li>
<li>Counts down 60 seconds, then stops the pod via the RunPod API</li>
<li>Restores <code>config.json</code> to local settings</li>
</ol>
<p>Your source images stay on your local machine (or NAS). They are uploaded to the remote pod one at a time, upscaled, and the result is downloaded back. The pod never stores your images permanently.</p>
<hr>
<h2>Cost comparison: local vs remote</h2>
<p>Based on measured results using the FP16 7B SeedVR2 model, upscaling 1600×1200px images to 2880×2160px:</p>

Images | Local RTX 3090 | Remote RTX 5090 | Remote cost
-- | -- | -- | --
10 | 5 min | 5 min | $0.08
100 | 47 min | 54 min | $0.80
1,000 | 7.8 h | 9.0 h | $8.03
10,000 | 78 h | 90 h | $80.35
30,000 | 235 h | 271 h | $241.04


<p><code>sdpa</code> (PyTorch SDPA) is the recommended attention mode. SageAttention 2 was tested on the RTX 5090 and offered similar performance. SageAttention 3 for Blackwell was not yet tested.</p>
<hr>
<h2>Troubleshooting</h2>
<p><strong>SeedVR2 fails to load (IMPORT FAILED)</strong>:<br>
Run the version fix and restart ComfyUI:</p>
<pre><code class="language-bash">pip install "transformers&lt;5.0" "diffusers==0.32.2"
</code></pre>
<p><strong>SSH connection refused</strong>:<br>
Verify the pod is running and your SSH public key is registered in RunPod Settings. If you added the key after creating the pod, use the RunPod web terminal to add it manually:</p>
<pre><code class="language-bash">echo "YOUR_PUBLIC_KEY" &gt;&gt; ~/.ssh/authorized_keys
</code></pre>
<p><strong>Pod stop failed</strong>:<br>
The RunPod REST API call failed. Stop the pod manually from the dashboard to avoid unexpected charges. Pod ID is shown in the session summary.</p>
<p><strong>Downloads timing out</strong>
Re-run the failed <code>pip install</code> command. Downloads resume from the point of failure for most packages. For <code>git clone</code>, delete the partial directory and clone again.</p>
<p><strong>ComfyUI not detected as running</strong>:<br>
The script checks <code>http://localhost:8188/system_stats</code> on the pod. If ComfyUI was started outside the venv, it may not be reachable. Stop it and let <code>remote-image-upscale.ps1</code> start it correctly.</p></body></html><!--EndFragment-->
</body>
</html># Remote Image Upscaling with RunPod

This page covers running the batch image upscaler on a remote GPU pod via [[RunPod](https://runpod.io/)](https://runpod.io), using `remote-image-upscale.ps1`.

Remote upscaling is intended for users who do not have a capable local GPU. If you own an RTX 3090 or better, local upscaling will be faster and cheaper — see the [[cost comparison](https://claude.ai/chat/19802ce5-ca78-402b-a416-43c57216bb04#cost-comparison-local-vs-remote)](#cost-comparison-local-vs-remote) section below.

---

## How it works

`remote-image-upscale.ps1` automates the session workflow:

1. Connects to your RunPod pod via SSH
2. Detects whether ComfyUI is already running, and starts it if not
3. Opens a local SSH tunnel (`localhost:8188 → pod:8188`)
4. Updates `config.json` to point at the tunnel
5. Runs `batch_upscale.py` in the same window (blocking)
6. Sends a Discord completion notification with cost and timing
7. Counts down 60 seconds, then stops the pod via the RunPod API
8. Restores `config.json` to local settings

Your source images stay on your local machine (or NAS). They are uploaded to the remote pod one at a time, upscaled, and the result is downloaded back. The pod never stores your images permanently.

---

## Cost comparison: local vs remote

Based on measured results using the FP16 7B SeedVR2 model, upscaling 1600×1200px images to 2880×2160px:

| Images | Local RTX 3090 | Remote RTX 5090 | Remote cost |
|-------:|---------------:|----------------:|------------:|
| 10 | 5 min | 5 min | $0.08 |
| 100 | 47 min | 54 min | $0.80 |
| 1,000 | 7.8 h | 9.0 h | $8.03 |
| 10,000 | 78 h | 90 h | $80.35 |
| 30,000 | 235 h | 271 h | $241.04 |

**Notes:**
- Local RTX 3090: 28.2 seconds per image (steady state, images on NAS over 10G LAN)
- Remote RTX 5090: 32.5 seconds per image (including ~10s network round-trip per image)
- Remote cost at $0.89/h for RTX 5090 on RunPod (price may vary)
- Local electricity cost excluded (negligible at typical residential rates)

**Conclusion:** A used RTX 3090 (currently ~$400-500) pays for itself after roughly 5,000–6,000 images compared to remote upscaling, and is faster in absolute terms. Remote upscaling makes sense for occasional use, medium one-off batches, or when local hardware is unavailable.

---

## Prerequisites

Complete these steps before running the script for the first time. You only need to do this once per pod — if you stop and restart the same pod with its volume intact, skip to [[Starting a session](https://claude.ai/chat/19802ce5-ca78-402b-a416-43c57216bb04#starting-a-session)](#starting-a-session).

### 1. RunPod account and API key

1. Create an account at [[runpod.io](https://runpod.io/)](https://runpod.io) and add funds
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
- **GPU:** RTX 5090 recommended ($0.89/h). A100 SXM is a good alternative ($1.49/h)
- **Container disk:** 30 GB
- **Volume disk:** 100 GB (mounted at `/workspace`) — models are stored here and persist between sessions
- **Expose ports:** leave defaults (SSH is sufficient, no need to expose port 8188)

Start the pod and note the **SSH host and port** from the Connect tab.

### 4. Install ComfyUI on the pod

SSH into the pod:

```powershell
ssh root@<host> -p <port> -i "$env:USERPROFILE\.ssh\id_ed25519_runpod"
```

Run the following commands inside the pod. Each step may take several minutes due to variable network speed — this is normal.

**Create a Python virtual environment on the volume disk** (persists between sessions):

```bash
python3 -m venv /workspace/venv
source /workspace/venv/bin/activate
```

**Download and install ComfyUI:**

```bash
cd /workspace
wget -q --show-progress https://github.com/comfyanonymous/ComfyUI/archive/refs/heads/master.zip -O ComfyUI.zip
unzip -q ComfyUI.zip
mv ComfyUI-master ComfyUI
cd ComfyUI
pip install -r requirements.txt
```

> **Note:** This downloads approximately 800 MB of packages. Network speed varies significantly between pods — if a download stalls or times out, simply re-run the `pip install` command.

**Fix required package versions** (mandatory — without this, SeedVR2 will not load):

```bash
pip install "transformers<5.0" "diffusers==0.32.2"
```

**Install the SeedVR2 ComfyUI node:**

```bash
cd /workspace/ComfyUI/custom_nodes
git clone https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler.git
pip install -r ComfyUI-SeedVR2_VideoUpscaler/requirements.txt
```

**Fix package versions again** (SeedVR2 requirements may upgrade them):

```bash
pip install "transformers<5.0" "diffusers==0.32.2"
```

**Create the model directory on the volume disk:**

```bash
mkdir -p /workspace/models/SEEDVR2
```

**Create the ComfyUI model paths configuration:**

```bash
cat > /workspace/ComfyUI/extra_model_paths.yaml << 'EOF'
seedvr2:
    base_path: /workspace/
    checkpoints: models/checkpoints/
    seedvr2: models/SEEDVR2/
EOF
```

**Start ComfyUI to verify everything works:**

```bash
cd /workspace/ComfyUI
source /workspace/venv/bin/activate
python main.py --listen 0.0.0.0 --port 8188 --extra-model-paths-config /workspace/ComfyUI/extra_model_paths.yaml
```

You should see `Import times for custom nodes: 0.9 seconds: ...ComfyUI-SeedVR2_VideoUpscaler` with no `IMPORT FAILED` message.

**Download the SeedVR2 models** (one-time, ~16.5 GB total, stored on the volume):

While ComfyUI is running, open an SSH tunnel from your Windows machine:

```powershell
ssh root@<host> -p <port> -i "$env:USERPROFILE\.ssh\id_ed25519_runpod" -L 8188:localhost:8188 -N
```

Open `http://127.0.0.1:8188` in your browser, load the workflow from `workflows\seedvr2_upscale_workflow.json`, upload any small image, and click Queue. ComfyUI will automatically download the models on first run. Wait for the download to complete and the image to be upscaled successfully.

Once confirmed working, stop ComfyUI with Ctrl+C and close the SSH tunnel. Installation is complete.

---

## Starting a session

From your local machine, run:

```powershell
powershell -ExecutionPolicy Bypass -File remote-image-upscale.ps1 "X:\Source\Path" "X:\Output\Path"
```

**On first run**, the script will prompt for:
- RunPod Pod ID (from the dashboard)
- RunPod API key
- SSH host and port
- SSH key path (default: `C:\Users\<you>\.ssh\id_ed25519_runpod`)

These are saved to `config.json` under the `runpod` section for future runs.

**On subsequent runs**, the script uses the saved values and only prompts for the hourly rate (with a 15-second timer that auto-accepts the last used value).

---

## Session flow

```
remote-image-upscale.ps1
├── Verifies SSH connectivity
├── Prompts for hourly rate (15s timer, auto-accepts last value)
├── Detects whether ComfyUI is already running on the pod
│   └── Starts it if not, waits up to 30 seconds
├── Opens SSH tunnel (localhost:8188)
├── Updates config.json: comfyui.url = http://127.0.0.1:8188
├── Runs batch_upscale.py (blocking)
│   └── Full source scan, eligibility cache, upscaling, rescan
├── Sends Discord notification with:
│   └── Duration, images processed, avg time/image, cost, pod ID
├── 60-second countdown (press Escape to cancel pod stop)
├── Stops pod via RunPod REST API
└── Restores config.json: comfyui.url = http://127.0.0.1:8000
```

---

## Resuming an interrupted session

If the session was interrupted (network drop, manual quit, etc.):

1. Verify the pod is still running in the RunPod dashboard
2. Re-run `remote-image-upscale.ps1` with the same source and output paths
3. The eligibility cache will pick up where the previous session left off — already upscaled images are skipped automatically

---

## GPU performance reference

All measurements use the FP16 7B SeedVR2 model, `sdpa` attention mode, batch size 5, upscaling 1600×1200px → 2880×2160px. Remote times include network round-trip overhead.

| GPU | Location | Seconds/image | Notes |
|-----|----------|:-------------:|-------|
| RTX 3090 24GB | Local | 28.2s | Images on NAS over 10G LAN |
| RTX 5090 32GB | RunPod | 32.5s | Includes ~10s upload/download per image |
| RTX 5090 32GB | RunPod | 21.7s | GPU time only (no network) |

`sdpa` (PyTorch SDPA) is the recommended attention mode. SageAttention 2 was tested on the RTX 5090 and was slower (24.4s). SageAttention 3 for Blackwell is not yet available as a standalone package.

---

## Troubleshooting

**SeedVR2 fails to load (IMPORT FAILED)**
Run the version fix and restart ComfyUI:
```bash
pip install "transformers<5.0" "diffusers==0.32.2"
```

**SSH connection refused**
Verify the pod is running and your SSH public key is registered in RunPod Settings. If you added the key after creating the pod, use the RunPod web terminal to add it manually:
```bash
echo "YOUR_PUBLIC_KEY" >> ~/.ssh/authorized_keys
```

**Pod stop failed**
The RunPod REST API call failed. Stop the pod manually from the dashboard to avoid unexpected charges. Pod ID is shown in the session summary.

**Downloads timing out**
Re-run the failed `pip install` command. Downloads resume from the point of failure for most packages. For `git clone`, delete the partial directory and clone again.

**ComfyUI not detected as running**
The script checks `http://localhost:8188/system_stats` on the pod. If ComfyUI was started outside the venv, it may not be reachable. Stop it and let `remote-image-upscale.ps1` start it correctly.