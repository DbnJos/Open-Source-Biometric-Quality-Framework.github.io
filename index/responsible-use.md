---
layout: default
title: Responsible Use
parent: Trust & Governance
nav_order: 1
permalink: /responsible-use/
---

# Responsible Use

OpenBQ measures the quality of biometric samples: face, fingerprint, iris and voice. Its scores are used to give feedback at capture time, to evaluate devices and algorithms, to curate datasets and to monitor live systems. Used carelessly, the same scores can lead to people being turned away, or to some groups being treated less fairly than others.

This page sets out how OpenBQ is intended to be used and what we expect of anyone who deploys it, whatever the setting.

## What OpenBQ is and is not

| OpenBQ is | OpenBQ is not |
|---|---|
| A tool for measuring sample quality and giving capture feedback | An identification, matching or verification system |
| A way to benchmark sensors, algorithms, operators, sites and datasets | A tool for deciding whether a person is entitled to access, a service or a benefit |
| A source of evidence for improving capture processes and data | A tool for surveillance, profiling or inferring personal characteristics |

A quality score describes a **sample**, not a **person**. A low score means that a particular capture may be harder to use. It says nothing about the person's identity, entitlement or trustworthiness.

## Where OpenBQ can be used

The principles on this page apply to every use. Each setting adds its own considerations.

| Use case | Typical use of OpenBQ | What to watch for |
|---|---|---|
| **Research and dataset curation** | Profiling datasets, filtering samples, building balanced test sets | Filtering out low-quality samples can quietly remove whole groups of people. Check the demographic balance before and after filtering. |
| **Sensor and device evaluation** | Comparing capture devices, procurement testing, conformance checks | Test with a varied group of people, not only staff or volunteers who are easy to capture. |
| **Algorithm benchmarking** | Measuring how quality affects matching performance, comparing quality algorithms | Report results by group as well as overall, and say which datasets were used. |
| **Operational monitoring** | Quality dashboards for sites, operators and devices over time | Use quality trends to improve equipment and training, not to penalise individual operators. |
| **Enrolment and capture systems** | Real-time feedback during capture (identity, civil registration, health, social protection, border, workforce or access control) | People must not be refused because of a score. See the three commitments below and the section on identity systems. |

## Our three commitments

### 1. Test thresholds across groups

Quality thresholds that work well on average can fail particular groups of people. Biometric quality is known to vary with age, occupation, health, disability, skin tone, eye colour and environmental conditions. Examples include worn fingerprints among manual workers and older people, small or developing fingerprints in children, and lighting that suits some skin tones better than others.

Whenever a threshold is used, whether to accept a capture, filter a dataset or pass a device test:

- **Evaluate on representative data:** use samples that reflect the people the system will actually serve, not only a vendor or laboratory dataset.
- **Compare outcomes across groups:** measure rejection, recapture or exclusion rates by age band and other relevant groups, where collecting that information is lawful and has been consented to.
- **Investigate gaps:** if a group is affected noticeably more often, adjust the threshold, the process or the equipment before relying on it.
- **Document the decision:** record which thresholds were chosen, what data they were tested on and the results. Review them when devices, software or the population change.

OpenBQ reports and BQInsights distributions can be used to carry out this analysis.

### 2. Keep a human fallback

A quality score should support human judgement, not replace it.

- **Guide recapture:** when a sample scores low, show the operator why (for example, poor focus, low contrast or pose) and allow a recapture.
- **Limit retries:** set a reasonable number of recapture attempts so people are not kept in a loop.
- **Allow review and override:** an operator, supervisor or analyst should be able to accept the best available sample, or overrule an automated filtering decision, and record a reason.
- **Keep an audit trail:** log overrides and exceptions so that patterns can be reviewed, and so that people are supported rather than penalised for using them.

### 3. Don't auto-exclude

No one should be refused enrolment, access or a service, or left out of a dataset or evaluation without review, because OpenBQ returned a low quality score.

- **Use exception handling:** where a biometric cannot be captured, or cannot be captured to the usual quality, record it as an exception and continue.
- **Offer another modality:** if one modality is unusable, for example fingerprints for a person with worn or missing fingers, use another such as face or iris.
- **Keep a non-biometric pathway:** where people depend on the system for access or services, have an alternative process for those who cannot provide usable biometrics.
- **Don't use scores as eligibility criteria:** do not use quality scores, alone or combined with other data, to rank, deprioritise or disqualify people.

## Using OpenBQ with identity systems

OpenBQ integrates with identity platforms such as [MOSIP](https://www.mosip.io/), where it checks sample quality during registration. Identity systems have particularly high stakes, because exclusion from an ID can mean exclusion from healthcare, education, banking and voting. When OpenBQ is used in this setting:

- **Follow the ID4D Principles:** the World Bank [Principles on Identification for Sustainable Development](https://id4d.worldbank.org/guide/1-principles) call for coverage that reaches everyone without discrimination and for lowering barriers to access.
- **Use the platform's exception process:** MOSIP's [Inclusion principle](https://docs.mosip.io/1.2.0/readme/principles/inclusion) marks a modality as an exception and captures a photograph as evidence when biometrics cannot be collected. OpenBQ quality checks should lead into that process, never block registration.
- **Configure thresholds per deployment:** registration-centre thresholds should be set and tested for the local population and devices, following commitment 1, rather than copied from another country or programme.

## Privacy and data handling

OpenBQ processes samples locally and does not send biometric data to Biometix. For what data is processed, the optional network connections and the responsibilities of deployers, see [Privacy & Data Handling](/privacy/).

## Known limitations

- **Calibration:** quality algorithms are calibrated on specific datasets and may not reflect every population, device or environment. NFIQ 2, OFIQ and BIQT each document their own scope and limitations.
- **Validity:** a quality score predicts how useful a sample is likely to be for matching, but it is not a guarantee of match performance.
- **Modality-specific factors:** fingerprint quality is affected by skin condition, age and sensor type. Face quality is affected by lighting, pose, exposure and occlusion such as headwear or glasses. Iris quality is affected by focus, eyelid occlusion and contact lenses. Voice quality is affected by background noise, microphones and language.
- **Technical limits:** see [Limitations](/cookbook/limitation.html) for processing limits such as memory use and iris image resizing.
- **Speech models:** the pretrained NISQA speech-quality model weights are licensed for non-commercial use only. See [Licensing & Dependencies](/licensing/).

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

*This page is guidance and does not constitute legal advice. Deployers should seek their own legal advice on the laws that apply to them.*
