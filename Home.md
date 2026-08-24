## Environment

* Ubuntu 18.04
* `touch` (GNU coreutils) 8.28
* CUDA Compilation Tools, Release 11.1
* `g++` 7.5.0

## Preparing Images for Training

### 1. Create an Image Directory

Create a directory named `my_images` and place the training images inside:

```bash
mkdir my_images
```

### 2. Resize Images to a Power-of-Two Resolution

Create a directory for the resized images:

```bash
mkdir my_images_resized
```

Run the resize script:

```bash
python resize_image.py
```

Alternatively, resize the images using Python:

```python
from PIL import Image
import os

src = "my_images"
dst = "my_images_resized"

os.makedirs(dst, exist_ok=True)

for f in os.listdir(src):
    if f.lower().endswith((".png", ".jpg", ".jpeg")):
        img = Image.open(os.path.join(src, f)).convert("RGB")
        img = img.resize((256, 256), Image.LANCZOS)

        base_name = os.path.splitext(f)[0]
        img.save(
            os.path.join(dst, base_name + ".jpg"),
            format="JPEG"
        )
```

Press `Ctrl+Z` to exit the Python interactive shell.

### 3. Convert the Dataset to ZIP Format

Convert the resized images into the dataset format required by StyleGAN3:

```bash
python dataset_tool.py \
    --source=my_images_resized \
    --dest=my_dataset.zip
```

### 4. Train the Model

#### Quick Training Test

Use the following command to verify that the training configuration works:

```bash
python train.py \
    --outdir=training-runs \
    --cfg=stylegan3-t \
    --data=my_dataset.zip \
    --gpus=1 \
    --batch=4 \
    --gamma=8.2 \
    --kimg=1 \
    --metrics=None
```

#### Full Training

For full training:

```bash
python train.py \
    --outdir=training-runs \
    --cfg=stylegan3-t \
    --data=my_dataset.zip \
    --gpus=1 \
    --batch=32 \
    --gamma=8.0 \
    --kimg=1000 \
    --snap=10 \
    --mirror=1 \
    --metrics=fid50k_full,is50k \
    --glr=0.0025 \
    --dlr=0.0020
```

### 5. Resolve GPU Memory or Process Issues

Clear the CUDA cache:

```python
import torch

torch.cuda.empty_cache()
```

Check running Python processes:

```bash
ps aux | grep python
```

Terminate a specific process:

```bash
kill -9 22636
```

Replace `22636` with the actual process ID (PID).

### 6. Resume Training from a Previous Checkpoint

To continue training from an existing checkpoint:

```bash
python train.py \
    --outdir=training-runs \
    --cfg=stylegan3-t \
    --data=my_dataset.zip \
    --gpus=1 \
    --batch=16 \
    --gamma=8.2 \
    --resume=training-runs/00016-stylegan3-t-my_dataset-gpus1-batch16-gamma8.2/network-snapshot-000280.pkl \
    --kimg=1000 \
    --metrics=None \
    --snap=1
```

### 7. Calculate Metrics

#### FID

Calculate the Fréchet Inception Distance (FID):

```bash
python calc_metrics.py \
    --network=training-runs/00016-stylegan3-t-my_dataset-gpus1-batch16-gamma8.2/network-snapshot-000280.pkl \
    --metrics=fid50k_full \
    --data=my_dataset.zip \
    --gpus=1
```

#### Inception Score

Calculate the Inception Score (IS):

```bash
python calc_metrics.py \
    --network=training-runs/00002-stylegan3-t-dataset_16-gpus1-batch32-gamma8/network-snapshot-000300.pkl \
    --metrics=is50k \
    --data=my_dataset.zip \
    --gpus=1
```

### 8. Generate Images

Generate images using a trained checkpoint:

```bash
python gen_images.py \
    --network=training-runs/00016-stylegan3-t-my_dataset-gpus1-batch16-gamma8.2/network-snapshot-000280.pkl \
    --seeds=0-1000 \
    --outdir=out
```

The generated images will be saved in the `out` directory.

### 9. Generate a Video

Generate an interpolation video using a trained checkpoint:

```bash
python gen_video.py \
    --output=lerp.mp4 \
    --trunc=1 \
    --seeds=0-31 \
    --grid=4x2 \
    --network=training-runs/00016-stylegan3-t-my_dataset-gpus1-batch16-gamma8.2/network-snapshot-000280.pkl
```

The output video will be saved as `lerp.mp4`.
