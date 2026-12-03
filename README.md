<h1 align="center">Automated MEG/EEG Coregistration</h1>

<p align="center">
  Coregistration aligns the digitized head shape and fiducials (nasion, LPA, RPA) to the FreeSurfer MRI surface. The output transform (trans.fif) is required to compute the forward model.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.957"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.957-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Coregistration aligns the digitized head shape and fiducials (nasion, LPA, RPA) to the FreeSurfer MRI surface. The output transform (trans.fif) is required to compute the forward model.**

Uses `mne.coreg.Coregistration`: a coarse fiducials-only fit (`fit_fiducials`) followed by two ICP passes on the head-shape points (`fit_icp`), dropping the points farther than `omit_distance_mm` from the MRI surface between the passes (`omit_head_shape_points`). Produces `trans.fif`, alignment views for each fitting step, a fit-distance histogram, an HTML quality report and a `product.json` with the final alignment and the fit quality. Needs a FreeSurfer subject and raw or epoched data with digitisation points; run it before computing a forward model.

| | |
|---|---|
| **Inputs** | `neuro/freesurfer` · `neuro/meeg/mne/epochs` (optional) · `neuro/meeg/mne/raw` (optional) |
| **Outputs** | `neuro/meeg/mne/trans` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne-freesurfer:1.12.1-7.4.1` |
| **Resources** | 1 CPU · 20 GB memory · 4 h walltime |
| **Requires** | `FS_LICENSE` (or `FREESURFER_LICENSE`) |
| **Run it** | [doi.org/10.25663/brainlife.app.957](https://doi.org/10.25663/brainlife.app.957) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `output` | `neuro/freesurfer` | yes | FreeSurfer subject directory (recon-all output). Also read as `freesurfer`, which takes precedence. |
| `epo` | `neuro/meeg/mne/epochs` | no | Epoched data with digitisation points (required if `mne` is not given; used in preference to `mne` when both are set). Also read as `epochs`, which takes precedence. |
| `mne` | `neuro/meeg/mne/raw` | no | Raw data with digitisation points (required if `epo` is not given). Also read as `raw`, which takes precedence. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/trans` | MRI-to-head transform (`trans.fif`). |
| `out_figs` | `generic/image/png` | Alignment views (front, back, left, right, plus a 2x2 tile) at each fitting step, the fit-distance histogram and the sensor plot. |
| `out_report` | `report/html` | Coregistration quality report (`report.html`). |

<details>
<summary><b>Parameters</b> (8)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `subjects_dir` | string | derived from `output` | Parent directory of the FreeSurfer subject folder. Blank: derived from the FreeSurfer input. |
| `subject` | string | derived from `output` | FreeSurfer subject name. Blank: derived from the FreeSurfer input. |
| `fiducials` | string | `auto` | Fiducial positions: `auto`, `estimated`, or a JSON dict `{"nasion":[x,y,z],"lpa":[...],"rpa":[...]}` in meters. Blank: `auto`. |
| `icp_iterations_1` | number | `6` | Iterations of the first (coarse) ICP pass. Blank or `0`: default. |
| `icp_iterations_2` | number | `20` | Iterations of the second (fine) ICP pass. Blank or `0`: default. |
| `nasion_weight_1` | number | `2` | Nasion weight in the first ICP pass. Blank or `0`: default. |
| `nasion_weight_2` | number | `20` | Nasion weight in the second ICP pass. Blank or `0`: default. |
| `omit_distance_mm` | number | `5` | Head-shape points farther than this distance (mm) from the MRI surface are dropped before the second ICP pass. Blank or `0`: default. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.957](https://doi.org/10.25663/brainlife.app.957).
2. Select the FreeSurfer subject (recon-all output) as the `output` input.
3. Select the data that carries the sensor digitisation: raw data as the `mne` input or epochs as the `epo` input (if both are given, the epochs are used).
4. Set `fiducials` and the ICP parameters if needed; the defaults work for most data.
5. Press **Execute**.
6. The App saves `trans.fif` (`neuro/meeg/mne/trans`) and `report.html` (`report/html`) to the project. Check the alignment views and the fit-distance histogram in the report; the final alignment and the fit quality are also on the task's product page.

### Locally

Requires Singularity/Apptainer (the container image named in `main` is pulled on first use) and a FreeSurfer license, provided either as the license text in `FREESURFER_LICENSE` or as the path of the license file in `FS_LICENSE`.

1. Clone the repository with its submodule:
   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/coreg.git
   cd coreg
   ```
2. Edit `config.json` with the input paths (use `epo` instead of `mne` for epoched data) and any parameters to change:
   ```json
   {
       "output": "/path/to/freesurfer/subject",
       "mne": "/path/to/sub-01_task-example_raw.fif",
       "fiducials": "auto"
   }
   ```
3. Run it:
   ```bash
   ./main
   ```

`main` stages the FreeSurfer license as `freesurfer_license.txt` in the current directory (private, git-ignored, removed when the job ends); this repository's own `license.txt` is not touched.

## Configuration Parameters

| key | type | default | description |
|-----|------|---------|-------------|
| `subjects_dir` | string (path) | derived from `output` | Optional override for the parent directory of the FreeSurfer subject folder. Blank: derived from the FreeSurfer input (`output`, or `freesurfer`). |
| `subject` | string | derived from `output` | Optional override for the FreeSurfer subject name. Blank: derived from the FreeSurfer input. |
| `fiducials` | string | `"auto"` | Fiducial positions. `auto` uses the subject's fiducials file if present, otherwise estimates them from the template; `estimated` always estimates them from the template; or provide a JSON dict `{"nasion":[x,y,z],"lpa":[...],"rpa":[...]}` in meters. Blank: `auto`. |
| `icp_iterations_1` | number (integer) | `6` | Number of ICP iterations in the first (coarse) refinement pass. Blank or `0`: default. Only used when head-shape points are present. |
| `icp_iterations_2` | number (integer) | `20` | Number of ICP iterations in the second (fine) refinement pass, run after outlier removal. Blank or `0`: default. Only used when head-shape points are present. |
| `nasion_weight_1` | number | `2` | Weight applied to the nasion point during the first ICP pass. Blank or `0`: default. Only used when head-shape points are present. |
| `nasion_weight_2` | number | `20` | Weight applied to the nasion point during the second ICP pass. Blank or `0`: default. Only used when head-shape points are present. |
| `omit_distance_mm` | number | `5` | Head-shape points farther than this distance (mm) from the MRI surface are excluded before the second ICP pass. Blank or `0`: default. Only used when head-shape points are present. |

The inputs are read from `output`/`freesurfer`, `mne`/`raw` and `epo`/`epochs`, see the Inputs table above.

## Technical Details

### Algorithm

1. **Fiducials fit** — coarse alignment using nasion, LPA, RPA (`coreg.fit_fiducials`)
2. **ICP refinement** (first pass) — iterative closest point using all head shape points (`coreg.fit_icp`)
3. **Outlier removal** — head shape points beyond `omit_distance_mm` from the MRI surface are excluded (`coreg.omit_head_shape_points`)
4. **ICP refinement** (second pass) — final fit with the remaining points and a higher nasion weight

ICP steps are skipped if no head shape points are present (fiducials-only fit, with a warning written to `product.json`).

### Quality Metrics

- HSP-to-MRI surface distances: mean, min, max (mm), via `coreg.compute_dig_mri_distances()`
- A warning is raised if the mean distance exceeds 5 mm (fixed threshold)
- A histogram of point distances and a sensor plot are included in the report

## Limitations

- The App stops with an error message in `product.json` when the input has no digitisation points, fewer than three fiducial points (nasion, LPA, RPA), no MEG or EEG channels, or when the FreeSurfer subject directory cannot be found.
- The 3D alignment views need the offscreen 3D rendering of the container; if it is unavailable they are skipped with a warning in `product.json` and the transform is still computed.

## Pipeline Position

```
app-freesurfer-MEEG
      │
      ├──→ coreg          (trans.fif)    ← this app
      │
      ├──→ make-bem
      │
      └──→ source-space
                │
                └──→ forward   (uses trans.fif, the BEM and the source space)
```

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Automated MEG/EEG Coregistration. brainlife.io App. [doi:10.25663/brainlife.app.957](https://doi.org/10.25663/brainlife.app.957)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Anandapadmanabhan Unnikrishnan (https://github.com/obVdo)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
