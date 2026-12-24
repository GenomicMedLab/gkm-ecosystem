# GA4GH Genomic Knowledge Model (GKM) software ecosystem

The [Genomic Knowledge Model (GKM)](https://ga4gh.github.io/gkm-starter-kit/latest/about/)
is a family of standards developed by the Global Alliance for Genomics and
Health (GA4GH) through its [Genomic Knowledge Standards (GKS) Work Stream](https://www.ga4gh.org/work_stream/genomic-knowledge-standards-gks-work-stream/).
These standards define how to represent genomic variants and link them to
interpretations, supporting evidence, and study results.

This guide introduces the GKM software ecosystem. It follows the diagram
from the bottom up, starting with reference sequences and building toward
the applications that exchange and query genomic knowledge.

See also the [expanded diagram with Wagner Lab tools](./wagner-lab/README.md)
and [GKM software adoption and interoperability](./implementers/README.md).

[![Dependencies among the GKM Toolkit, AnyVerse services, Python reference implementations, and biocommons tools](./projects.drawio.svg)](./projects.drawio.svg)

[Open the full-size diagram](./projects.drawio.svg). Arrows point from
each tool to its dependencies. The diagram omits some direct links where
another path connects the same projects.

## Reference data and sequence tools

The biocommons tools help applications identify the reference sequence
in a variant description and locate the change on that sequence.

### bioutils

[bioutils](https://github.com/biocommons/bioutils) is a Python library for
parsing sequence accessions, normalizing alleles, and computing sequence
digests. A digest identifies a sequence by its content, so identical
sequences have the same digest even when their accessions differ.

### SeqRepo

[SeqRepo](https://github.com/biocommons/seqrepo) is a reference sequence
database. It uses bioutils to compute sequence digests and associates
each sequence with its known aliases. Applications can fetch reference
bases by accession and interval using the Python API or the
[SeqRepo REST service](https://github.com/biocommons/seqrepo-rest-service).

### Universal Transcript Archive (UTA)

[UTA](https://github.com/biocommons/uta) is a PostgreSQL database of
transcript models and their alignments to genome assemblies. Its transcript
models record where the coding region begins and ends. Those boundaries
matter because coding positions count from the start codon, while
transcript positions count from the start of the transcript.

### hgvs

The [hgvs](https://github.com/biocommons/hgvs) Python library parses,
validates, and normalizes HGVS expressions. It can fetch reference bases
from SeqRepo. Its
[coordinate mapper](https://hgvs.readthedocs.io/en/stable/key_concepts.html#variant-mapping-tools)
uses the coding boundaries from UTA to convert between coding and
transcript-relative positions on the same transcript.

## Python reference implementations

The [Python reference implementations](https://ga4gh.github.io/gkm-starter-kit/latest/tools/reference-implementations/)
let applications construct, read, and validate GKM objects. The models
build on one another, from a change on a reference sequence to a category
of variants and the evidence supporting an interpretation.

### VRS-Python

[VRS-Python](https://github.com/ga4gh/vrs-python) implements GKM-Core and
the Variation Representation Specification (VRS). Its allele translator
uses hgvs to interpret HGVS expressions and SeqRepo to check reference
bases. It converts between VRS alleles and HGVS or SPDI expressions and
also accepts gnomAD-style VCF input.

VRS-Python normalizes alleles so that equivalent descriptions on the same
reference sequence yield the same [VRS identifier](https://ga4gh.github.io/vrs-python/latest/api/identifiers-and-digests/).
An allele identifier accounts for the reference sequence, the location,
and the change. Applications can compute it independently, so a pipeline
can annotate a VCF with identifiers that another system can use for lookup.

### Cat-VRS-Python

[Cat-VRS-Python](https://github.com/ga4gh/cat-vrs-python) implements the
Categorical Variation Representation Specification (Cat-VRS). It defines
categories through constraints on the properties variants share. This lets
a knowledgebase attach one interpretation to a group of alleles while
preserving each allele's VRS identifier.

### VA-Spec-Python

[VA-Spec-Python](https://github.com/ga4gh/va-spec-python) implements the
Variant Annotation Specification (VA-Spec). Its models link statements
about VRS or Cat-VRS variants to supporting evidence and study results.
A client can follow those links to determine which variants an
interpretation covers and what evidence supports it.

## Applications and services

The same GKM models support two ways to share data. A publisher can
distribute a bundle of linked records for local use or host a service
that answers queries against its own data.

### GKM Toolkit

The [GKM Toolkit](https://ga4gh.github.io/gkm-starter-kit/latest/tools/gkm-toolkit/)
is a Python library for working with published GKM bundles. A bundle
packages related records and their schemas for exchange between systems.

The Toolkit selects a model from the three reference implementations
based on each record's type. It resolves links between records so that
applications can navigate from a classification to the variant and
evidence it references, then export the records they need.

The [Toolkit source](https://github.com/ga4gh/gkm-starter-kit) is part of
the [GKM Starter Kit](https://ga4gh.github.io/gkm-starter-kit/latest/).

### AnyVerse services

AnyVerse services share a common approach to variant registration.
Sites manage their own data, and clients use VRS identifiers to match
variants across sites.

#### AnyVar

[AnyVar](https://github.com/ga4gh/anyvar) is a self-hosted variant registry.
It uses VRS-Python to translate and normalize incoming variant descriptions.
Applications can register variants, look them up by identifier or expression,
and search by genomic region through the
[Python library or REST API](https://anyvar.readthedocs.io/en/latest/).

AnyVar extends Cat-VRS models for canonical alleles and protein sequence
consequences. Clients can use a member allele to find the registered
categories it belongs to. Optional
[variant projection](https://anyvar.readthedocs.io/en/latest/features.html#variant-projection)
uses [Cool-Seq-Tool](./wagner-lab/README.md#cool-seq-tool) to link genomic
alleles to transcript and protein representations.

#### AnyVLM

[AnyVLM](https://github.com/ga4gh/anyvlm) implements the
[GA4GH Variant-Level Matching (VLM) API](https://www.ga4gh.org/gif_project/federated-variant-level-matching-vlm-project/).
It lets rare disease researchers query participating sites to find out
which cohorts contain an allele of interest.

AnyVLM registers variants from VCF files with AnyVar through Python or
REST. It uses the `CohortAlleleFrequencyStudyResult` model from VA-Spec-Python
to store aggregate results locally and returns counts by zygosity.

#### AnyKB

[AnyKB](https://github.com/ga4gh/anykb) is an open-source platform for
hosting and sharing structured interpretations of cancer variants.
Each knowledgebase can publish its interpretations once through a common
API. GKS-compliant clients can query multiple sources without a custom
integration for each one.

AnyKB builds on the same AnyVar registry capabilities as AnyVLM. The arrow
to AnyVar is dashed because the integration method is unconfirmed.

## Examples and further reading

- **VRS-Python** · [Set up SeqRepo and UTA](https://ga4gh.github.io/vrs-python/latest/data-services/),
  [translate allele descriptions](https://ga4gh.github.io/vrs-python/latest/notebooks/4_Exploring_the_AlleleTranslator/),
  or [annotate a VCF](https://ga4gh.github.io/vrs-python/latest/extras/vrs-annotate/).
- **GKM Toolkit** · [Explore linked records in a CIViC bundle](https://ga4gh.github.io/gkm-starter-kit/latest/tools/gkm-toolkit/quick-start/).
- **AnyVar** · [Register and retrieve the BRAF V600E categorical variant](https://anyvar.readthedocs.io/en/latest/usage/rest_api.html#categorical-variant-registration-and-retrieval).
- **AnyVLM** · [Load a VCF and query variant counts](https://anyvlm.readthedocs.io/en/stable/usage.html).
