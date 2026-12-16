# Molecular maps based on broadly learned knowledge-based representations

Arranges 1,456 molecular descriptors, spanning thirteen constitutional, physicochemical and topological classes, onto a 37 by 37 grid whose layout follows how the descriptors correlate across 8.5 million PubChem molecules, so chemically related quantities occupy neighbouring cells and a convolution filter sees coherent information. Shen and colleagues built it as a drop-in input for image models rather than for direct reading. Ersilia sums the thirteen descriptor-class channels into one flattened map, so individual values are channel sums and mean little in isolation.

This model was incorporated on 2022-08-25.
Last packaged on 2026-11-13.

## Information
### Identifiers
- **Ersilia Identifier:** `eos6m4j`
- **Slug:** `bidd-molmap-desc`

### Domain
- **Task:** `Representation`
- **Subtask:** `Featurization`
- **Biomedical Area:** `Any`
- **Target Organism:** `Any`
- **Tags:** `Descriptor`

### Input
- **Input:** `Compound`
- **Input Dimension:** `1`

### Output
- **Output Dimension:** `1369`
- **Output Consistency:** `Fixed`
- **Interpretation:** 1,369 cells of a 37 by 37 descriptor map, positioned so that correlated descriptors sit together.

Below are the **Output Columns** of the model:
| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| feat_0000 | float | high | Descriptor VE1_Dzse (Matrix group) min-max scaled to 0-1 |
| feat_0001 | float | high | Descriptor SpMAD_DzZ (Matrix group) min-max scaled to 0-1 |
| feat_0002 | float | high | Descriptor SpMAD_Dzm (Matrix group) min-max scaled to 0-1 |
| feat_0003 | float | high | Descriptor SpMAD_Dzpe (Matrix group) min-max scaled to 0-1 |
| feat_0004 | float | high | Descriptor SpMAD_Dzare (Matrix group) min-max scaled to 0-1 |
| feat_0005 | float | high | Descriptor SpMAD_Dzp (Matrix group) min-max scaled to 0-1 |
| feat_0006 | float | high | Descriptor SpMAD_Dzv (Matrix group) min-max scaled to 0-1 |
| feat_0007 | float | high | Descriptor SpMAD_Dzi (Matrix group) min-max scaled to 0-1 |
| feat_0008 | float | high | Descriptor MAXsssP (Estate group) min-max scaled to 0-1 |
| feat_0009 | float | high | Descriptor MINsssP (Estate group) min-max scaled to 0-1 |

_10 of 1369 columns are shown_
### Source and Deployment
- **Source:** `Local`
- **Source Type:** `External`
- **DockerHub**: [https://hub.docker.com/r/ersiliaos/eos6m4j](https://hub.docker.com/r/ersiliaos/eos6m4j)
- **Docker Architecture:** `AMD64`
- **S3 Storage**: [https://ersilia-models-zipped.s3.eu-central-1.amazonaws.com/eos6m4j.zip](https://ersilia-models-zipped.s3.eu-central-1.amazonaws.com/eos6m4j.zip)
- **Apptainer**: [https://models-sif.s3.eu-north-1.amazonaws.com/eos6m4j_v2.sif](https://models-sif.s3.eu-north-1.amazonaws.com/eos6m4j_v2.sif)

### Resource Consumption
- **Model Size (Mb):** `114`
- **Environment Size (Mb):** `1086`
- **Image Size (Mb):** `469.16`

**Computational Performance (seconds):**
- 10 inputs: `40.36`
- 100 inputs: `40.19`
- 10000 inputs: `1407.63`

### References
- **Source Code**: [https://github.com/shenwanxiang/bidd-molmap](https://github.com/shenwanxiang/bidd-molmap)
- **Publication**: [https://doi.org/10.1038/s42256-021-00301-6](https://doi.org/10.1038/s42256-021-00301-6)
- **Publication Type:** `Peer reviewed`
- **Publication Year:** `2021`
- **Ersilia Contributor:** [miquelduranfrigola](https://github.com/miquelduranfrigola)

### License
This package is licensed under a [GPL-3.0](https://github.com/ersilia-os/ersilia/blob/master/LICENSE) license. The model contained within this package is licensed under a [MIT](LICENSE) license.

**Notice**: Ersilia grants access to models _as is_, directly from the original authors, please refer to the original code repository and/or publication if you use the model in your research.


## Use
To use this model locally, you need to have the [Ersilia CLI](https://github.com/ersilia-os/ersilia) installed.
The model can be **fetched** using the following command:
```bash
# fetch model from the Ersilia Model Hub
ersilia fetch eos6m4j
```
Then, you can **serve**, **run** and **close** the model as follows:
```bash
# serve the model
ersilia serve eos6m4j
# generate an example file
ersilia example -n 3 -f my_input.csv
# run the model
ersilia run -i my_input.csv -o my_output.csv
# close the model
ersilia close
```

## About Ersilia
The [Ersilia Open Source Initiative](https://ersilia.io) is a tech non-profit organization fueling sustainable research in the Global South.
Please [cite](https://github.com/ersilia-os/ersilia/blob/master/CITATION.cff) the Ersilia Model Hub if you've found this model to be useful. Always [let us know](https://github.com/ersilia-os/ersilia/issues) if you experience any issues while trying to run it.
If you want to contribute to our mission, consider [donating](https://www.ersilia.io/donate) to Ersilia!
