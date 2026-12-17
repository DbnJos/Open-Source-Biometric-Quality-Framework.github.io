---
layout: default
title: Framework
nav_order: 5
permalink: /framework/
---

# Framework

---
<details open markdown="block">
  <summary>
    Table of contents
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Project Diagram

 The OpenBQ framework consists of the [command line interface](https://github.com/Open-Source-Biometric-Quality-Framework/bqConnect-CLI), and a [desktop app](https://github.com/Open-Source-Biometric-Quality-Framework/bqinsights).

``` mermaid
---
title: OpenBQ
config:
  theme: neutral
  layout: elk
---
graph TD
  core((BQ Core Service)) --> cli(BQ Connect CLI)
  core --> gui(BQ Insights Desktop)
```


### BQ Core

The core component of OpenBQ implement various vendor algorithms, including face, fingerprint, iris and voice processing engines. 

It will analyse the input biometric files and produce the quality metrics. 

``` mermaid
---
title: BQ Core Service
config:
  theme: neutral
  layout: elk
---
graph LR
    input(Biometric files) --> core{BQ Core}
    core{BQ Core} --> face(Face)
    core{BQ Core} --> finger(Fingerprint)
    core{BQ Core} --> iris(Iris)
    core{BQ Core} --> speech(Speech)
```

### Command Line Interface

BQ Core service is exposed via command line interfaces.

``` mermaid
---
title: BQConnect CLI
config:
  theme: neutral
  layout: elk
---
graph LR
    input(Input Folder) --> cli{Command Line}
    cli --> docker[Containerised processing backend]
    docker --> report(EDA Report)
    docker --> output(CSV)
    docker --> log(Log)
```

+ The BQConnect CLI provides terminal commands to interact with bqcore service (the containerised backend application).

+ It takes a folder in your file system as input and produces the raw metrics in CSV along with a EDA report.

+ It is distributed as Docker container with a Python helper CLI frontend application.

### BQ Insights Desktop (Beta)

BQInsights provide a desktop GUI to the CLI tool above.

``` mermaid
---
title: BQInsights Desktop
config:
  theme: neutral
  layout: elk
---
graph LR
    desktop{Desktop Application}
    desktop <--> cli[BQConnect CLI]
    desktop <--> llm[Loacal AI Host]
    desktop --> od[Outlier Visualisation]
```

+ Provides desktop GUI to main functionalities of the BQ Connect CLI.

+ Provides a visualization of clustering among output data points.

+ Provides AI-powered analysis on the raw output quality metrics.

## Solution Architecture

``` mermaid
---
title: OpenBQ Core
config:
  theme: neutral
  layout: elk
---
flowchart TD
 subgraph s1["Python Package"]
    n0["Python Interface"]
    n0 --> n1["Face Engines"]
    n1 --> a1["OBQE"]
    n1 --> a2["OFIQ"]
    n1 --> a3["BIQT"]
    n0 --> n2["Iris Engine"]
    n2 --> a4["BIQT"]
    n0 --> n3["Fingerprint Engine"]
    n3 --> a5["NFIQ2"]
    n0 --> n4["Voice Engine"]
    n4 --> a6["NISQA"]
  end
```

---

``` mermaid
---
title: BQ Connect CLI
config:
  theme: neutral
  layout: elk
---
flowchart TD
  subgraph s1["Docker Container"]
    n0["OpenBQ Core"] --> n1["Ray Parallel Processing Framework"]
    n1 --> n2["Python Interface"]
  end
  s1 --> n3["Python CLI Helper"]
```

---

``` mermaid
---
title: BQ Insights Desktop
config:
  theme: neutral
  layout: elk
---
flowchart LR
  subgraph s1["BQ Insights"]
    n1["Desktop Application (Frontend)"] --> n2["BQ Connect CLI (Backend)"]
  end
```

## System Requirements

### Operating System

+ x86, ARM platform
+ Linux, Windows, macOS

> Data processing, especially local AI capability is compute-intensive, you may want to allocate more cpu/memory to the host machine for better performance and stability. For the desktop app, a dedecated GPU will significantly improve the AI performance.

## Performance Benchmark

### BQConnect CLI

Test Platform 1: 6/12 cores, x86_64, 16 GB, Ubtuntu 25.10.

| Mode | Throughput (per second) \| (per hour) \| (per day) |
| --- | --- |
| Face (OBQE) | 9.86 \| 35,496 \| 851,904 |
| Face (OFIQ) | 1.02 \| 3,672 \| 88,128 |
| Face (BIQT) | 3.75 \| 13,500 \| 323,136 |
| Fingerprint (NFIQ2) | 7.16 \| 25,776 \| 618,624 |
| Iris (BIQT) | 18.63 \| 67,068 \| 1,609,632 |
| Speech (NISQA) | 0.77 \| 2,772 \| 66,528 |

Test Platform 2: 14 cores, arm64, 64 GB macOS, 15.6.1.

| Mode | Throughput (per second) \| (per hour) \| (per day) |
| --- | --- |
| Face (OBQE) | 53.94 \| 194,184 \| 4,660,416 |
| Face (OFIQ) | 2.08 \| 7,488 \| 179,712 |
| Face (BIQT) | 8.54 \| 30,744 \| 737,856 |
| Fingerprint (NFIQ2) | 14.54 \| 52,344 \| 1,256,256 |
| Iris (BIQT) | 40.14 \| 144,504 \| 3,468,096 |
| Speech (NISQA) | 1.50 \| 5,400 \| 129,600 |

> As new quality metrics are added to the engine, the benchmarking numbers above might not reflect the project’s current status until the next full performance review.

## Dependencies

### BQ Connect CLI

| Name | Version |
| --- | --- |
| Python | 3.10 |
| mediapipe | 0.10.18 |
| torch | 2.9.0+cpu |
| ray | 2.50.1 |
| ydata-profiling | 4.9.0 |
| click | 8.2.1 |
| rich | 14.2.0 |
| psutil | 7.1.1 |
| py-cpuinfo | 9.0.0 |
| wordcloud | 1.9.2 |
| imutils | 0.5.4 |
| librosa | 0.11.0 |
| webcolors | 24.11.1 |
| wsq | 0.8 |
| OFIQ | 1.2.0 |
| NFIQ2 | 2.3.0 |
| BIQT | 84485d5 |
| NISQA | fe84f0f |

### BQ Insights Desktop (Beta)

| Name | Version |
| --- | --- |
| BQ Connect CLI | 0.2.0 |
| electron | 45.3.4 |
| rimraf | 5.0.10 |
| tar | 7.5.7 |
| typescript | 5.9.3 |
| @turf/clusters-dbscan | 7.3.1 |
| @turf/turf | 7.3.1 |
| allotment | 1.20.5 |
| als-statistics | 2.1.0 |
| density-clustering | 1.3.0 |
| embedding-atlas | 0.20.0 |
| exceljs | 4.4.0 |
| googleapis | 169.0.0 |
| llm-tools | 0.2.5 |
| lucide-react | 0.562.0 |
| mammoth | 1.11.0 |
| markdown-it | 14.1.0 |
| marked | 17.0.1 |
| ml-pca | 4.1.1 |
| node-html-markdown | 2.0.0 |
| open | 11.0.0 |
| openai | 6.16.0 |
| papaparse | 5.5.3 |
| plotly.js-dist-min | 3.4.0 |
| pptxgenjs | 4.0.1 |
| react | 18.2.0 |
| react-dom | 18.2.0 |
| react-redux | 9.2.0 |
| recharts | 2.15.4 |
| sdbscan | 0.3.3 |
| supercluster | 8.0.1 |
| turndown | 7.2.2 |
| turndown-plugin-gfm | 1.0.2 |
| yaml | 2.4.2 |
| markdown | 11.0.0 |
| pdf-lib | 1.17.1 |
| pdf-merger-js | 5.1.2 |
| markdown-it | 14.1.10 |

## Contributing

### Workflow

#### 1. Fork and clone

Fork the repository on GitHub, then clone your fork:

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
git remote add upstream https://github.com/Open-Source-Biometric-Quality-Framework/<repo-name>.git
```

#### 2. Create a branch

Always branch from the latest `main`:

```bash
git fetch upstream
git checkout -b <branch-name> upstream/main
```

Use a descriptive name, e.g. `fix/fingerprint-threshold` or `docs/install-guide`.

#### 3. Make your changes and sign off

All commits must be signed off under the [Developer Certificate of Origin](https://developercertificate.org/):

```bash
git add .
git commit -s -m "Describe your change"
```

#### 4. Push to your fork

```bash
git push -u origin <branch-name>
```

#### 5. Open a pull request

On GitHub, open a pull request from your branch to `main` in the OpenBQ repository. Describe what changed and why, and link any related issues. A maintainer will review it and may request changes before merging.

### Report Issue

Report bugs and enhancement requests as GitHub Issues in the relevant repository in the [OpenBQ GitHub organisation](https://github.com/Open-Source-Biometric-Quality-Framework).

#### Before you report

- Search existing issues to check it hasn't already been reported.
- Make sure you are using the latest version.

#### What to include

- **Title:** a short, clear summary of the problem
- **Repository and version** you are using
- **Environment:** operating system, Python version, Docker or local install
- **Steps to reproduce:** numbered steps someone else can follow
- **Expected behaviour** and **actual behaviour**
- **Logs or screenshots**, where helpful (remove any personal or biometric data first)

#### Enhancement requests

Describe the problem you want solved, your proposed solution, and any alternatives you considered.

#### Security vulnerabilities

Do not report security vulnerabilities in public issues. Email admin@openbq.io instead.

### Code of Conduct

#### Our Pledge

We as members, contributors, and leaders pledge to make participation in our
community a harassment-free experience for everyone, regardless of age, body
size, visible or invisible disability, ethnicity, sex characteristics, gender
identity and expression, level of experience, education, socio-economic status,
nationality, personal appearance, race, religion, or sexual identity
and orientation.

We pledge to act and interact in ways that contribute to an open, welcoming,
diverse, inclusive, and healthy community.

#### Our Standards

Examples of behavior that contributes to a positive environment for our
community include:

* Demonstrating empathy and kindness toward other people
* Being respectful of differing opinions, viewpoints, and experiences
* Giving and gracefully accepting constructive feedback
* Accepting responsibility and apologizing to those affected by our mistakes,
  and learning from the experience
* Focusing on what is best not just for us as individuals, but for the
  overall community

Examples of unacceptable behavior include:

* The use of sexualized language or imagery, and sexual attention or
  advances of any kind
* Trolling, insulting or derogatory comments, and personal or political attacks
* Public or private harassment
* Publishing others' private information, such as a physical or email
  address, without their explicit permission
* Other conduct which could reasonably be considered inappropriate in a
  professional setting

#### Enforcement Responsibilities

Community leaders are responsible for clarifying and enforcing our standards of
acceptable behavior and will take appropriate and fair corrective action in
response to any behavior that they deem inappropriate, threatening, offensive,
or harmful.

Community leaders have the right and responsibility to remove, edit, or reject
comments, commits, code, wiki edits, issues, and other contributions that are
not aligned to this Code of Conduct, and will communicate reasons for moderation
decisions when appropriate.

#### Scope

This Code of Conduct applies within all community spaces, and also applies when
an individual is officially representing the community in public spaces.
Examples of representing our community include using an official e-mail address,
posting via an official social media account, or acting as an appointed
representative at an online or offline event.

#### Enforcement

Instances of abusive, harassing, or otherwise unacceptable behavior may be
reported to the community leaders responsible for enforcement at
.
All complaints will be reviewed and investigated promptly and fairly.

All community leaders are obligated to respect the privacy and security of the
reporter of any incident.

#### Enforcement Guidelines

Community leaders will follow these Community Impact Guidelines in determining
the consequences for any action they deem in violation of this Code of Conduct:

##### 1. Correction

**Community Impact**: Use of inappropriate language or other behavior deemed
unprofessional or unwelcome in the community.

**Consequence**: A private, written warning from community leaders, providing
clarity around the nature of the violation and an explanation of why the
behavior was inappropriate. A public apology may be requested.

##### 2. Warning

**Community Impact**: A violation through a single incident or series
of actions.

**Consequence**: A warning with consequences for continued behavior. No
interaction with the people involved, including unsolicited interaction with
those enforcing the Code of Conduct, for a specified period of time. This
includes avoiding interactions in community spaces as well as external channels
like social media. Violating these terms may lead to a temporary or
permanent ban.

##### 3. Temporary Ban

**Community Impact**: A serious violation of community standards, including
sustained inappropriate behavior.

**Consequence**: A temporary ban from any sort of interaction or public
communication with the community for a specified period of time. No public or
private interaction with the people involved, including unsolicited interaction
with those enforcing the Code of Conduct, is allowed during this period.
Violating these terms may lead to a permanent ban.

##### 4. Permanent Ban

**Community Impact**: Demonstrating a pattern of violation of community
standards, including sustained inappropriate behavior,  harassment of an
individual, or aggression toward or disparagement of classes of individuals.

**Consequence**: A permanent ban from any sort of public interaction within
the community.

#### Attribution

This Code of Conduct is adapted from the [Contributor Covenant][homepage],
version 2.0, available at
https://www.contributor-covenant.org/version/2/0/code_of_conduct.html.

Community Impact Guidelines were inspired by [Mozilla's code of conduct
enforcement ladder](https://github.com/mozilla/diversity).

[homepage]: https://www.contributor-covenant.org

For answers to common questions about this code of conduct, see the FAQ at
https://www.contributor-covenant.org/faq. Translations are available at
https://www.contributor-covenant.org/translations.

## Trust & Governance

How Open**BQ** should be used, and how it handles biometric data.

### Responsible Use

OpenBQ assesses the quality of biometric samples: face, fingerprint, iris and voice. Its outputs can be used to provide quality information about a single biometric capture, biometric datasets, and biometric capture devices and algorithms, as well as to monitor biometric quality across systems. If used carelessly, these outputs can lead to people being turned away or to some groups being treated less fairly than others.

This page sets out how OpenBQ is intended to be used and what we expect of anyone who deploys it, whatever the setting.

#### What OpenBQ is and is not

| OpenBQ is | OpenBQ is not |
|---|---|
| A tool for measuring sample quality and providing quality outputs (scores) | An identification, matching or verification system |
| A way to benchmark sensors, algorithms, operators, sites and datasets | A tool for deciding whether a person can access a service or a benefit |
| A source of evidence for improving capture processes and data | A tool for surveillance, profiling or inferring personal characteristics |

A quality score describes a **sample**, not a **person**. A low score means that a particular capture may be harder to use. It says nothing about the person's identity, entitlement or trustworthiness.

#### Where OpenBQ can be used

Example uses cases list below. Each setting adds its own considerations.

| Use case | Typical use of OpenBQ | What to watch for |
|---|---|---|
| **Research and dataset curation** | Assessing datasets, filtering samples, building balanced test sets | Filtering out low-quality samples can quietly remove whole groups of people. Check the demographic balance before and after filtering. |
| **Sensor and device evaluation** | Comparing biometric quality of capture devices, procurement testing, conformance checks | Test with a varied group of people, not only with staff or volunteers, whose captures tend to be straightforward. |
| **Algorithm benchmarking** | Measuring how quality affects matching performance, comparing quality algorithms | Report results by group as well as overall, and say which datasets were used. |
| **Operational monitoring** | Quality dashboards for sites, devices and workflows over time | Use quality trends to improve equipment, workflow and training. |
| **Enrolment and capture systems** | Quality checks alongside enrolment and capture processes (identity, civil registration, health, social protection, border, workforce or access control) | People must not be refused because of a score. See the three commitments below and the section on identity systems. |

#### Three commitments for responsible use

##### 1. Test thresholds across groups

Quality thresholds that work well on average can fail particular groups of people. Biometric quality is known to vary with age, occupation, health, disability, skin tone, eye colour and environmental conditions. Examples include worn fingerprints among manual workers and older people, small or developing fingerprints in children, and lighting that suits some skin tones better than others.

Whenever a threshold is used, whether to accept a capture, filter a dataset or pass a device test:

- **Evaluate on representative data:** use samples that reflect the people the system will actually serve, not only a vendor or laboratory dataset.
- **Compare outcomes across groups:** measure rejection, recapture or exclusion rates by age band and other relevant groups, where collecting that information is lawful and has been consented to.
- **Investigate gaps:** if a group is affected noticeably more often, adjust the threshold, the process or the equipment before relying on it.
- **Document the decision:** record which thresholds were chosen, what data they were tested on and the results. Review them when devices, software or the population change.

OpenBQ reports and BQInsights distributions can be used to carry out this analysis.

##### 2. Keep a human fallback

A quality score should support human judgement, not replace it.

- **Guide recapture:** if a sample scores low, show the operator why (for example, poor focus, low contrast or off centre pose) as soon as the assessment is available, i.e.,  during the session where the deployment supports it, or in post-session review where it does not, and allow a recapture.
- **Limit retries:** set a reasonable number of recapture attempts, typically two or three, so people are not kept in a loop.
- **Allow review and override:** an operator, supervisor or analyst should be able to accept the best available sample, or overrule an automated filtering decision, and record a reason.
- **Keep an audit trail:** log overrides and exceptions so that patterns can be reviewed, and so that people are supported rather than penalised for using them.

##### 3. Don't auto-exclude

No one should be refused enrolment, access or a service, or left out of a dataset or evaluation, on the basis of a low biometric quality score.

- **Use exception handling:** where a biometric cannot be captured, or cannot be captured to the usual quality, record it as an exception and continue.
- **Offer another modality:** if one modality is unusable, for example fingerprints for a person with worn or missing fingers, use another such as face or iris.
- **Keep a non-biometric pathway:** where people depend on the system for access or services, have an alternative process for those who cannot provide usable biometrics.
- **Don't use scores as eligibility criteria:** do not use quality scores, alone or combined with other data, to rank, deprioritise or disqualify people.

#### Using OpenBQ with identity systems

OpenBQ is built to enable integration with any identity system. Identity systems have particularly high stakes, because digital exclusion can mean exclusion from services such as healthcare, education, banking or voting. When OpenBQ is used in this setting: 

- **Follow the ID4D Principles:** the World Bank [Principles on Identification for Sustainable Development](https://id4d.worldbank.org/guide/1-principles) call for coverage that reaches everyone without discrimination and for lowering barriers to access.
- **Use the platform's exception process:** For example, MOSIP’s [Inclusion principle](https://docs.mosip.io/1.2.0/readme/principles/inclusion) marks a modality as an exception and captures a photograph as evidence when biometrics cannot be collected. OpenBQ quality checks should lead into like processes, and never block registration.
- **Configure thresholds per deployment:** registration-centre thresholds should be set and tested for the local population and devices, following commitment 1, rather than copied from another country or programme.

## Known limitations

- **Calibration:** quality algorithms are calibrated on specific datasets and may not reflect every population, device or environment. NFIQ 2, OFIQ and BIQT each document their own scope and limitations.
- **Validity:** a quality score predicts how useful a sample is likely to be for matching, but it is not a guarantee of match performance.
- **Modality-specific factors:** Modality quality can be affected by various factors. For example: fingerprint quality – by skin condition, age and sensor type. Face quality - by lighting, pose, exposure and occlusion such as headwear or glasses. Iris quality - by focus, eyelid occlusion and contact lenses. Voice quality - background noise, microphones and language.
- **Technical limits:** see [Limitations](/cookbook/limitation.html) for processing limits such as memory use and iris image resizing.
- **Speech models:** the pretrained NISQA speech-quality model weights are licensed for non-commercial use only.

## Reporting concerns

If you see OpenBQ producing unfair outcomes for a group of people, or being used in a way that conflicts with this page, please tell us:

- Open an issue on [GitHub](https://github.com/Open-Source-Biometric-Quality-Framework)
- Email [`info@openbq.io`](mailto:info@openbq.io)

We review reports and use them to improve the software, its documentation and this guidance.

## References

- ISO/IEC 29794-1, *Biometric sample quality — Framework*
- NIST, [NFIQ 2](https://github.com/usnistgov/NFIQ2) · BSI, [OFIQ](https://github.com/BSI-OFIQ/OFIQ-Project)
- World Bank ID4D, [Principles on Identification for Sustainable Development](https://id4d.worldbank.org/guide/1-principles)
- MOSIP, [Inclusion](https://docs.mosip.io/1.2.0/readme/principles/inclusion)

## Privacy and Data Handling

OpenBQ is built on privacy-by-design principles: biometric data stays on infrastructure you control, is processed only for as long as a run takes, and is never sent to Biometix or any third party. This page explains how OpenBQ handles data, what its outputs contain, and what deployers are responsible for.

> BQInsights Desktop (Beta) is covered separately below.

### How OpenBQ handles data

- **Runs locally.** All processing happens in a Docker container on your own machine or server. OpenBQ does not upload biometric samples or results anywhere, and collects no telemetry.
- **Transient processing.** Samples are read from the folder you mount and assessed inside the container. Any temporary working copies are deleted when the run finishes, and the container is removed when it exits.
- **Samples are never copied into outputs.** OpenBQ writes only quality metrics and attributes, such as scores, measurements and detections. Images and recordings are not stored in or embedded in any output file.
- **No retention by OpenBQ.** OpenBQ keeps nothing after a run. Results are saved only in the folder you choose (see [Output]({% link cookbook/bqconnectcli.md %}#output)), and how long they are kept is the deployer's decision.

``` mermaid
---
config:
  theme: neutral
  flowchart:
    subGraphTitleMargin:
      top: 5
      bottom: 35
---
flowchart LR
    subgraph host ["Your infrastructure"]
        samples[("Biometric samples")]
        subgraph container ["OpenBQ container<br/><i>(removed after each run</i>)"]
            proc["Transient processing"]
        end
        results[("Results<br/>quality metrics only")]
    end
    samples -- "read" --> proc
    proc -- "CSV · JSON · HTML" --> results
    ext(["Biometix / third parties"])
    host -. "nothing sent" .-x ext
```

### What the outputs contain

Results are quality metrics, not biometric samples. However, some output can still be personal information:

| Output | Why it may be personal information |
|---|---|
| `file` column (every modality) | The path to each sample. File names may contain biographic information or ID numbers. |
| Face attributes (OBQE engine) | Estimated `age`, `gender`, `ethnicity`, `emotion` and `headgear_detection`. Linked to a sample, these may be sensitive personal information. |
| Reports and data tables | Built from the results CSV, so they contain the same information, and the data table links back to each sample. |

Store and share result files with the same care as the samples themselves.

{: .note }
> Estimated attributes are provided to help assess quality and capture conditions across a dataset (for example, checking whether quality differs between groups). They are estimates, not ground truth, and must not be used to identify or profile individuals.

### Use pseudonymous file names

Because results record the path to each sample, the safest approach is to remove identifying details from file names **before** running OpenBQ:

1. Rename each file to a neutral ID, e.g. `0001.jpg`, `0002.jpg`.
2. Keep the mapping between IDs and people in a separate, secured file that is not shared with the results.
3. Run OpenBQ on the renamed files.

Results can still be matched back to individuals when needed, using the mapping file, while the result files themselves contain no names or ID numbers.


### Configuration and models

Apart from your samples, OpenBQ uses only files bundled in its Docker image. None of these contain personal information, and OpenBQ downloads nothing at runtime.

| Import | What it is | Contains personal information? |
|---|---|---|
| OBQE models (`selfie_segmenter.tflite`, `hair_segmenter.tflite`, `haarcascade_smile.xml`) | Pre-trained models for background, hair and smile detection | No, model weights only |
| OFIQ configuration (`ofiq_config.jaxn`) and models | OFIQ engine settings and quality models | No |
| NISQA weights (`nisqa.tar`, `nisqa_tts.tar`) | Speech quality model weights | No |
| NFIQ2 and BIQT | Built into the engines | No |
| Built-in thresholds | Fixed values in the code, e.g. face detection confidence (0.7) | No |
| Your command-line settings | `--query`, `--config`, `--type` and other options | Only what you enter; used for that run and not stored |

### Deployer responsibilities

OpenBQ is a tool, not a service: Biometix never receives or processes your data. The organisation that deploys OpenBQ is the data controller and keeps full ownership, control and responsibility for compliance, including:

- **Lawful basis and consent** for collecting and assessing biometric samples
- **Notices** to the people whose samples are assessed
- **Access, correction and deletion requests** from those people
- **Security and retention** of samples and result files
- **Use of results**, including any decisions made from quality scores or estimated attributes


### Optional AI features (BQ Insights Desktop)

The built-in AI assistant in bqInsights Desktop runs locally with [Ollama](https://ollama.com/) by default, so nothing leaves your computer. If you choose OpenAI or Claude as the AI provider instead, any data you send to the assistant is processed by that provider under its own terms. If you don't need AI features, you can leave them switched off.

{: .warning }
> **External AI providers send your data outside your systems.** If you choose OpenAI or Claude as the AI provider, anything you send to the assistant, including quality results, file names and estimated attributes, leaves your infrastructure and is processed by that provider under its own terms. Do not use an external provider for data you aren't permitted to share with a third party. Use the local Ollama option instead.

## Licensing

OpenBQ licensed under the Mozilla Public License 2.0

Permissions of this weak copyleft license are conditioned on making available source code of licensed files and modifications of those files under the same license (or in certain cases, one of the GNU licenses). Copyright and license notices must be preserved. Contributors provide an express grant of patent rights. However, a larger work using the licensed work may be distributed under different terms and without source code for files added in the larger work.

<sub>Credit: [Mozilla Public License 2.0](https://choosealicense.com/licenses/mpl-2.0/) via [choosealicense.com](https://choosealicense.com), used under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).</sub>

---

### Sample Testing Data

#### Face Sample Image

- Labeled Faces in the Wild: A Database for Studying Face Recognition in Unconstrained Environments. Gary B. Huang, Manu Ramesh, Tamara Berg, and Erik Learned-Miller. University of Massachusetts, Amherst, Technical Report 07-49, October, 2007.

#### Fingerprint Sample Image

- Cappelli, R., Maio, D., and Maltoni, D. SFinGe: An Approach to Synthetic Fingerprint Generation, International Workshop on Biometric Technologies, 2004. (Demo software available at http://biolab.csr.unibo.it/research.asp?organize=Activities&select=&selObj=12&pathSubj=111%7C%7C12& ).

#### Iris Sample Image

- https://www.kaggle.com/datasets/naureenmohammad/mmu-iris-dataset

#### Speech Sample File

- https://www.americanrhetoric.com/speeches/joebidenafghanistanwithdrawal.htm

{: .disclaimer }
This page is guidance only and does not constitute legal advice. Deployers of OpenBQ should seek their own legal advice on the laws that apply to them.