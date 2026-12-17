---
layout: default
title: Desktop App (Beta)
parent: Cookbooks
nav_order: 2
---

<img alt="GitHub Release" src="https://img.shields.io/github/v/release/Open-Source-Biometric-Quality-Framework/bqInsights">
<img alt="GitHub Release Date" src="https://img.shields.io/github/release-date/Open-Source-Biometric-Quality-Framework/bqInsights">
<img alt="GitHub issues" src="https://img.shields.io/github/issues-raw/Open-Source-Biometric-Quality-Framework/bqInsights">
<img alt="GitHub commit activity" src="https://img.shields.io/github/commit-activity/m/Open-Source-Biometric-Quality-Framework/bqInsights">
<img alt="GitHub Downloads (all assets, all releases)" src="https://img.shields.io/github/downloads/Open-Source-Biometric-Quality-Framework/bqInsights/total">
<img alt="GitHub" src="https://img.shields.io/github/license/Open-Source-Biometric-Quality-Framework/bqInsights">

<details open markdown="block">
  <summary>
    Table of contents
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

# Set Up

## BQInsights (Beta) User Interface

![Screenshot](../assets/images/screenshot_bqinsights_overall.png)

> This project is in beta for early access and is not recommended for production environments.

## Prerequisites

You can run the application on Windows, macOS, and Linux. Both ARM and x86 platforms are supported.

- [ ] [Git](https://git-scm.com/install/) (to sync source code)
- [ ] [Python](https://www.python.org/downloads/) (to provide application runtime, Windows only)
- [ ] [Node.js](https://nodejs.org/en/download) (to provide application runtime)
- [ ] [Bun](https://bun.com/get) (to provide application runtime)
- [ ] [Visual Studio](https://visualstudio.microsoft.com/downloads/) (use Desktop development with C++ workload, Windows only)
- [ ] [Docker](https://docs.docker.com/get-started/get-docker/) (to host data processing backend)
- [ ] [Ollama](https://ollama.com/download) (to provide local AI capability)

### Start AI service

You could use Ollama desktop app or run the AI server via docker container:

```sh
docker run -d --gpus=all -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```

> You don’t have to use Ollama for hosting LLM. You can bring your own AI model—the application supports OpenAI- or Claude-compatible models, hosted locally or remotely.

## Set Up

- Find a location on your computer, open a terminal and run:

```sh
git clone https://github.com/Open-Source-Biometric-Quality-Framework/bqInsights.git
```

This will pull the source code to the current directory.

- Go into the project directory (`/bqInsights`) and run the commands below to build and install the project:

```sh
bun install
```

```sh
bun run build:openbq
```

- Once all dependencies properly configured, run the following command to start up the application:

```sh
bun run dev:openbq
```

## Update

- Pull latest changes from the source code repository:

```sh
git pull
```

## Uninstall

- Simply remove the project directory.

---

## AI Models

In terms of AI model selection, have a look at spec of your computer, select a AI model that fits memory of your computer.

> Leave at least 5–10% memory headroom for your operating system to ensure stability.

### Consumer Grade Device

| GPU | VRAM |
| --- | --- |
| RTX 5060 | 8GB |
| RTX 5080 | 16GB |
| RTX 5090 | 32GB |

> For Mac, Nvidia Spark, AMD Ryzen AI Halo, or other machine with integrated GPU, system memory is shared across CPU and GPU, so the vram numbers above will be roughly equivalent to your total memory.

### Professional Grade Machine

| GPU | VRAM |
| --- | --- |
| RTX PRO 5000 | 48 or 72 GB |
| RTX PRO 6000 | 96GB |
| DGX Spark | 128GB |
| H200 | 141GB |
| B300 | 288GB |


### Models

| Model | Size |
| --- | --- |
| qwen4:35b-a3b-dflash2-nvfp4 | 37GB |
| Qwen3.8-Flash-Next-GGUF, 4-bit | 111GB |
| GLM-5.3-Flash-GGUF, 4-bit | 200GB |
| Muse-Spark-Open-816B-A42B-GGUF, 4-bit | 506GB | 

### Performance Esimation

| Device | Speed (tokens/s) |
| --- | --- |
| RTX 5060 | 62 |
| RTX 5090 | 152 |
| RTX PRO 5000 | 120 |
| RTX PRO 6000 | 152 |
| DGX Spark | 40 |
| M4 Max | 61 |
| M5 Max | 69 |
| H200 | 407 |
| B300 | 679 |
| AWS Trainium3 | 416 |
| Google Ironwood | 625 |

> Note: Performance numbers based on Gemma 4 E4B, Q4_K_M, decode speed rough estimation, prefill not considered.

---

# Get Insights

Based on raw quality metrics, the app uses KNN clustering to identify outliers and provide deeper insights with an AI LLM.

## Clustering

When the clustering analysis finishes, each image appears as a dot on the map. Images with similar values for quality attributes sit closer together.

![Screenshot](../assets/images/screenshot_bqinsights_clusters.png)

- **Coloured circles** show clusters: groups of images with similar quality characteristics.
- **Grey dots** are outliers: images that don't fit any group.

Use the numbered controls to explore:

1. Under **Cluster Sensitivity**, choose *Balanced*, or make it stricter or looser, then click **Apply** to regroup. You don't need to re-run the analysis.
2. Use **Color by** to recolour the dots by a different attribute.
3. In the cluster list, check the size and share of each cluster.
4. Click **AI Label Clusters** to give each cluster a descriptive name.
5. Click **AI Summary** for a plain-language report on the dataset.

To inspect an individual image, select its dot on the map.

## Analysis

1. Click **AI Label Clusters**. The LLM gives each cluster a descriptive name.

   ![Screenshot](../assets/images/screenshot_bqinsights_label_clusters.gif){: width="500" }

2. Expand the cluster card to see the group's statistical details.

   ![Screenshot](../assets/images/screenshot_bqinsights_clusters_description.png){: width="500" }

3. Click **AI Summary** to generate a quality assessment report with in-depth insights.

   ![Screenshot](../assets/images/screenshot_bqinsights_report.png){: width="500" }

4. You can export the analysis as an Data Quality Insights report in PDF format.

## Data Attribution & Sources

This document relies on third-party datasets. Below is the attribution and provenance information for all data used in creating this document.

| Dataset Name | Source / Provider | Version / Date | Modifications |
| :--- | :--- | :--- | :--- |
| **Human Faces Dataset** | [Kaustubh Dhote (Kaggle)](https://www.kaggle.com/datasets/kaustubhdhote/human-faces-dataset) | v1 (2024) | None |
| **GFIQA-20k** (Generic Face Image Quality Assessment) | [Su, S., Lin, H., Hosu, V., Wiedemann, O., Sun, J., Zhu, Y., Liu, H., Zhang, Y., Saupe, D. — University of Konstanz MMSP](https://database.mmsp-kn.de/gfiqa-20k-database.html) | 2023 | Subset of the validation split |

### Detailed Citations & Provenance

#### 1. Human Faces Dataset
* **Original Source:** [kaggle.com/datasets/kaustubhdhote/human-faces-dataset](https://www.kaggle.com/datasets/kaustubhdhote/human-faces-dataset)
* **Author / Maintainer:** Kaustubh Dhote
* **Description:** Approximately 9.6k face images: about 5k real and about 4.6k AI-generated.
* **Citation:**
  > Dhote, K. (2024). *Human Faces Dataset* (Version 1) [Data set]. Kaggle. https://www.kaggle.com/datasets/kaustubhdhote/human-faces-dataset
* **Summary of Changes:** Used raw without modification.

#### 2. GFIQA-20k
* **Original Source:** [database.mmsp-kn.de/gfiqa-20k-database.html](https://database.mmsp-kn.de/gfiqa-20k-database.html)
* **Author / Maintainer:** Shaolin Su, Hanhe Lin, Vlad Hosu, Oliver Wiedemann, Jinqiu Sun, Yu Zhu, Hantao Liu, Yanning Zhang, Dietmar Saupe (University of Konstanz, University of Dundee, Northwestern Polytechnical University, Cardiff University)
* **Description:** 20,000 in-the-wild face images (512×512) sourced from YFCC100M, each annotated with a Mean Opinion Score (MOS) for perceptual quality.
* **Citation:**
  > Su, S., Lin, H., Hosu, V., Wiedemann, O., Sun, J., Zhu, Y., Liu, H., Zhang, Y., & Saupe, D. (2023). Going the extra mile in face image quality assessment: A novel database and model. *IEEE Transactions on Multimedia*. https://arxiv.org/abs/2207.04904
* **Summary of Changes:** From the 2,000-image validation split, 100 images were selected: 70 with MOS above 0.6 and 30 with MOS below 0.2. Image content was not altered.

> **Note:** Each dataset remains subject to the terms set by its original provider. Refer to the source links above before reuse.
