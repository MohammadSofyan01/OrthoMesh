@"
# OrthoMesh

**3D Knee Bone Surface Reconstruction from Bi-Planar 2D X-Rays**

Final Year Project (BSCS, Institute of Management Sciences, Peshawar)  
**Team:** Mohammad Sofyan, Babar Naeem, Shayan Arif  
**Supervisor:** Dr. Basheer Hayat

## Overview
OrthoMesh converts bi-planar (Anteroposterior & Lateral) 2D knee X-rays into interactive 3D bone surface meshes for pre-operative surgical planning, reducing the radiation and cost barriers of full CT scans.

## FYP-1 Data Pipeline (Current Milestone)
Implemented in the Jupyter Notebook using a full-resolution clinical knee CT scan (`LTKN6063F_CT_intact`, 1,319 DICOM slices):
1. **DICOM Ingestion (`SimpleITK`):** Stacks all 1,319 slices into an uncompressed `.nii` volume preserving voxel spacing and Hounsfield Units.
2. **CT Visualization (`matplotlib`):** Renders Axial, Coronal, and Sagittal bone-window cross-sections (`demo_ct_views.png`).
3. **Bi-Planar X-Ray Synthesis (`DiffDRR`):** Generates paired AP ($0^\circ$) and Lateral ($90^\circ$) 2D X-rays using `torch.inference_mode()` (`test_AP_full.png`, `test_LAT_full.png`, `demo_diffdrr_xrays.png`).
4. **3D Surface Extraction (`scikit-image` Marching Cubes & `trimesh`):** Extracts the ground-truth 3D bone mesh (`HU = 250.0`, `step_size = 2`: 49.1M vertices / 97.3M faces) and a lightweight color-coded bone preview (`.glb` separating femur, tibia, and fibula).

## Tech Stack
* **Medical Imaging & Synthesis:** SimpleITK, DiffDRR, PyTorch
* **3D Mesh Processing:** scikit-image (Marching Cubes), trimesh
* **Backend & Frontend (FYP-2):** FastAPI, MONAI (3D U-Net), Three.js

## Outputs Included
* `demo_ct_views.png` — Axial, Coronal, and Sagittal CT slices
* `demo_diffdrr_xrays.png` — Synthesized AP & Lateral X-rays
* `demo_pipeline_summary.png` — Combined CT-to-DRR pipeline figure
* `test_AP_full.png` & `test_LAT_full.png` — Individual grayscale DRRs

## Running Locally
Raw CT datasets (`.zip`, `.nii`, `.dcm`) and large 3D meshes (`.obj`, `.glb`) are excluded via `.gitignore`. Place `LTKN6063F_CT_intact.zip` in the path specified in Cell 2 and run all cells sequentially.

```bash
pip install SimpleITK diffdrr scikit-image trimesh matplotlib torch