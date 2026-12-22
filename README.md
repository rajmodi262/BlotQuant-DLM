# BlotQuant

A biologist photographs a protein test and must judge how dark each band is. BlotQuant measures the bands, so two people get the same number.

![A western blot image used as a sample](frontend/public/assets/sample-blot.png)

This test is called a western blot. A darker band means more protein.

## What it does

- Finds lanes and bands with OpenCV.
- Adds up the darkness of each band.
- Compares bands with a control lane, to correct uneven loading.
- Checks focus, noise and resolution.
- Marks image areas that look copied or edited, using a ResNet-18 network and pixel checks.

## Run it

On Windows, open `START.bat`. On other systems:

```bash
git clone https://github.com/rajmodi262/BlotQuant-DLM.git
cd BlotQuant-DLM
docker compose up
```

## How it works inside

```mermaid
flowchart LR
  I["Blot picture"] --> Q["Quality check"] --> L["Find lanes and bands"] --> D["Measure darkness"] --> N["Compare with control lane"] --> R["Report"]
  I --> F["Edit check<br/>ResNet-18 and pixels"] --> R
```

## Limits

- **A mark is only a hint.** It does not prove that an image was changed. A person must look at the original.
- The network has no published test score yet.
- Results were not compared with a standard tool such as ImageJ.
- The download is over 100 MB, because it holds model weights and videos.

Built with Python, FastAPI, PyTorch, OpenCV and React.
