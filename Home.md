**Welcome to the phaseRB wiki!**

**`phaseRB` is a python application to phase haplotype blocks using ReadBackPhasing method.** This tools forms the first part of the `phaseIT` pipeline.
  - This tool is a part of genome wide haplotype phasing, but doesn't run full genome wide haplotype at this step. But it actually produces short to medium sized haplotype blocks for a given sample. When short haplotype blocks are produced for several samples,for example: mom,dad and child (trio based), or several samples from one population or species (population based), this short haplotype blocks are then used together to produce long haplotypes and/or possibly genome wide haplotypes for a sample of interest by looking into LD patterns across other samples.
 
**Requires:** Sample BAM, and VCF file in gzipped format along with it's tabix index file.
***
## Happy Phasing !

<br>
<br>
