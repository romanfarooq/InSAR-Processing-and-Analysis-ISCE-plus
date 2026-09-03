# InSAR Processing and Analysis (ISCE+) — EarthScope Technical Course 2026

Course materials, Jupyter notebooks, lectures, practical exercises, and supporting data for the **2026 EarthScope Technical Course: InSAR Processing and Analysis (ISCE+)**.

This repository develops a complete learning path from synthetic aperture radar (SAR) fundamentals to practical interferometric SAR (InSAR) processing, interpretation, correction, modeling, and time-series analysis. It includes workflows for Sentinel-1, NISAR, ARIA, and OPERA products using ISCE/ISCE3 and related open-source geospatial tools.

## Course overview

The virtual course was held **August 3–7, 2026** and involved approximately 40 hours of lectures, exercises, office hours, and assignments. It was designed primarily for graduate students, postdoctoral researchers, and early-career scientists who want to use InSAR in geoscience research, with instructors as a secondary audience.

The curriculum connects radar observations to geophysical interpretation. Learners begin with the geometry and signal properties of SAR and InSAR, process satellite observations into interferometric products, identify and correct important error sources, derive deformation time series, and prepare observations for physical modeling.

## Learning objectives

After working through the course materials, you should be able to:

- explain how SAR imaging geometry and radar phenomenology affect an image;
- relate interferometric phase to topography and line-of-sight surface displacement;
- recognize coherence loss, phase unwrapping errors, atmospheric delays, and other noise sources;
- search for and access SAR scenes, digital elevation models, and standard products;
- process Sentinel-1 TOPS observations and other SAR data with ISCE/ISCE3 workflows;
- explore NISAR RSLC, GSLC, GUNW, GCOV, and GOFF products and their metadata;
- use atmospheric and ionospheric correction strategies appropriately;
- interpret wrapped and unwrapped coseismic interferograms;
- downsample an interferogram and project modeled deformation into radar line of sight;
- use simple elastic-dislocation models to investigate earthquake sources;
- decompose measurements from multiple viewing geometries;
- construct and analyze InSAR time series with MintPy and Dolphin;
- access and interpret OPERA DISP-S1 displacement products;
- estimate glacier or other large surface motion with pixel-offset tracking and autoRIFT; and
- assess assumptions, uncertainties, artifacts, and limitations in an InSAR result.

## What is InSAR?

Interferometric Synthetic Aperture Radar compares the phase of radar observations acquired from different satellite passes. After accounting for viewing geometry, topography, orbital effects, and propagation delays, phase differences can reveal surface displacement along the satellite's line of sight—often at centimeter or millimeter scale.

InSAR is used to investigate earthquakes, volcanoes, landslides, groundwater-related subsidence, glaciers and ice sheets, infrastructure, and other processes that deform Earth's surface. Correct interpretation requires care: an interferogram contains contributions from deformation, topography, atmosphere, ionosphere, orbital uncertainty, temporal or geometric decorrelation, phase-unwrapping errors, and processing choices.

## Repository at a glance

This repository contains:

- **46 Jupyter notebooks** for demonstrations and guided exercises;
- lecture notes and presentations in PDF and PowerPoint formats;
- figures, animations, sample raster and HDF5 datasets, and configuration files;
- helper Python scripts for data preparation and analysis;
- a reproducible Conda environment specification; and
- individual READMEs describing the goals and assessments for most modules.

The numbering reflects the intended curriculum. Directories beginning with `0.` are pre-course preparation, `1.`–`5.` form the main five-day course, and directories beginning with `S` contain supplemental or legacy material.

## Course roadmap

### Pre-course preparation

Complete these self-directed modules first if you need a refresher on mathematics, Python, cloud notebooks, or geospatial data access.

| Module | Content | Expected outcome |
|---|---|---|
| [`0.1 Math Basics`](0.1_Math_Basics/) | Vectors, trigonometry, complex numbers, waves, slopes, and supporting mathematics | Follow the mathematical notation used in SAR and InSAR theory |
| [`0.2 Python, NumPy, and Matplotlib`](0.2_Python_NumPy_Matplotlib/) | Jupyter, Python syntax, arrays, conditionals, libraries, plotting, and a simple numerical model | Read, modify, and execute the Python notebooks |
| [`0.3 SAR Theory and Phenomenology`](0.3_SAR_Theory_Phenomenology/) | Speckle, radar equation, wavelength, polarization, layover, shadow, and image behavior | Recognize the major physical controls on SAR imagery |
| [`0.4 OpenScienceLab`](0.4_Accessing_and_Working_Within_OpenScienceLab/) | Accessing and working in ASF OpenScienceLab | Start and stop sessions, navigate files, and manage notebooks and terminals |
| [`0.5 Data Search and Access`](0.5_Data_Search_and_Access/) | Required accounts, SSARA search, Sentinel-1 data, and elevation models | Establish data-access credentials and retrieve course inputs |

### Day 1 — From geophysics to interferograms

| Module | Content | Practical focus |
|---|---|---|
| [`1.0 Introductions and agenda`](1.0_Introductions+Agenda_Review/) | Course orientation and organization | Understand the week's structure |
| [`1.1 OpenScienceLab recap`](1.1_Recap_of_OSL-downloading_training/) | Cloud environment and download review | Confirm access to the computational workspace |
| [`1.2 Geophysical modeling`](1.2_Geophysical_Modeling_with_InSAR-GNSS-Geodetic_Data/) | Surface deformation observed with InSAR and GNSS | Relate geophysical processes to geodetic measurements |
| [`1.3 InSAR theory`](1.3_InSAR_theory/) | Interferometric geometry, phase, range change, baseline, topography, correlation, and error | Develop a working physical and geometric model of InSAR |
| [`1.4 Coseismic interpretation`](1.4_Interpreting_a_co-seismic_interferogram/) | Wrapped phase, noise, manual unwrapping, and the 1995 Dinar earthquake | Interpret an interferogram and connect fringes to deformation |

### Day 2 — Processing and preparing observations for modeling

| Module | Content | Practical focus |
|---|---|---|
| [`2.1 ISCE3 TOPS processing`](2.1_ISCE3_TOPS_Processing/) | Sentinel-1 burst discovery, GSLC processing, geolocation, and stack concepts | Generate and inspect InSAR-related products with ISCE3 resources |
| [`2.2 Preparing InSAR for modeling`](2.2_Preparing_InSAR_data_for_modeling/) | Quadtree downsampling, radar line-of-sight projection, Okada dislocations, and Okapy inversion | Convert dense observations into suitable inputs for geophysical models |

### Day 3 — NISAR products and atmospheric corrections

| Module | Content | Practical focus |
|---|---|---|
| [`3.1 Troposphere and ionosphere theory`](3.1_Tropo_Iono_Theory/) | Origin, appearance, variability, and wavelength dependence of propagation delays | Distinguish atmospheric and ionospheric signals from deformation |
| [`3.2 Introduction to NISAR`](3.2_Intro_to_NISAR/) | NISAR mission, sensor, products, and metadata | Understand the role and structure of NISAR observations |
| [`3.3 NISAR standard products`](3.3_NISAR_StandardProducts_Workflows/) | RSLC, GSLC, GUNW, GCOV, GOFF, masks, corrections, and processing examples | Explore standard products and form an interferogram from GSLCs |
| [`3.4 Tropospheric and ionospheric correction`](3.4_Tropo_Iono_Correction/) | GACOS and correction-oriented practical work | Apply corrections and inspect their effects |

### Day 4 — Missions, viewing geometry, and time-series foundations

| Module | Content | Practical focus |
|---|---|---|
| [`4.1 SAR missions`](4.1_SAR_imaging_missions_and_their_capabilities/) | Satellite missions, wavelengths, acquisition modes, and NISAR capabilities | Select observations appropriate to a scientific application |
| [`4.2 Velocity decomposition`](4.2_Decomposition_of_velocities_from_multiple_viewing_geometries/) | Ascending/descending line-of-sight measurements and horizontal/vertical components | Combine viewing geometries to constrain motion direction |
| [`4.3 Time-series theory`](4.3_TimeSeries_Theory/) | SBAS, persistent scatterer, hybrid, and phase-linking concepts | Understand how repeated acquisitions recover time-dependent deformation |
| [`4.4 Introduction to MintPy`](4.4_Intro_to_MintPy/) | `smallbaselineApp`, network modification, corrections, referencing, and time functions | Build and interpret an InSAR displacement time series |

### Day 5 — Operational displacement products and advanced time series

| Module | Content | Practical focus |
|---|---|---|
| [`5.1 MintPy error analysis`](5.1_TSAnalysis_with_MintPy_ErrorAnalysis/) | Unwrapping, atmospheric and ionospheric corrections, referencing, and quality assessment | Diagnose and improve time-series results |
| [`5.2 OPERA displacement products`](5.2_OPERA_displacement_products/) | DISP-S1 discovery, moving reference dates, quality layers, rebasing, static geometry, and MintPy conversion | Analyze subsidence near Corcoran in California's Central Valley |
| [`5.3 Dolphin`](5.3_Intro_to_Dolphin/) | Phase linking and time-series workflows using NISAR GSLC and OPERA CSLC stacks | Produce scalable interferometric time-series inputs with Dolphin |

## Supplemental modules

The `S` directories contain useful background, alternate processing approaches, and materials retained from previous course versions. They are not necessarily required for the 2026 main sequence.

| Module | Content |
|---|---|
| [`S01 GDAL raster workflows`](S01_Manipulating_and_reprojecting_data_with_GDAL/) | Raster structure, manipulation, coordinate systems, and reprojection |
| [`S02 SAR imaging theory`](S02_SAR_imaging_theory/) | Step-by-step simulated raw-data focusing with range-Doppler and backprojection methods |
| [`S03 ISCE2 stripmapApp`](S03_Stripmap_data_processing_with_stripmapApp/) | Stripmap interferometric processing, workflow controls, and result assessment |
| [`S04 Stripmap ionospheric correction`](S04_Stripmap_ionospheric_corrections/) | Split-spectrum ionosphere estimation for stripmap processing |
| [`S05 Glacier velocity`](S05_Glacier_velocity_as_seen_with_InSAR/) | Glacier-flow regimes, velocity components, decorrelation, and SAR velocity observations |
| [`S06 Feature tracking with autoRIFT`](S06_Offset_stack_for_velocity_dynamics_with_autoRIFT/) | Template matching, oversampling, offset tracking, and surface-velocity dynamics |
| [`S07 Local Conda environment`](S07_Installing_the_course_environment_with_conda/) | Miniforge/Mamba setup and the 2026 environment definition |

## Software ecosystem

The course uses an integrated open-source InSAR and geospatial stack:

| Software | Purpose |
|---|---|
| [ISCE3](https://github.com/isce-framework/isce3) | SAR and InSAR processing infrastructure, including NISAR-oriented workflows |
| [ISCE2](https://github.com/isce-framework/isce2) | Legacy and supplemental TOPS/stripmap processing workflows |
| [MintPy](https://github.com/insarlab/MintPy) | InSAR time-series analysis, corrections, quality control, and velocity estimation |
| [Dolphin](https://github.com/isce-framework/dolphin) | Interferogram formation and phase linking for large SAR stacks |
| [ARIA-tools](https://github.com/aria-tools/ARIA-tools) | Access and manipulation of ARIA standard InSAR products |
| [autoRIFT](https://github.com/nasa-jpl/autoRIFT) | Pixel-offset tracking for large or rapid surface motion |
| [GDAL](https://gdal.org/) / Rasterio / rioxarray | Geospatial raster reading, conversion, reprojection, and analysis |
| [Pyrocko Kite](https://pyrocko.org/kite/) | InSAR scene handling and quadtree downsampling |
| Okapy / `okada_wrapper` | Elastic dislocation forward modeling and inversion exercises |
| `asf_search` / HyP3 SDK | Search and access for Alaska Satellite Facility data and services |
| Snaphu | Statistical-cost network-flow phase unwrapping |

## Data products covered

The repository includes examples or discussion of several SAR data levels and product families:

- **Sentinel-1 SLC and burst data** for interferometric processing;
- **NISAR RSLC** focused complex radar data;
- **NISAR GSLC** geocoded single-look complex products;
- **NISAR GUNW** geocoded unwrapped interferograms;
- **NISAR GCOV** geocoded covariance products;
- **NISAR GOFF** geocoded pixel-offset products;
- **ARIA standard products** for interferogram and time-series preparation;
- **OPERA DISP-S1** surface-displacement products and quality layers; and
- digital elevation models, orbit files, weather models, and other auxiliary data.

Large source datasets are generally downloaded during exercises rather than stored in this repository. Access rules, credentials, public-cloud locations, and service availability can change; follow the instructions within each current module.

## Running the materials

### Recommended: EarthScope/ASF OpenScienceLab

The course was designed around browser-based cloud computing in OpenScienceLab (OSL), which places learners closer to large satellite datasets and provides a prepared scientific environment. Course participants should follow the access instructions supplied through EarthScope.

Open [`0.4_Accessing_and_Working_Within_OpenScienceLab`](0.4_Accessing_and_Working_Within_OpenScienceLab/) and [`0.5_Data_Search_and_Access`](0.5_Data_Search_and_Access/) before beginning the processing exercises.

### Local installation

For post-course use, the repository includes a Conda environment definition for Linux, macOS, or Windows Subsystem for Linux. Miniforge with Mamba is recommended.

```bash
git clone https://github.com/romanfarooq/InSAR-Processing-and-Analysis-ISCE-plus.git
cd InSAR-Processing-and-Analysis-ISCE-plus
mamba env create -f S07_Installing_the_course_environment_with_conda/isceplus2026.yml
conda activate earthscope_insar
jupyter notebook
```

The environment is based on Python 3.11 and includes ISCE2, ISCE3, MintPy, Dolphin, ARIA-tools, autoRIFT, GDAL-related libraries, Pyrocko, Snaphu, and other course dependencies. Review the full [installation instructions](S07_Installing_the_course_environment_with_conda/) before installing.

> [!NOTE]
> A successful environment installation does not guarantee that every exercise is fully portable from OSL. Some notebooks rely on cloud-specific paths, existing staged data, external credentials, high memory, or significant disk and compute resources. Read a module's README and setup cells before running it.

## Required background and accounts

The official course expects a geoscience background equivalent to graduate study or relevant research experience, plus basic Python and command-line skills. The pre-course modules provide refreshers but are not a complete introduction to geophysics or scientific programming.

Depending on the exercise, you may need:

- an EarthScope course or learning-platform account;
- access to ASF OpenScienceLab/OpenSARLab;
- a NASA Earthdata Login for satellite data services;
- an OpenTopography account for elevation data;
- credentials for weather-model data used by PyAPS; and
- sufficient cloud or local storage for SAR scenes and intermediate products.

Do not commit usernames, passwords, tokens, cookies, `.netrc` files, cloud credentials, or signed download URLs.

## Suggested learning workflow

1. Read the module README and any lecture notes before opening its notebook.
2. Confirm that required accounts, source data, and environment variables are available.
3. Make a working copy of each notebook so the original remains unchanged.
4. Run cells in order and examine intermediate files, plots, and logs.
5. Complete the assessment or experiment described in the module README.
6. Record software versions, parameters, input-product identifiers, and processing dates.
7. Restart the kernel and rerun the workflow before treating the result as reproducible.

## Scientific interpretation and limitations

An InSAR image is not a direct three-dimensional displacement map. Keep these constraints in mind:

- InSAR primarily measures displacement along the radar line of sight.
- A single viewing geometry cannot uniquely recover east, north, and vertical motion.
- Tropospheric water vapor can resemble broad deformation signals.
- Ionospheric effects can be especially important at longer radar wavelengths.
- Temporal and geometric decorrelation reduce phase quality and spatial coverage.
- Phase unwrapping can introduce integer-cycle errors that propagate into time series.
- DEM, orbit, solid-Earth tide, reference-point, and reference-date choices affect outputs.
- Vegetation, snow, moisture, and land-cover change can alter coherence or backscatter.
- Velocity estimates depend on acquisition cadence, network design, temporal model, and corrections.
- Pixel offsets resolve larger motion but are typically less precise than interferometric phase.
- Agreement with an expected geophysical pattern does not by itself validate a result.

Always inspect coherence and quality layers, compare independent observations when available, test reasonable processing choices, and report uncertainty alongside deformation estimates.

## Reproducibility checklist

Before publishing or sharing a derived result:

- [ ] record satellite, track/frame, burst IDs, acquisition dates, and polarization;
- [ ] record source product names, processing versions, and access dates;
- [ ] identify the DEM, orbit, weather model, and reference frame used;
- [ ] preserve configuration files and exact commands;
- [ ] report spatial and temporal filtering parameters;
- [ ] document interferogram-network and phase-unwrapping choices;
- [ ] justify the spatial reference point and temporal reference date;
- [ ] document atmospheric, ionospheric, tide, and ramp corrections;
- [ ] inspect residuals, coherence, connected components, and quality masks;
- [ ] verify sign conventions and line-of-sight geometry;
- [ ] compare against GNSS, another viewing geometry, or an independent product where possible; and
- [ ] separate tutorial outputs from scientifically validated conclusions.

## Repository and data hygiene

SAR workflows generate very large intermediate files. Before committing changes, inspect the repository carefully:

```bash
git status
git diff --stat
find . -type f -size +100M
```

Avoid committing downloaded satellite scenes, DEM mosaics, reference stacks, temporary work directories, caches, credentials, or regenerated outputs unless they are intentionally part of the repository and redistribution is permitted.

## Assessment

The official course required participants to complete at least **80% of course assignments** to demonstrate the learning objectives. Individual module READMEs identify expected outcomes and exercises, including:

- parameter experiments and self-assessment problems;
- interferogram generation and interpretation;
- earthquake modeling;
- NISAR product exploration;
- atmospheric-correction inspection;
- MintPy time-series reprocessing and reference selection; and
- comparison of an OPERA-derived result with the ASF displacement portal.

## Provenance and attribution

The authoritative 2026 materials are maintained by the [ISCE+ organization on GitHub](https://github.com/isceplus). Course development draws on contributions from EarthScope Consortium, the Alaska Satellite Facility, NASA/JPL-Caltech, universities, software-development teams, and the broader InSAR community.

Several supplemental exercises were adapted from earlier courses or external educational resources. Preserve the attribution statements inside each module when reusing or modifying material. In particular, the Python prerequisite notebooks note separate Creative Commons Attribution-NonCommercial-ShareAlike terms for remixed source material.

When publishing work derived from the repository, cite:

1. the original 2026 ISCE+ course repository;
2. each software package and algorithm used;
3. the satellite mission and source data products;
4. relevant product or processing documentation; and
5. scientific papers associated with the method and study area.

## License

The repository includes a [BSD 3-Clause License](LICENSE). Some notebooks, figures, presentations, datasets, and adapted teaching materials may carry additional or different terms stated in their directories or source references. The repository-level license does not replace those notices.

Review the license and attribution requirements of each source before redistribution.

## Useful links

- [Official 2026 EarthScope ISCE+ course](https://www.earthscope.org/event/2026-technical-course-insar-processing-and-analysis-isce/)
- [Authoritative 2026 course repository](https://github.com/isceplus/2026-isceplus)
- [EarthScope technical courses](https://ngf.earthscope.org/learn/courses)
- [ASF OpenScienceLab](https://opensciencelab.asf.alaska.edu/)
- [ASF Search/API documentation](https://docs.asf.alaska.edu/asf_search/basics/)
- [NASA Earthdata Search](https://search.earthdata.nasa.gov/)
- [NISAR mission](https://nisar.jpl.nasa.gov/)
- [NISAR Python tutorials](https://hyp3-docs.asf.alaska.edu/nisar-docs/python-tutorials/)
- [OPERA project](https://www.jpl.nasa.gov/go/opera/)
- [ASF OPERA displacement documentation](https://docs.asf.alaska.edu/datasets/daac/opera/)

---

From radar phase to defensible geophysical interpretation.
