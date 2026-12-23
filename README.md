# BlotQuant

A biologist photographs a protein test and must judge how dark each band is. BlotQuant measures the bands, so two people get the same number.

![A western blot image used as a sample](frontend/public/assets/sample-blot.png)

This test is called a western blot. A darker band means more protein.

## What it does

- Finds lanes and bands with OpenCV.
- Adds up the darkness of each band.
- Points out a band that could serve as a loading control. It does not correct the values with it.
- Checks focus, noise and resolution.
- Marks image areas that look copied or edited, using a ResNet-18 network and pixel checks.

## Run it

You need Python 3.11 and Node. On Windows PowerShell:

```powershell
git clone https://github.com/rajmodi262/BlotQuant-DLM.git
cd BlotQuant-DLM
pip install -r backend/requirements.txt
$env:BLOTQUANT_PORT = "8000"
python start.py
```

Open http://localhost:5174. **Crop the picture to the membrane before you upload it.** The first analysis downloads two public networks.

`START.bat` and Docker do not work yet: they start the server on port 8001, but the page asks port 8000.

## How it works inside

```mermaid
flowchart LR
  I["Blot picture"] --> Q["Quality check"] --> L["Find lanes and bands"] --> D["Measure darkness"] --> N["Compare with control lane"] --> R["Report"]
  I --> F["Edit check<br/>ResNet-18 and pixels"] --> R
```

## Limits

- **A mark is only a hint.** It does not prove that an image was changed. A person must look at the original.
- On a photo of a whole lab bench, bottles and handwriting are counted as bands. On a cropped blot nearly all bands are found.
- In a test, one copied band was never noticed (0 of 11). Only large copied areas were. The "periodic noise" warning appears for every picture.
- The quality network was trained on 16 generated pictures and has no test score. It does not react to blur.
- The shown error ranges and molecular weights are not reliable. The paper and report in this repository describe an older version.
- Results were not compared with a standard tool such as ImageJ.
- The download is over 100 MB, because it holds model weights and videos.

Built with Python, FastAPI, PyTorch, OpenCV and React.
