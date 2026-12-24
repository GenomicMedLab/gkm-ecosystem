# Wagner Lab tools in the GKM ecosystem

The right column adds three Wagner Lab tools to the [GKM ecosystem diagram](../projects.drawio.svg).

See [GKM software adoption and interoperability](../implementers/README.md).

[![GKM dependencies with Variation Normalizer, Cool-Seq-Tool, and agct highlighted in green](./projects.drawio.svg)](./projects.drawio.svg)

[Open the full-size diagram](./projects.drawio.svg). Arrows point to
dependencies. The arrow from AnyVar to Cool-Seq-Tool applies only when
[variant projection](https://anyvar.readthedocs.io/en/latest/features.html#variant-projection)
is enabled. Some direct dependencies are omitted for clarity.

## Variation Normalizer

[Variation Normalizer](https://github.com/cancervariants/variation-normalization)
translates free-text variant descriptions, HGVS expressions, and
gnomAD-style VCF records into
[VRS](../README.md#vrs-python) objects. It also builds [Cat-VRS](../README.md#cat-vrs-python)
Canonical Alleles and Protein Sequence Consequences (PSC).

Normalization to a preferred representation uses liftover to GRCh38 and
Cool-Seq-Tool's transcript selection algorithm. It prioritizes MANE Select,
then MANE Plus Clinical, then the longest compatible remaining transcript.

Submit a description through the [REST API](https://normalize.cancervariants.org/variation)
or use the [Python library](https://cancervariants.github.io/variation-normalization/).

## Cool-Seq-Tool

[Cool-Seq-Tool](https://github.com/GenomicMedLab/cool-seq-tool)
(Common Operations On Lots-Of Sequences Tool) provides a Python API for
looking up transcripts by gene name, retrieving MANE transcript records,
and querying transcript alignments from [UTA](../README.md#universal-transcript-archive-uta).
It extends [SeqRepo](../README.md#seqrepo) with methods for fetching
sequence intervals and translating between sequence identifiers.

Cool-Seq-Tool uses these data to [select a representative transcript](https://coolseqtool.readthedocs.io/stable/transcript_selection.html)
and map positions across reference sequences, transcripts, and annotation
layers. For example, AnyVar uses these mappings to link a genomic allele
to its transcript representation and protein consequence.

See the [mapping examples](https://coolseqtool.readthedocs.io/stable/usage.html).

## agct

[agct (Another Genome Conversion Tool)](https://github.com/GenomicMedLab/agct)
uses chain files to map positions between genome assemblies. Cool-Seq-Tool
uses agct when a position needs to move from one assembly to another,
for example from GRCh37 to GRCh38. This step is called *liftover*.
