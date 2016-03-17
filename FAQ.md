### What kind of errors can be detected by gff-QC.py?
Currently, ~50 types of formatting errors can be detected. Errors are detected by reviewing three types of feature sets in a GFF3 file, and thus are grouped into three categories (Error category – feature type): 
* Intra-model errors (Ema) – multiple features within a model
* Inter-model errors (Emr) – multiple features across models
* Single feature errors (Esf) – each single feature.

Please view the wike page of [QC phase](https://github.com/NAL-i5K/I5KNAL_OGS/wiki/QC-phase) for the full list of the detected error types.