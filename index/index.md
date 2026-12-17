---
layout: default
title: Introduction
nav_order: 1
permalink: /
---

This website uses Google Analytics to understand how the documentation is used. It collects anonymous usage data only, not biometric data.
{: .note }

You can opt out with your browser's privacy settings or the [Google Analytics opt-out add-on](https://tools.google.com/dlpage/gaoptout).
{: .fs-3 .text-grey-dk-000 }

_Latest News_

{: .highlight }
>  BQConnect CLI [v0.2.1](https://pypi.org/project/openbq/) released!🎉

{: .highlight }
>  BQInsights Desktop (Beta) [v0.1.12](https://github.com/Open-Source-Biometric-Quality-Framework/bqInsights/releases) released!🎉


---

![logo_openbq](../assets/images/openbqlogo.png)

by [Biometix](https://www.biometix.com/)

## Overview

[Open**BQ**](https://github.com/Open-Source-Biometric-Quality-Framework) (Open Source Biometric Quality Framework) is an open source biometric quality assessment tool for generating and analyzing biometric samples’ quality against international standards as well as customized metrics. openbq functions by taking an input directory of biometric data and producing raw quality information and an analysis report.

The quality of biometric samples is a key aspect of the performance and efficacy of a biometric system. Whilst there are a variety of tools suitable for each modality, this project is aimed to provide an open source framework to support all common modalities and allow for expansion as new methods are developed. 

---

``` mermaid
---
config:
  theme: neutral
  layout: elk
---
    graph LR
        subgraph title [ ]
            core[bqcore] --> face("`__Face__`")
            core --> finger("`__Fingerprint__`")
            core --> iris("`__Iris__`")
            core --> voice("`__Voice__`")
            finger --> nfiq([NFIQ2])
            iris --> biqt-iris([BIQT])
            face --> obqe([OBQE])
            face --> ofiq([OFIQ])
            face --> biqt-face([BIQT])
            voice --> nisqa([NISQA])
        end
            title --> cli([bqconnect CLI])
            title --> desktop(["BQInsights (beta)"])
        click finger "http://docs.openbq.io/modalities/fingerprint.html" _blank
        click face "http://docs.openbq.io/modalities/face.html" _blank
        click iris "http://docs.openbq.io/modalities/iris.html" _blank
        click voice "http://docs.openbq.io/modalities/voice.html" _blank
        click cli "https://github.com/Open-Source-Biometric-Quality-Framework/bqConnect-CLI" _blank
        click service "https://github.com/Open-Source-Biometric-Quality-Framework/bqCore-Service" _blank
        click gui "https://github.com/Open-Source-Biometric-Quality-Framework/bqConnect-Desktop" _blank
        click nfiq "https://github.com/usnistgov/NFIQ2" _blank
        click biqt-face "https://github.com/mitre/biqt-face" _blank
        click biqt-iris "https://github.com/mitre/biqt-iris" _blank
        click obqe "https://github.com/Open-Source-Biometric-Quality-Framework" _blank
        click ofiq "https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Freie-Software/OFIQ/OFIQ_node.html" _blank
        click nisqa "https://github.com/gabrielmittag/NISQA" _blank
```

---

## Modalities

+ [__Fingerprint__](http://docs.openbq.io/modalities/fingerprint.html)

    The engine for the analysis of fingerprints is based on NIST/NFIQ2 quality features. The quality score links the image quality of optical and ink 500 PPI fingerprints to operational recognition performance. 

+ [__Face__](http://docs.openbq.io/modalities/face.html)

    The face image assessment module provides metrics including head pose, smile detection, inter-eye distance, closed eyes, etc. 

+ [__Iris__](http://docs.openbq.io/modalities/iris.html)

    The iris sample assessment module provides various quality attributes, features, and ISO metrics.

+ [__Voice__](http://docs.openbq.io/modalities/voice.html)

    The voice assessment module provides various quality metrics, including naturalness, colouration, noisiness, etc. 

### Key features of the project

+ Biometrics quality assessment platform for different modalities and processing engines
+ A variety of different methods of access, including via CLI, web page and/or web API 
+ Simple installation via Docker 
+ Quality report
+ Built by an experienced biometric consulting team
+ An active open-source community

### Supporting libraries

+ [NFIQ2](https://github.com/usnistgov/NFIQ2)
+ [OFIQ](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Freie-Software/OFIQ/OFIQ_node.html)
+ [BIQT](https://github.com/mitre/biqt)
+ [MediaPipe](https://github.com/google/mediapipe)
+ [NISQA](https://github.com/gabrielmittag/NISQA)

## The Toolbox

+ __[CLI](https://github.com/Open-Source-Biometric-Quality-Framework/bqConnect-CLI)__

    [![GitHub Release](https://img.shields.io/github/v/release/Open-Source-Biometric-Quality-Framework/bqConnect-CLI)](https://github.com/Open-Source-Biometric-Quality-Framework/bqConnect-CLI/releases)
    [![GitHub last commit](https://img.shields.io/github/last-commit/Open-Source-Biometric-Quality-Framework/bqConnect-CLI)](https://github.com/Open-Source-Biometric-Quality-Framework/bqConnect-CLI)
    [![GitHub Issues or Pull Requests](https://img.shields.io/github/issues-raw/Open-Source-Biometric-Quality-Framework/bqConnect-CLI)](https://github.com/Open-Source-Biometric-Quality-Framework/bqConnect-CLI/issues)
    [![GitHub commit activity](https://img.shields.io/github/commit-activity/m/Open-Source-Biometric-Quality-Framework/bqConnect-CLI)](https://github.com/Open-Source-Biometric-Quality-Framework/bqConnect-CLI)
    [![PyPI - Version](https://img.shields.io/pypi/v/openbq)](https://pypi.python.org/pypi/openbq)
    [![PyPI - Downloads](https://img.shields.io/pypi/dm/openbq)](https://pypi.python.org/pypi/openbq)
    [![PyPI - Format](https://img.shields.io/pypi/format/openbq)](https://pypi.python.org/pypi/openbq)
    [![PyPI - Python Version](https://img.shields.io/pypi/pyversions/openbq)](https://pypi.python.org/pypi/openbq)
    [![PyPI - License](https://img.shields.io/pypi/l/openbq)](https://pypi.python.org/pypi/openbq)

    Open**BQ** in the terminal. A CLI tool for easy biometric quality assessment.

+ __[BQInsights](https://github.com/Open-Source-Biometric-Quality-Framework/bqinsights)__

    <img alt="GitHub Release" src="https://img.shields.io/github/v/release/Open-Source-Biometric-Quality-Framework/bqInsights">
    <img alt="GitHub Release Date" src="https://img.shields.io/github/release-date/Open-Source-Biometric-Quality-Framework/bqInsights">
    <img alt="GitHub issues" src="https://img.shields.io/github/issues-raw/Open-Source-Biometric-Quality-Framework/bqInsights">
    <img alt="GitHub commit activity" src="https://img.shields.io/github/commit-activity/m/Open-Source-Biometric-Quality-Framework/bqInsights">
    <img alt="GitHub Downloads (all assets, all releases)" src="https://img.shields.io/github/downloads/Open-Source-Biometric-Quality-Framework/bqInsights/total">
    <img alt="GitHub" src="https://img.shields.io/github/license/Open-Source-Biometric-Quality-Framework/bqInsights">

    An AI-powered desktop application to work with the OpenBQ CLI outputs.

<!-- + __[Desktop](https://github.com/Open-Source-Biometric-Quality-Framework/bqConnect-Desktop)__

    <img alt="GitHub tag (latest by date)" src="https://img.shields.io/github/v/tag/Open-Source-Biometric-Quality-Framework/bqConnect-Desktop">
    <img alt="GitHub last commit" src="https://img.shields.io/github/last-commit/Open-Source-Biometric-Quality-Framework/bqConnect-Desktop">
    <img alt="GitHub issues" src="https://img.shields.io/github/issues-raw/Open-Source-Biometric-Quality-Framework/bqConnect-Desktop">
    <img alt="GitHub commit activity" src="https://img.shields.io/github/commit-activity/m/Open-Source-Biometric-Quality-Framework/bqConnect-Desktop">
    <img alt="GitHub" src="https://img.shields.io/github/license/Open-Source-Biometric-Quality-Framework/bqConnect-Desktop">

    An easy to use desktop application to work with the openbq services. -->

## Roadmap

Coming soon 🚀

<!-- - [x] Face image analysis module
- [x] Fingerprint image analysis module
- [x] Iris image analysis module
- [x] Speech audio file analysis module
- [x] Result EDA reporting feature
- [x] Image formating feature as preprocess
- [x] Image resizing feature as preprocess
- [x] [OFIQ](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Freie-Software/OFIQ/OFIQ_node.html) processing engine for face modality
- [x] ARM CPU support
- [ ] Ray cluster based distributed processing for CLI and API
- [ ] Duplicates removal feature for output
- [ ] Identity removal feature as preprocess
- [ ] Document image quality check for face modality
- [ ] Contact lens detection feature for face modality
- [ ] Face liveness detection feature for face modality
- [ ] NFIQ1 as alternative fingerprint processing engine
- [ ] Morphing detection
- [ ] Spoofing detection
- [ ] Iris PAD detection
- [ ] GPU acceleration

[More](https://docs.openbq.io/roadmap) -->

---

{: .highlight }
> Please [contact us](http://docs.openbq.io/about/#about-us) if you'd like more information.
