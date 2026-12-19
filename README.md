# Clinical Data for Scientific Computing
## Application in Neurosurgery

**Master 2 – Mathematics and Applications**  
**Scientific Computing for Health (SNS)**  
Université de Rennes – Academic Year 2026–2027

**Student:** Beining SAN  
**Teacher:** Stéphane URCUN

[Download the complete project (243 MB)](https://github.com/BeiningSAN/TP1_Biomechanics/releases/download/V1.0/TP_SAN.zip) · [View Release V1.0](https://github.com/BeiningSAN/TP1_Biomechanics/releases/tag/V1.0)

---

## 1. Introduction

This project was carried out as part of the Biomechanics course
in the second year of my Master's degree.

The objective of this practical work is to learn how to preprocess
brain MRI images using different medical imaging tools.

We also compare T1 and T2 images to study an abnormal region.

## 2. Dataset

We use the preoperative MRI data of one patient.

| MRI sequence | Number of DICOM files |
|---|---:|
| 2D axial T2 | 32 |
| 2D coronal T2 BLADE | 98 |
| 3D T1 postcontrast | 176 |
| 3D T2 SPACE | 192 |
| **Total** | **498** |

We use the T1 postcontrast image for preprocessing
and the T2 SPACE image for comparison.

## 3. Image Preprocessing

The preprocessing consists of three main steps.

```mermaid
flowchart TD
    A[DICOM Images] --> B[Conversion to NIfTI]
    B --> C[Rigid Registration to MNI Space]
    C --> D[Brain Extraction]
```

### Step 1 – DICOM to NIfTI Conversion

We use dcm2niix to convert the DICOM files
into a 3D NIfTI image.

### Step 2 – Rigid Registration

We use ANTs to align the T1 image with the MNI152 template.

A rigid transformation consists of a rotation and a translation.

$$
T(x)=Rx+t
$$

This transformation preserves distances.

### Step 3 – Brain Extraction

We use FSL BET to remove non-brain tissues
and obtain a binary brain mask.

### Additional Processing

We also use FSL FAST for bias field correction
and segmentation of three types of tissues:

- Cerebrospinal fluid (CSF)
- Grey matter (GM)
- White matter (WM)

## 4. Bash Script

The script `pretraitement.sh` automates the three main
preprocessing steps.

To run the script:

```bash
bash pretraitement.sh SAN T1
```

To test the error handling:

```bash
bash pretraitement.sh --test
```

The script also checks for missing files, empty files
and multiple DICOM series.

## 5. Results

After registration, the main anatomical structures
are approximately aligned with the MNI template.

Some differences remain because rigid registration
does not allow local deformation.

After brain extraction, most non-brain tissues are removed.

The comparison between T1 and T2 images shows different
intensities in the abnormal region.

This comparison remains qualitative.

## 6. Software

| Software | Use |
|---|---|
| dcm2niix | Image conversion |
| ANTs | Image registration |
| FSL BET | Brain extraction |
| FSL FAST | Tissue segmentation |
| ITK-SNAP | Image visualization |
| Bash | Automation |

## 7. Project Files

The complete project is available in the Releases section.

**[Download the complete project – V1.0 (243 MB)](https://github.com/BeiningSAN/TP1_Biomechanics/releases/download/V1.0/TP_SAN.zip)**

| File / Folder | Description |
|---|---|
| `Compte_rendu_TP_M2_de_biomeca.pdf` | Practical work report |
| `pretraitement.sh` | Bash script |
| `SAN/` | Original MRI data |
| `MNI/` | Reference image |
| `Resultats_Final/` | Preprocessing results |
| `Analyse/` | T2 SPACE image |
| `FAST/` | Tissue segmentation results |
