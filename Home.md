## QC and OGS generation pipeline by I5K Workspace@NAL 

Welcome to the I5KNAL_OGS wiki!

The quality control (QC) and official gene set (OGS) generation pipeline provided by the I5K Workspace@NAL incorporates two phases: (a) [QC phase](https://github.com/NAL-i5K/I5KNAL_OGS/wiki/%5BQC-phase%5D-Automated-and-manual-QC-for-formatting-errors-caused-by-manual-curation) – automated and manual QC for formatting errors caused by manual curation; and (b) [Merge phase](https://github.com/NAL-i5K/I5KNAL_OGS/wiki/Merge-phase) – integration of computationally predicted and manually curated gene models into a non-redundant official gene set. 

A prototype of the whole pipeline has been done by I5K Workspace@NAL team. However, the source codes of the prototype program is not release for public, because it incorporated several components written by programming languages other than Python. Therefore, this project will re-implement those non-python components, and expects to deliver a complete python package for OGS generation. If you have urgent needs for OGS generation, you can send queries to I5K [at] ars.usda.gov. The i5k team can help to host your data, and apply OGS generation pipeline on your data for you.

![](https://raw.githubusercontent.com/NAL-i5K/I5KNAL_OGS/I5KNAL_OGS/wiki_pic/I5KNAL_OGS_pipeline.png)