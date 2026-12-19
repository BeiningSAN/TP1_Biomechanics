# Clinical Data for Scientific Computing

## Brain MRI Preprocessing for Neurosurgical Applications

**Master 2 – Mathematics and Applications**  
**Scientific Computing for Health (SNS)**  
Université de Rennes – Academic Year 2026–2027

**Author:** Beining SAN  
**Supervisor:** Stéphane URCUN

## 1. Overview

This project focuses on the preprocessing of preoperative
brain MRI data for neurosurgical applications.

The objective is to develop an automated preprocessing pipeline
using medical image processing tools and Bash scripting.

The project includes image registration, brain extraction,
tissue segmentation and multimodal MRI analysis.

## 2. Dataset

The study uses preoperative MRI data from one patient,
including four MRI sequences and a tumor segmentation.

| MRI sequence | Number of DICOM files |
|---|---:|
| 2D axial T2 | 32 |
| 2D coronal T2 BLADE | 98 |
| 3D T1 postcontrast | 176 |
| 3D T2 SPACE | 192 |
| **Total** | **498** |

The MNI152 T1 template is used as the reference for image registration.

## 3. Preprocessing Pipeline

```mermaid
flowchart TD
    A[Raw DICOM Images] --> B[DICOM to NIfTI Conversion]
    B --> C[Rigid Registration to MNI Space]
    C --> D[Brain Extraction]
    D --> E[Bias Field Correction]
    D --> F[Tissue Segmentation]
```

### 3.1. DICOM to NIfTI Conversion

The original DICOM images are converted into three-dimensional
NIfTI volumes using dcm2niix.

The NIfTI format stores spatial information, including
voxel spacing and image orientation.

### 3.2. Rigid Registration

The MRI volume is registered to the MNI152 template
using ANTs.

The rigid transformation is defined by

$$
T(x)=Rx+t
$$

where $R$ is a rotation matrix and $t$ is a translation vector.

The transformation has six degrees of freedom
and preserves distances.

Mutual information is used as the similarity metric.
The optimization is performed at four resolution levels.

### 3.3. Brain Extraction

FSL BET is used to remove non-brain tissues
and generate a binary brain mask.

The extracted brain image is obtained by

$$
I_{\mathrm{brain}}(x)
=I_{\mathrm{registered}}(x)M(x)
$$

where $M(x)$ is the binary brain mask.

### 3.4. Tissue Segmentation

Additional processing is performed using FSL FAST
for bias field correction and tissue segmentation.

Three tissue classes are considered:

- Cerebrospinal fluid (CSF)
- Grey matter (GM)
- White matter (WM)

## 4. Multimodal MRI Analysis

T1 postcontrast and T2 SPACE images are compared
to study the abnormal region.

The two MRI sequences provide complementary information
about the anatomical structures and the region of interest.

ITK-SNAP is used for visualization and qualitative assessment.

## 5. Automated Preprocessing

The Bash script `pretraitement.sh` automates the main
preprocessing steps.

- Selection of the MRI sequence
- Verification of input files
- DICOM to NIfTI conversion
- Rigid registration
- Brain extraction
- Verification of output images

### Execution

```bash
bash pretraitement.sh SAN T1
```

### Script verification

```bash
bash pretraitement.sh --test
```

### Main output files

| File | Description |
|---|---|
| `T1.nii` | Converted MRI volume |
| `patient_MNI.nii` | Registered MRI volume |
| `brainExtracted.nii.gz` | Extracted brain |
| `brainExtracted_mask.nii.gz` | Binary brain mask |

## 6. Results and Limitations

Rigid registration provides an approximate alignment
of the main anatomical structures.

Local differences remain because rigid transformations
do not allow scaling or local deformation.

Brain extraction removes most non-brain tissues.
However, some peripheral tissues remain visible.

The study is limited to one patient.
Further experiments would be required to evaluate
the robustness of the preprocessing pipeline.

## 7. Software and Tools

| Tool | Application |
|---|---|
| Bash | Pipeline automation |
| dcm2niix | DICOM to NIfTI conversion |
| ANTs | Image registration |
| FSL BET | Brain extraction |
| FSL FAST | Tissue segmentation and bias correction |
| ITK-SNAP | Medical image visualization |
| Ubuntu / WSL | Computing environment |

## 8. Project Files

The complete project is available in the GitHub Releases section.

### [Download the complete project – V1.0 (243 MB)](https://github.com/BeiningSAN/TP1_Biomechanics/releases/download/V1.0/TP_SAN.zip)

The archive includes:

| File / Folder | Description |
|---|---|
| `Compte_rendu_TP_M2_de_biomeca.pdf` | Complete project report |
| `pretraitement.sh` | Automated preprocessing script |
| `SAN/` | Original MRI data |
| `MNI/` | MNI152 reference template |
| `Resultats_Final/` | Preprocessed MRI images |
| `Analyse/` | Multimodal MRI analysis |
| `FAST/` | Tissue segmentation and bias correction |

[View release details](https://github.com/BeiningSAN/TP1_Biomechanics/releases/tag/V1.0)

## 9. References

- [ANTs – Advanced Normalization Tools](https://github.com/ANTsX/ANTs)
- [FSL – FMRIB Software Library](https://fsl.fmrib.ox.ac.uk/)
- [dcm2niix](https://github.com/rordenlab/dcm2niix)
- [ITK-SNAP](https://www.itksnap.org/)
