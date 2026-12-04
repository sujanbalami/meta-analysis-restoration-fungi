---
---
---

# Persistent recovery gap in soil fungal communities after vegetation restoration in forest and grassland ecosystems: a meta-analysis

## Authors

Sujan Balami<sup>a,b,c</sup>, Fang-Yuan Hua<sup>d</sup>, Yu-Xuan Mo<sup>a,b,c</sup>, Xian-Meng Shi<sup>a,b,c,d</sup>, Hai-Xia Hu<sup>a,b,f</sup>, Yue-Hua Hu<sup>a,b,c</sup>, Gbadamassi G. O. Dossa<sup>a,b,c</sup>, Chaeho Byun<sup>g</sup>, Liang Song<sup>a,b,c,*</sup>
------------------------------------------------------------------------

## Affiliations

<sup>a</sup> State Key Laboratory of Plant Diversity and Specialty Crops, Xishuangbanna Tropical Botanical Garden, Chinese Academy of Sciences, Mengla, Yunnan 666303, China

<sup>b</sup> Laboratory of Tropical Forest Ecology, Xishuangbanna Tropical Botanical Garden, Chinese Academy of Sciences, Mengla, Yunnan 666303, China

<sup>c</sup> Yunnan Key Laboratory of Forest Ecosystem Stability and Global Change, Xishuangbanna Tropical Botanical Garden, Chinese Academy of Sciences, Yunnan 666303, China

<sup>d</sup> Institute of Ecology and Key Laboratory for Earth Surface Processes of the Ministry of Education, College of Urban and Environmental Sciences, Peking University, Beijing 100871, China

<sup>e</sup> College of Biology and Food, Shangqiu Normal University, Henan 476000, China

<sup>f</sup> University of Chinese Academy of Sciences, Beijing 100049, China

<sup>g</sup> Department of Biological Sciences, Gyeongkuk National University, Andong 36729, Republic of Korea

------------------------------------------------------------------------

## Corresponding Author

**Prof. Liang Song** Ph.D.\
Xishuangbanna Tropical Botanical Garden, Chinese Academy of Sciences\
Xishuangbanna, Yunnan 666303, China

Email: songliang\@xtbg.ac.cn

## Reproducibility

**Sujan Balami** Ph.D.

Email: [balamisujan\@gmail.com](mailto:balamisujan@gmail.com){.email}

------------------------------------------------------------------------

## Description

### System Requirements

#### Hardware Requirements

- Minimum 8 GB RAM
- Dual-core processor or higher
- At least 5 GB of available disk space

#### Software Requirements

- R (version 4.4.0 or later)
- RStudio Desktop (version 2026.10.0+233 or later)
- quarto latest version

#### Installation Guide

1.  Download and install **R (version 4.4.0)** from the Comprehensive R Archive Network (CRAN) according to your operating system (Windows, macOS, or Linux):

    <https://cran.r-project.org/>

2.  Download and install **RStudio Desktop (version 2026.10.0+233)** according to your operating system (Windows, macOS, or Linux):

    <https://posit.co/download/rstudio-desktop/>

3.  Download and install Quarto from the official website: <https://quarto.org/docs/get-started/>

4.  After installation, open RStudio and verify that the required R version is detected.

## How to Use

1.  Go to the GitHub repository:

    `https://github.com/sujanbalami/meta-analysis-restoration-fungi`

2.  Click the green **Code** tab and select **Download ZIP** from the drop-down menu.

3.  This will download the file `meta-analysis-restoration-fungi.zip`, which contains all files associated with `meta-analysis-restoration-fungi` repository.

4.  Extract the downloaded archive. The extracted folder should contain the following files and directories:

    - `Rcodes.qmd`
    - `README.md`
    - `data/` This folder contains the following datasets:
      - `distribution.csv`: Data used to generate the study distribution map.

      - `data_overview.csv`: Data summarizing the number of studies by ecosystem, prior land use, and restoration strategy.

      - `restoration_time.csv`: Data on restoration duration.

      - `euclidean_distance.csv`: Demonstration data from SID075 used to illustrate pairwise distance calculations.

      - `ord_test_resvsdeg.csv`: Data used to test distance metrics for ordination analyses.

      - `resvsdeg.csv`: Data for restored versus degraded sites comparisons.

      - `resvsref.csv`: Data for restored versus reference sites comparisons.

      - `resvsdeg_com.csv`: Data for restored versus degraded sites comparisons of community composition.

      - `resvsref_comp.csv`: Data for restored versus reference sites comparisons of community composition.

5.  Open `Rcodes.qmd` in RStudio.

6.  Click the **Render** button in RStudio to run the analysis.

7.  The analysis will be executed automatically. The runtime is approximately 2-3 hours, depending on the performance of your machine.

8.  Upon completion, an output file named `Rcodes.html` will be generated in the same folder.

9.  Open `Rcodes.html` in any web browser to view all analysis outputs, messages, tables, and figures.

10. During code execution, the folders `figure_data`, `figures`, and `supplementary_files` will be created. The corresponding figure data, figures, and supplementary figures and tables will be saved in their respective folders.

#### Tested on

The analyses in `Rcodes.qmd` were tested and executed on the following systems:

#### Windows System

- **Operating System:** Microsoft Windows 11 Home (Version 10.0.26200 Build 26200)
- **Processor:** 11th Gen Intel(R) Core(TM) i7-1165G7 \@ 2.80 GHz (4 cores, 8 logical processors)
- **RAM:** 16 GB
- **System Type:** x64-based PC
- **Machine:** Samsung 530ADA/531ADA Desktop
- **R Version:** 4.4.0
- **RStudio Version:** 2026.10.0+233

#### macOS System

- **Machine:** MacBook Pro
- **Chip:** Apple M3
- **Operating System:** macOS Sonoma
- **Architecture:** ARM64
- **RAM:** 18 GB
- **R Version:** 4.4.0
- **RStudio Version:** 2026.10.0+233
