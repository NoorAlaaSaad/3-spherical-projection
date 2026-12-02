# Spherical Projection of LiDAR Point Clouds

Projects a 3D LiDAR scan from the KITTI dataset onto a 2D image of size
**64 × 1024** (number of lasers × width), colored by distance using the HSV colormap.

The full task is in [`task.png`](task.png). The formulas and the sensor datasheet come
from the last slide of [`3D_Transformations.pdf`](3D_Transformations.pdf).

## Method

For every point `(x, y, z)`:

| Step | Formula |
|---|---|
| Distance | `r = sqrt(x² + y² + z²)` |
| Yaw (horizontal angle) | `yaw = arctan2(y, x)` |
| Pitch (vertical angle) | `pitch = arcsin(z / r)` |
| Normalized yaw | `yaw_norm = (yaw + π) / 2π` |
| Normalized pitch | `pitch_norm = (FOV_UP − pitch) / (FOV_UP + abs(FOV_DOWN))` |
| Pixel column | `u = W · yaw_norm` |
| Pixel row | `v = H · pitch_norm` |

Sensor values from the **Velodyne HDL-64E** datasheet:

| Parameter | Value |
|---|---|
| FOV_UP | +2° |
| FOV_DOWN | −24.8° |
| Number of lasers (image height) | 64 |
| Image width | 1024 |

Points outside the datasheet field of view (about 4% of points are above +2°) are
clipped to the image border.

## Project structure

```
├── spherical_projection.ipynb   # the solution
├── task.png                     # assignment description
├── 3D_Transformations.pdf       # lecture slides (formulas + datasheet)
└── data/                        # KITTI data (not in the repo, see below)
```

## Setup

1. Install the requirements:

   ```bash
   pip install numpy matplotlib jupyter
   ```

2. Download **Scene 5** (`2011_09_26_drive_0005`, synced + rectified data) from the
   [KITTI raw data page](https://www.cvlibs.net/datasets/kitti/raw_data.php) and unzip it:

   ```bash
   unzip 2011_09_26_drive_0005_sync.zip -d data/2011_09_26_drive_0005_sync
   ```

   The LiDAR scans should end up in:

   ```
   data/2011_09_26_drive_0005_sync/2011_09_26/2011_09_26_drive_0005_sync/velodyne_points/data/
   ```

## Run

```bash
jupyter notebook spherical_projection.ipynb
```

Run all cells. To view another scan, change this single line in the last section
and re-run the cell:

```python
FRAME = 0   # choose any frame: 0 - 153
```
