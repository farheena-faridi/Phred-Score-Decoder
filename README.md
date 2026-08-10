# Phred Score Decoder

**An interactive Java-based Phred score decoder integrated into FastQC for interpreting sequencing quality strings and evaluating per-base sequencing quality.**

Understanding sequencing quality scores is fundamental to next-generation sequencing analysis. FASTQ files encode a quality value for every base, but these values are represented using ASCII characters rather than directly readable Phred scores.

The **Phred Score Decoder** provides an interactive way to decode these quality strings, validate their encoding, calculate corresponding Phred scores and error probabilities, and visualize sequencing quality.

## Overview

The tool connects a fundamental sequencing concept with practical NGS quality control:

```text
FASTQ Quality Character
          │
          ▼
   ASCII Validation
          │
          ▼
   Encoding Detection
          │
          ▼
    Phred Score
          │
          ▼
   Error Probability
          │
          ▼
   Quality Visualization
```

This allows users to move from the raw quality character to an interpretable measure of sequencing confidence.

## Why Phred Scores?

Every base in a FASTQ sequence is associated with a quality score representing confidence in the corresponding base call.

The Phred quality score is defined as:

```text
Q = -10 log10(Perror)
```

where `Perror` is the probability that the base call is incorrect.

The corresponding error probability is:

```text
Perror = 10^(-Q/10)
```

For example:

| Phred Score | Approx. Error Probability | Approx. Accuracy |
| ----------: | ------------------------: | ---------------: |
|          10 |                       0.1 |              90% |
|          20 |                      0.01 |              99% |
|          30 |                     0.001 |            99.9% |
|          40 |                    0.0001 |           99.99% |

These relationships make Phred scores one of the most important quality concepts in NGS data analysis.

## Key Features

* Interactive decoding of sequencing quality characters
* ASCII validation
* Support for major FASTQ quality encoding schemes
* Conversion of encoded characters into Phred scores
* Calculation of corresponding base-call error probabilities
* Quality-based visualization
* Integration with FastQC
* Java implementation
* Designed for NGS quality-control workflows

## FASTQ Quality Encoding

FASTQ files represent quality scores using ASCII characters.

Rather than storing:

```text
Q = 30
```

a FASTQ file stores an encoded character corresponding to that quality value.

The decoder helps make this transformation explicit:

```text
ASCII Character
      ↓
ASCII Value
      ↓
Phred Score
      ↓
Error Probability
```

This is particularly useful when inspecting raw sequencing data or learning how FASTQ quality encoding works.

## Integration with FastQC

The project is built around the FastQC ecosystem, a widely used tool for quality control of high-throughput sequencing data.

FastQC performs multiple quality-control analyses on FASTQ/BAM files and produces reports summarizing potential sequencing-data issues.

The Phred Score Decoder extends this environment with an interactive component focused specifically on interpreting encoded sequencing quality values.

### Project structure

```text
Phred-Score-Decoder/
├── Configuration/
├── ERR164407_fastqc/
├── Help/
├── Templates/
├── fastqc_reports/
├── lib/
├── test/
├── uk/ac/babraham/FastQC/
├── .devcontainer/
├── .github/
├── INSTALL.md
├── README.md
├── build.xml
└── run-fastqc.sh
```

The repository also contains FastQC-related source and supporting libraries required by the project.

## Example Interpretation

Suppose a sequencing quality character corresponds to a Phred score of 30.

The decoder can translate this into:

```text
Phred Score:       30
Error Probability: 0.001
Base Accuracy:     99.9%
```

This makes the meaning of an encoded FASTQ quality character immediately interpretable.

## Applications

The tool can support:

* FASTQ quality inspection
* NGS quality-control workflows
* Sequencing-data education
* Understanding ASCII-based quality encoding
* Interpretation of per-base sequencing confidence
* Debugging or investigating unusual quality strings
* Bioinformatics teaching and training

## Technical Stack

**Language:** Java

**Domain:** Bioinformatics / Next-Generation Sequencing

**Framework:** FastQC

**Core concepts:**

* FASTQ
* ASCII encoding
* Phred quality scores
* Base-call error probability
* Sequencing quality control

## Research and Educational Value

The project demonstrates how a biological data representation can be translated into an interactive computational tool.

Rather than treating FASTQ quality strings as opaque characters, the decoder exposes the relationship between:

**ASCII encoding → Phred quality → sequencing accuracy → error probability**

This provides both a practical NGS utility and a transparent way of understanding one of the fundamental representations used in sequencing data.

## Future Development

Potential extensions include:

* Automatic detection of additional FASTQ encoding variants
* Batch decoding of quality strings
* FASTQ-wide quality summarization
* Interactive per-base quality plots
* Export of decoded quality information
* Automated validation against known FASTQ datasets
* Expanded test coverage
* Integration with additional NGS quality-control workflows

## Acknowledgement

This project is developed in the context of the **FastQC** framework for sequencing quality control.

The original FastQC project is developed by the Babraham Institute and its contributors.

The purpose of this repository is to document and develop the Phred Score Decoder functionality built within that environment.

## Author

**Farheena Faridi**
MSc Bioinformatics

[GitHub](https://github.com/farheena-faridi)

## License

See the repository license files for the applicable licensing terms of FastQC and associated components.
