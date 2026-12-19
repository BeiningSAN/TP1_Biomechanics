# Clinical Data for Scientific Computing

## Application in Neurosurgery

### Brain MRI Preprocessing

**Master 2 – Mathematics and Applications**  
**Scientific Computing for Health (SNS)**  
Université de Rennes – Academic Year 2026–2027

**Author:** Beining SAN  
**Teacher:** Stéphane URCUN

[Download the complete project (243 MB)](https://github.com/BeiningSAN/TP1_Biomechanics/releases/download/V1.0/TP_SAN.zip) · [View Release V1.0](https://github.com/BeiningSAN/TP1_Biomechanics/releases/tag/V1.0)

---

## 1. Overview

The objective of this project is to preprocess brain MRI data
for neurosurgical applications.

A Bash script automates the conversion of DICOM images,
rigid registration to MNI space and brain extraction.

Additional processing includes tissue segmentation,
bias field correction and multimodal MRI analysis.

## 2. Dataset

The study is based on preoperative MRI data from one patient.
The dataset contains four MRI sequences and a tumor segmentation.

| MRI sequence | Number of DICOM files |
|---|---:|
| 2D axial T2 | 32 |
| 2D coronal T2 BLADE | 98 |
| 3D T1 postcontrast | 176 |
| 3D T2 SPACE | 192 |
| **Total** | **498** |

The 3D T1 postcontrast sequence is used for preprocessing.
The 3D T2 SPACE sequence is used for multimodal analysis.

The MNI152 T1 template is used as the registration reference.

## 3. Preprocessing Pipeline

```mermaid
flowchart TD
    A[Raw DICOM Images] --> B[DICOM to NIfTI Conversion]
    B --> C[Rigid Registration to MNI Space]
    M[MNI152 T1 Template] --> C
    C --> D[Brain Extraction]
    D --> E[Additional Processing with FAST]
    E --> F[Tissue Segmentation]
    E --> G[Bias Field Correction]
```

### 3.1. DICOM to NIfTI Conversion

The DICOM images are converted into a three-dimensional
NIfTI volume using dcm2niix.

Given a sequence of N two-dimensional images,

$$
I_k \in \mathbb{R}^{n_x \times n_y},
\qquad k=1,\ldots,N
$$

the resulting volume is represented by

$$
I \in \mathbb{R}^{n_x \times n_y \times N}
$$

The NIfTI format also stores spatial information,
including voxel spacing and image orientation.

### 3.2. Rigid Registration to MNI Space

ANTs is used to align the T1 image with the MNI152 template.

A rigid transformation is defined by

$$
T(x)=Rx+t
$$

where

- $R \in SO(3)$ is a rotation matrix.
- $t \in \mathbb{R}^3$ is a translation vector.

This transformation has six degrees of freedom
and preserves distances.

Mutual information (MI) is used as the similarity metric.

$$
MI(A,B)=
\sum_{a,b}p_{AB}(a,b)
\log\left(\frac{p_{AB}(a,b)}{p_A(a)p_B(b)}\right)
$$

The registration problem is formulated as

$$
T^*=\underset{T\in\mathcal{T}_{rigid}}{\arg\max}
\ MI(I_{MNI},I_{T1}\circ T)
$$

The optimization uses four resolution levels
with downsampling factors of 8, 4, 2 and 1.

### 3.3. Brain Extraction

FSL BET is used to remove non-brain tissues
and generate a binary brain mask.

$$
M(x)=
\begin{cases}
1 & \text{if } x \text{ belongs to the brain} \\
0 & \text{otherwise}
\end{cases}
$$

The extracted brain image is obtained by

$$
I_{\mathrm{brain}}(x)
=I_{\mathrm{registered}}(x)M(x)
$$

The option `-m` generates the binary mask
and `-R` improves the estimation of the brain center.

### 3.4. Tissue Segmentation and Bias Field Correction

FSL FAST is used as an additional processing step
after brain extraction.

This step is performed separately from the Bash script.

The brain tissues are classified into three categories:

- Cerebrospinal fluid (CSF)
- Grey matter (GM)
- White matter (WM)

FAST also performs bias field correction
to reduce intensity inhomogeneities.

## 4. Automated Preprocessing and Tests

The Bash script `pretraitement.sh` automates the main
preprocessing steps.

It accepts four parameters:

| Parameter | Description |
|---|---|
| `patient` | Patient directory |
| `modalite` | MRI modality |
| `reference` | Reference image |
| `resultats` | Output directory |

### Execution

For the T1 postcontrast sequence:

```bash
bash pretraitement.sh SAN T1
```

For the T2 SPACE sequence:

```bash
bash pretraitement.sh SAN T2
```

By default, the script creates `Resultats_TP_T1/`
or `Resultats_TP_T2/`, depending on the selected modality.

The experimental T1 results included in this project
are stored in `Resultats_Final/`.

### Automated Tests

```bash
bash pretraitement.sh --test
```

The script includes several verification steps:

- Existence of the patient directory
- Existence of the reference image
- Detection of empty files
- Identification of a unique DICOM series
- Verification of the required software
- Verification of the generated NIfTI images using `fslstats`

If a verification fails, the script displays an error message
and stops with exit code 1.

### Main Output Files

| File | Description |
|---|---|
| `T1.nii` | Converted T1 MRI volume |
| `patient_MNI.nii` | Registered MRI volume |
| `rigid_0GenericAffine.mat` | Rigid transformation parameters |
| `brainExtracted.nii.gz` | Extracted brain image |
| `brainExtracted_mask.nii.gz` | Binary brain mask |

## 5. Multimodal MRI Analysis

T1 postcontrast and T2 SPACE images are compared
using ITK-SNAP.

The two sequences provide complementary information
about the abnormal region.

An abnormal region is visible in the left cerebral hemisphere,
with different intensity patterns between the two modalities.

The comparison remains qualitative because T1/T2 alignment
has not been quantitatively validated.

## 6. Results and Limitations

| Processing step | Main observations |
|---|---|
| DICOM conversion | Generation of a 3D NIfTI volume |
| Rigid registration | Approximate alignment of the main anatomical structures |
| Brain extraction | Removal of most non-brain tissues |
| Tissue segmentation | Classification into three tissue classes |
| Multimodal analysis | Complementary information from T1 and T2 images |

Rigid registration preserves distances but does not allow
scaling or local deformation.

Some differences therefore remain between the registered
image and the MNI template.

Brain extraction also leaves some peripheral tissues.

The study is limited to one patient.
Further experiments would be required to evaluate
the robustness of the preprocessing pipeline.

## 7. Software and Environment

| Software | Application |
|---|---|
| Bash | Pipeline automation |
| dcm2niix | DICOM to NIfTI conversion |
| ANTs | Medical image registration |
| FSL BET | Brain extraction |
| FSL FAST | Tissue segmentation and bias field correction |
| ITK-SNAP | Medical image visualization |
| Ubuntu / WSL | Computing environment |

## 8. Project Files

The complete project is available in the GitHub Releases section.

### [Download the complete project – V1.0 (243 MB)](https://github.com/BeiningSAN/TP1_Biomechanics/releases/download/V1.0/TP_SAN.zip)

The archive contains the following files and directories:

| File / Directory | Description |
|---|---|
| `Compte_rendu_TP_M2_de_biomeca.pdf` | Complete project report |
| `pretraitement.sh` | Automated preprocessing script |
| `SAN/` | Original MRI data |
| `MNI/` | MNI152 reference template |
| `Resultats_Final/` | Registered images and brain extraction results |
| `Analyse/` | T2 SPACE image for multimodal analysis |
| `FAST/` | Tissue segmentation and bias correction results |

### Experimental Images

| File | Description |
|---|---|
| `apres_recalage.png` | Registration to MNI space |
| `extraction_cerveau.png` | Brain extraction |
| `FAST_segmentation.png` | Tissue segmentation |
| `bias_correction.png` | Bias field correction |
| `comparaison_T1_T2.png` | Multimodal MRI comparison |

[View release details](https://github.com/BeiningSAN/TP1_Biomechanics/releases/tag/V1.0)

## 9. References

- [ANTs – Advanced Normalization Tools](https://github.com/ANTsX/ANTs)
- [ANTs Registration Documentation](https://github.com/ANTsX/ANTs/wiki/Anatomy-of-an-antsRegistration-call)
- [FSL – FMRIB Software Library](https://fsl.fmrib.ox.ac.uk/)
- [dcm2niix](https://github.com/rordenlab/dcm2niix)
- [ITK-SNAP](https://www.itksnap.org/)
