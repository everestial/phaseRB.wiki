**Welcome to the phaseRB wiki!**

**`phaseRB` is a python application to phase haplotype blocks using ReadBackPhasing method.** This tools forms the first part of the `phaseIT` pipeline.
  - This tool is a part of genome wide haplotype phasing, but doesn't run full genome wide haplotype at this step. But it actually produces short to medium sized haplotype blocks for a given sample. When short haplotype blocks are produced for several samples,for example: mom,dad and child (trio based), or several samples from one population or species (population based), this short haplotype blocks are then used together to produce long haplotypes and/or possibly genome wide haplotypes for a sample of interest by looking into LD patterns across other samples.
 
**Requires:** Sample BAM, and VCF file in gzipped format along with it's tabix index file.
***

<br>
<br>

# ReadBackPhasing (method:A) - using [phaseRB](https://github.com/everestial/phaseRB)

## Step 01: Compile `phaseRB`
Before `phaseRB` can be run the read variant mapper module must be compiled. This requires [Cython](http://cython.org) and can be performed with the following command: "python2.7 setup.py build_ext --inplace". **NOTE** Cython requires the package python-devel to be installed. This can be installed using a package manager using e.g. "yum install python-devel.x86_64".

<pre>
> cd phaseRB/
> python setup.py build_ext --inplace
> cd ../../
</pre>

**This will run the phaseRB through Cython compiler and creates 3 different files:**
  - `read_variant_map.c`
  - `read_variant_map.so` 
  - and folder named `build` with file `read_variant_map.o`
<br>
<br>

## Step 02: Prepare required files
phaseRB requires a sample with both BAM and VCF file. 
  - A single sample can have a single BAM or multiple BAM files; and BAMs can also be a mix of genomic and RNAseq reads. 
  - VCF file can be a single sample VCF or multisample VCF, but only one VCF input is allowed. And, there should be a matching sample name between BAM and VCF.

**Find the name in the BAM file (Optional):**  
By mining the BAM header that has `SM` tag.
<pre>
$ samtools view -H Example/ms01e.test.bam | grep &apos;@RG&apos;
<font color="#EF2929"><b>@RG</b></font>	ID:TTAGGC	LB:F1_hybrid	PL:Illumina	SM:ms01e	PU:C4AM3ACXX
</pre>

<br>

**Gzip the VCF file (Optional):**
<pre>
$ bgzip -f Example/test.vcf
$ tabix -f Example/test.vcf.gz
</pre>

Now, the VCF file should be ready for RBphasing.

<br>
<br>

## Step 03: Run ReadBackPhasing

*Note: 
  - **phaseRB** comes with lots of optional flags, because the code was borrowed from `phaser` and was optimized for RBphasing, memory usage and multisample. I am not going into too much technical details, but for RBphasing purpose we are just going to use following flags: `mapq, --baseq, --paired_end, --id_separator, --pass_only`. 
  - Also, `mapq` and `baseq` may be ignored or kept at minimal if your BAM has already been pre-filtered.
  - We are also ignoring `--gw_phase_vcf` and other flags associated with it because we are not interested in phasing `GT` at the moment, rather we only want short/medium size phased blocks which are kept separate using a unique index value. When **`phaseRB`** creates a phased VCF output the **`FORMAT`** field tag **`PG`** represents the phased genotype state and **`PI`** represents the unique index of that block.

Now, we can run readbackphasing for any individual using the BAM and VCF file. You may follow one or more of the given methods below and use the Example file that comes with [**`phaseRB/Examples`**](https://github.com/everestial/phaseRB/tree/master/Example) to see how **phaserRB** works.


### Single sample mode:

<pre>
$ python phaser.py --bam Example/ms01e.test.bam --vcf Example/test.vcf.gz --sample ms01e --o Example/ms01e_PhaseRB/ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0

##################################################
              Welcome to phASER v1.0.1
  Author: Stephane Castel (scastel@nygenome.org)
  Updated by: Bishwa K. Giri (bkgiri@uncg.edu)
##################################################

Running phaseRB in single sample mode.
#1. Loading heterozygous variants into intervals...
Running phaserRB in single sample mode.

###############################################
Processing sample named ms01e
    using all the chromosomes ...
    processing VCF...
    Memory efficient mode is deactivated.
    If RAM is limited the process in memory efficient mode using the flag &quot;--process_slow&quot;.
     creating variant mapping table...
          43 heterozygous sites being used for phasing (0 filtered, 2 indels excluded, 45 unphased)

#2. Retrieving reads that overlap heterozygous sites...
     file: Example/ms01e.test.bam
          minimum mapq: 40
          mapping reads to variants...
               completed chromosome 3...
               completed chromosome 2...
          processing mapped reads...
          using alignment score cutoff of 161
          retrieved 2369 reads
#3. Identifying connected variants...
     calculating sequencing noise level...
     sequencing noise level estimated at 0.000211
     creating read sets...
     generating read connectivity map...
     testing variant connections versus noise...
     0 variant connections dropped because of conflicting configurations (threshold = 0.010000)
     43 variants covered by at least 1 read
#4. Identifying haplotype blocks...
#5. Phasing blocks...
#6. Outputting haplotypes...
#7. Outputting phased VCF...
     GT field is not being updated with phASER genome wide phase. This can be changed using the --gw_phase_vcf argument.
     Compressing and tabix indexing output VCF...

     COMPLETED using 2369 reads in 0 seconds using 1 threads
     PHASED  40 of 43 all variants (= 0.930233) with at least one other variant
     GENOME WIDE PHASED  0 of 45 unphased variants (= 0.000000)
     GENOME WIDE PHASE CORRECTED  0 of 43 variants (= 0.000000)
     Global maximum memory usage: 55.34 (mb)

COMPLETED ReadBackPhasing of sample named ms01e in 00:00:00 minutes.

The End :)  :)
</pre>

<br>

**To include indels in RBphasing**
<pre>$ python phaser.py --bam Example/ms01e.test.bam --vcf Example/test.vcf.gz --sample ms01e --o Example/ms01e_PhaseRB/ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 --include_indels 1
</pre>

<br>

**To use only one chromosome**
<pre>$ python phaser.py --bam Example/ms01e.test.bam --vcf Example/test.vcf.gz --sample ms01e --o Example/ms01e_PhaseRB/ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 --chr 2
</pre>

<br>
<br>

### Single sample with multiple BAMs mode:

Sometimes you may have multiple bams for the same single sample, eg. from different sequencing runs, methods (like Illumina and PacBio), or BAM from both genome and RNAseq reads. In that case multiple BAMs can be provided together as comma separated file. **BAM from two different samples should not be used.**

<pre>
$ python phaser.py --bam Example/ms01e.test02.bam,Example/ms01e.test.bam --vcf Example/test.vcf.gz --sample ms01e --o Example/ms01e_PhaseRB/ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0

##################################################
              Welcome to phASER v1.0.1
  Author: Stephane Castel (scastel@nygenome.org)
  Updated by: Bishwa K. Giri (bkgiri@uncg.edu)
##################################################

Running phaseRB in single sample mode.
#1. Loading heterozygous variants into intervals...
Running phaserRB in single sample mode.

###############################################
Processing sample named ms01e
    using all the chromosomes ...
    processing VCF...
    Memory efficient mode is deactivated.
    If RAM is limited the process in memory efficient mode using the flag &quot;--process_slow&quot;.
     creating variant mapping table...
          43 heterozygous sites being used for phasing (0 filtered, 2 indels excluded, 45 unphased)

#2. Retrieving reads that overlap heterozygous sites...
     file: Example/ms01e.test02.bam
          minimum mapq: 40
          mapping reads to variants...
               completed chromosome 3...
               completed chromosome 2...
          processing mapped reads...
          using alignment score cutoff of 161
          retrieved 2369 reads
     file: Example/ms01e.test.bam
          minimum mapq: 40
          mapping reads to variants...
               completed chromosome 3...
               completed chromosome 2...
          processing mapped reads...
          using alignment score cutoff of 161
          retrieved 2369 reads
#3. Identifying connected variants...
     calculating sequencing noise level...
     sequencing noise level estimated at 0.000211
     creating read sets...
     generating read connectivity map...
     testing variant connections versus noise...
     0 variant connections dropped because of conflicting configurations (threshold = 0.010000)
     43 variants covered by at least 1 read
#4. Identifying haplotype blocks...
#5. Phasing blocks...
#6. Outputting haplotypes...
#7. Outputting phased VCF...
     GT field is not being updated with phASER genome wide phase. This can be changed using the --gw_phase_vcf argument.
     Compressing and tabix indexing output VCF...

     COMPLETED using 4738 reads in 0 seconds using 1 threads
     PHASED  40 of 43 all variants (= 0.930233) with at least one other variant
     GENOME WIDE PHASED  0 of 45 unphased variants (= 0.000000)
     GENOME WIDE PHASE CORRECTED  0 of 43 variants (= 0.000000)
     Global maximum memory usage: 56.62 (mb)

COMPLETED ReadBackPhasing of sample named ms01e in 00:00:00 minutes.

The End :)  :)
</pre>

<br>
<br>

### RBphasing in memory efficient mode:**  

  - Requires flag `--process_slow 1`.

If there are numerous scaffolds (or chromosomes) or if your don't have as much memory to load all the aligned BAM reads onto memory, you may process phaser in a memory efficient mode using the flag `--process_slow 1`. This allows you to process BAM for each chromosome separately by putting it on a queue. **Actually, if RAM is limited, running memory efficient mode is way faster than not, where input BAM file >= 1/2 available RAM memory.**

<pre>
$ python phaser.py --bam Example/ms01e.test.bam --vcf Example/test.f1Only.vcf.gz --sample ms01e --o Example/ms01e_PhaseRB/ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 --process_slow 1

##################################################
              Welcome to phASER v1.0.1
  Author: Stephane Castel (scastel@nygenome.org)
  Updated by: Bishwa K. Giri (bkgiri@uncg.edu)
##################################################

Running phaseRB in single sample mode.
#1. Loading heterozygous variants into intervals...
Running phaserRB in single sample mode.

###############################################
Processing sample named ms01e
    using all the chromosomes ...
    processing VCF...
    ReadBackPhasing is proceeding in a memory efficient mode.
    This process runs RBphasing for each chromosome separately.
     creating variant mapping table...
          34 heterozygous sites being used for phasing (0 filtered, 2 indels excluded, 36 unphased)

#2. Retrieving reads that overlap heterozygous sites...
     file: Example/ms01e.test.bam
          minimum mapq: 40
          mapping reads to variants...
               completed chromosome 2...
          processing mapped reads...
          using alignment score cutoff of 159
          retrieved 2119 reads
#3. Identifying connected variants...
     calculating sequencing noise level...
     sequencing noise level estimated at 0.000236
     creating read sets...
     generating read connectivity map...
     testing variant connections versus noise...
     0 variant connections dropped because of conflicting configurations (threshold = 0.010000)
     34 variants covered by at least 1 read
#4. Identifying haplotype blocks...
#5. Phasing blocks...
#6. Outputting haplotypes...
#7. Outputting phased VCF...
     GT field is not being updated with phASER genome wide phase. This can be changed using the --gw_phase_vcf argument.
     Compressing and tabix indexing output VCF...

     COMPLETED using 2119 reads in 0 seconds using 1 threads
     PHASED  32 of 34 all variants (= 0.941176) with at least one other variant
     GENOME WIDE PHASED  0 of 36 unphased variants (= 0.000000)
     GENOME WIDE PHASE CORRECTED  0 of 34 variants (= 0.000000)
     Global maximum memory usage: 55.55 (mb)

     creating variant mapping table...
          9 heterozygous sites being used for phasing (0 filtered, 0 indels excluded, 9 unphased)

#2. Retrieving reads that overlap heterozygous sites...
     file: Example/ms01e.test.bam
          minimum mapq: 40
          mapping reads to variants...
               completed chromosome 3...
          processing mapped reads...
          using alignment score cutoff of 176
          retrieved 250 reads
#3. Identifying connected variants...
     calculating sequencing noise level...
     sequencing noise level estimated at 0.000000
     creating read sets...
     generating read connectivity map...
     testing variant connections versus noise...
     0 variant connections dropped because of conflicting configurations (threshold = 0.010000)
     9 variants covered by at least 1 read
#4. Identifying haplotype blocks...
#5. Phasing blocks...
#6. Outputting haplotypes...
#7. Outputting phased VCF...
     GT field is not being updated with phASER genome wide phase. This can be changed using the --gw_phase_vcf argument.
     Compressing and tabix indexing output VCF...

     COMPLETED using 250 reads in 2 seconds using 1 threads
     PHASED  8 of 9 all variants (= 0.888889) with at least one other variant
     GENOME WIDE PHASED  0 of 9 unphased variants (= 0.000000)
     GENOME WIDE PHASE CORRECTED  0 of 9 variants (= 0.000000)
     Global maximum memory usage: 55.55 (mb)

#8. Merging the results from several contigs/chromosome ...
    - Merging splitted text files *.haplotypes.txt into one file for the given sample &quot;ms01e&quot;
    - Merging splitted text files *.haplotypic_counts.txt into one file for the given sample &quot;ms01e&quot;
    - Concatenating splitted VCFs for sample &quot;ms01e&quot;
    - Merging splitted text files *.variant_connections.txt into one file for the given sample &quot;ms01e&quot;
    - Merging splitted text files *.allele_config.txt into one file for the given sample &quot;ms01e&quot;
    - Merging splitted text files *.allelic_counts.txt into one file for the given sample &quot;ms01e&quot;

COMPLETED ReadBackPhasing of sample named ms01e in 00:00:03 minutes.

The End :)  :)
</pre>

<br>
<br>

### Running haplotype phasing in all/multi sample mode:

Requires following extra flags: 
  - `--multi_sample` : use **1** (to include all the samples) or provide comma separated sample names.
  - `--multi_bam` : provide bam names with matching path for all the sample except at **#** to indicate sample name.
  - `--o` : provide output prefix with matching path for all the sample except at **#** to indicate sample name.
  - `--merged_vcf` : output name prefix for the merged VCF of the multiple samples.
  - *Note: you may use `--process_slow` with in multi/all sample mode if need be.

**Run RBphasing on all the samples in multi-sample VCFs**
  - make sure that all the samples in the VCF has the BAM file in appropriate path.
  - The BAM and output prefix should have matching pattern except for the sample name.

<pre>
$ python phaser.py --multi_bam Example/#.test.bam --vcf Example/test.f1Only.vcf.gz --multi_sample 1 --o Example/PhaseRB_multiSamples/#.phased --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 --merged_vcf Example/PhaseRB_multiSamples/allsample.phased.merged
</pre>

<br>

**Run RBphasing on few multiple samples**
  - provide comma separated sample names.
  - can also raise memory efficient mode with the flag `--process_slow 1`.

<pre>
python phaser.py --multi_bam Example/#.test.bam --vcf Example/test.f1Only.vcf.gz --multi_sample ms01e,ms02g --o Example/PhaseRB_multiSamples/#.phased --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 --process_slow 1 --merged_vcf Example/PhaseRB_multiSamples/allsample.phased.merged
</pre>

<br>
<br>

## Expected Output: 
All, the above RBphasing method produces RBphased VCF for the sample of interest. The `PG` denotes the phased genotype and `PI` denotes the unique block index that phased genotype belongs to. 

**A small snippet of single sample RBphased VCF:**
```
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	ms01e
2	14690003	.	A	G	.	.	AC=2;AN=8	GT:PG:PB:PI:PW:PC:PM	1/0:1|0:2-14690003-A-G,2-14690020-G-C,2-14690081-G-T,2-14690177-T-C:2:|:0.5:0
2	14690020	.	G	C	.	.	AC=4;AN=8	GT:PG:PB:PI:PW:PC:PM	1/0:1|0:2-14690003-A-G,2-14690020-G-C,2-14690081-G-T,2-14690177-T-C:2:|:0.5:0
2	14690081	.	G	T	.	.	AC=4;AN=8	GT:PG:PB:PI:PW:PC:PM	0/1:0|1:2-14690003-A-G,2-14690020-G-C,2-14690081-G-T,2-14690177-T-C:2:|:0.5:0
2	14690931	.	T	A	.	.	AC=3;AN=8	GT:PG:PB:PI:PW:PC:PM	0/1:0|1:2-14690931-T-A,2-14690964-T-A,2-14691009-A-T:3:|:0.5:0
2	14690964	.	T	A	.	.	AC=3;AN=6	GT:PG:PB:PI:PW:PC:PM	0/1:0|1:2-14690931-T-A,2-14690964-T-A,2-14691009-A-T:3:|:0.5:0
2	14691009	.	A	T	.	.	AC=3;AN=6	GT:PG:PB:PI:PW:PC:PM	0/1:0|1:2-14690931-T-A,2-14690964-T-A,2-14691009-A-T:3:|:0.5:0
2	14691060	.	G	GAT	.	.	AC=1;AN=4	GT:PG:PB:PI:PW:PC:PM	1/0:0/1:.:.:1/0:.:.
2	14691063	.	A	ATT	.	.	AC=0;AN=4	GT:PG:PB:PI:PW:PC:PM	0/0:0/0:.:.:0/0:.:.
2	14691152	.	T	A	.	.	AC=1;AN=6	GT:PG:PB:PI:PW:PC:PM	0/1:0|1:2-14691152-T-A,2-14691164-A-T:5:|:0.5:0
2	14691164	.	A	T	.	.	AC=1;AN=6	GT:PG:PB:PI:PW:PC:PM	0/1:0|1:2-14691152-T-A,2-14691164-A-T:5:|:0.5:0

```
<br>

**Interpreting the RBphase blocks:**
  - The meaningful results are SAMPLE level PI (phase index) and PG (phase genotype) field values from FORMAT field.
  - You can see that in the above single sample VCF we have 3 different phased haplotype blocks i.e 2,3 and 5. 
  - Block-2 covers the variant at position 14690003, 14690020, 14690081 and same for other two blocks
  - So, the heterogenous and hybrid genome will have longer RBphased blocks due to higher heterozygous genotype.
<br>

**Quality Checks:** [phaseRB](https://github.com/everestial/phaseRB) also produces other text outputs. Those file won't be used downstream but can be used to check the quality of ReadBackPhasing. This quality checks can be mainly done by comparing the output of **`sample/s`.haplotypes.txt** or **HAPLOTYPE file** with the visual alignment of the BAM reads on [IGB](http://bioviz.org/), [IGV](https://software.broadinstitute.org/software/igv/) or other platforms of your choice.

**This is where the role of phaseRB ends.** The next step is to join the haplotype blocks in proper configuration. This job is now handled by **`phaseExtender`** and **`phaseStitcher`**. But, before we proceed even further we will convert the VCF file/s to HAPLOTYPE file/s.
<br>
<br>

## Preparation of HAPLOTYPE file
**Before we do further haplotype phase extension we convert VCF information into HAPLOTYPE file.** This is done so only relevant information are loaded into haplotype phasing. Also, it is visually appealing to view only required information.

**The above RBphased haplotype can be converted into HAPLOTYPE file as:**
```
CHROM    POS    REF    ALT    ms01e:PI    ms01e:PG    ms01e:PG_al
2	14690003	A	G	2	1|0	G|A
2	14690020	G	C	2	1|0	C|G
2	14690081	G	T	2	0|1	G|T
2	14690931	T	A	3	0|1	T|A
2	14690964	T	A	3	0|1	T|A
2	14691009	A	T	3	0|1	A|T
2	14691060	G	GAT	.	.	.
2	14691063	A	ATT	.	.	.
2	14691152	T	A	5	0|1	T|A
2	14691164	A	T	5	0|1	A|T
```
*Note: **sample:PG_al** represent the IUPAC base representation of the genotype.

<br>

**If The VCF was a multisample VCF, we could create a large haplotype block as:**

```
CHROM	POS	all-alleles	ms01e:PI	ms01e:PG_al	ms02g:PI	ms02g:PG_al	ms03g:PI	ms03g:PG_al	ms04h:PI	ms04h:PG_al
2	14690003	A,G	2	G|A	.	.	5	A|G	.	.
2	14690020	G,C	2	C|G	6	C|G	5	G|C	5	G|C
2	14690081	G,T	2	G|T	6	G|T	5	T|G	5	T|G
2	14690110	A,G	.	.	6	G|A	5	A|G	5	A|G
2	14690126	A,C	.	.	6	C|A	5	A|C	5	A|C
2	14690153	C,A	.	.	6	A|C	5	C|A	5	C|A
2	14690165	C,T	.	.	6	T|C	5	C|T	5	C|T
2	14690177	T,C	2	C|T	.	.	.	.	.	.
2	14690197	C,T	.	.	6	T|C	.	.	.	.
2	14690204	C,T	.	.	6	T|C	5	C|T	5	C|T
2	14690221	A,G	.	.	6	G|A	.	.	.	.
2	14690222	G,T	.	.	6	T|G	.	.	.	.
2	14690242	A,T	.	.	6	T|A	.	.	.	.
2	14690246	T,A	.	.	6	A|T	.	.	.	.
2	14690252	A,T	.	.	6	T|A	.	.	.	.
2	14690260	A,T	.	.	6	T|A	.	.	.	.
2	14690283	T,G	.	.	6	G|T	.	.	.	.
2	14690931	T,A	3	T|A	.	.	.	.	.	.
2	14690964	T,A	3	T|A	.	.	.	.	.	.
2	14691009	A,T	3	A|T	.	.	.	.	.	.
2	14691152	T,A	5	T|A	.	.	.	.	.	.
2	14691164	A,T	5	A|T	.	.	.	.	.	.
```

**Note:**
  - I have removed the sample:PG to reduce file size.
  - And also merged REF and ALT alleles under **"all-alleles"** where the first base is REF.

<br>

**This VCF to HAPLOTYPE file conversion can be done using [`VCF-Simplify`](https://github.com/everestial/VCF-Simplify).**

**Here, I am using the longer VCF that has better coverage between samples:**
<pre>
$ python3 ~/PycharmProjects/VCF-Simplify/VCF-Simplify.py SimplifyVCF -toType haplotype -inVCF Example/allsample.phased.merged.vcf -out Example/allsample.phased.haplotype.txt

Checking required modules

VCF-Simplify: A tool to convert VCF to TABLE and/or HAPLOTYPE file and vice-versa.

Task assignment : &quot;SimplifyVCF&quot;
  - Sub Task : Convert VCF To HAPLOTYPE
Creating Haplotype file from VCF file
Reading the input vcf file Example/allsample.phased.merged.vcf
4 samples found

Skipping the header.

Reading lines in input VCF file.
contig 2 is being processed

contig 3 is being processed

elapsed time:  0.04906320571899414
</pre>
<br>

**Output:**
```
CHROM	POS	all-alleles	ms01e:PI	ms01e:PG_al	ms02g:PI	ms02g:PG_al	ms03g:PI	ms03g:PG_al	ms04h:PI	ms04h:PG_al
2	15881550	C,T	.	.	.	.	.	.	9	T|C
2	15881551	A,T	.	.	.	.	.	.	9	T|A
2	15881553	C,A	4	C|A	.	.	.	.	.	.
2	15881764	T,C	4	C|T	7	C|T	.	.	.	.
2	15881767	C,T	.	.	7	T|C	.	.	.	.
2	15881944	C,T	4	T|C	.	.	7	C|T	8	C|T
2	15881974	C,A	4	A|C	.	.	7	C|A	8	C|A
2	15881989	C,A	.	.	7	A|C	.	.	.	.
2	15882091	A,T	4	A|T	7	A|T	7	T|A	.	.
2	15882148	T,G	.	.	.	.	.	.	8	T|G
2	15882328	T,A	4	A|T	.	.	.	.	.	.
2	15882364	T,G	4	G|T	.	.	.	.	.	.
2	15882451	T,C	4	C|T	5	C|T	.	.	.	.
2	15882454	T,C	4	C|T	5	C|T	.	.	.	.
2	15882493	T,C	4	C|T	5	C|T	.	.	.	.
2	15882505	T,A	4	A|T	5	A|T	.	.	.	.
2	15882583	G,T	.	.	.	.	.	.	4	G|T
2	15882592	G,A	4	A|G	5	A|G	4	G|A	4	G|A
2	15882601	C,T	.	.	.	.	.	.	4	T|C
2	15882607	C,T	4	T|C	.	.	.	.	.	.
2	15882615	A,G	4	G|A	5	G|A	4	A|G	4	A|G
2	15882618	G,C	4	C|G	5	C|G	4	G|C	4	G|C
2	15882712	C,T	.	.	5	T|C	.	.	4	C|T
2	15882736	T,G	.	.	5	G|T	.	.	4	T|G
2	15882770	G,A	.	.	5	A|G	.	.	4	G|A
2	15882812	C,A	.	.	.	.	.	.	4	A|C
2	15882822	G,A	7	A|G	5	G|A	4	A|G	.	.
2	15883029	T,C	.	.	5	C|T	4	T|C	4	T|C
2	15883059	C,G	7	C|G	5	G|C	4	C|G	4	C|G
2	15883065	C,T	.	.	5	T|C	4	C|T	4	C|T
2	15883070	G,C	7	G|C	.	.	.	.	.	.
2	15883071	T,C	7	T|C	5	C|T	4	T|C	4	T|C
2	15883083	G,A	.	.	5	A|G	4	G|A	4	G|A
2	15883431	A,T	7	T|A	5	A|T	.	.	.	.
2	15883529	C,T	.	.	5	T|C	.	.	.	.
2	15883674	G,C	.	.	5	C|G	.	.	.	.
```

***
**Important Note:** You can see above that RBphasing ignores all the homozygous sites (both homRef and homVar). 
  - These homozygous sites, especially if they are HomVar may be very useful while doing population genomics analyses.
  - Also, it is more beneficial to keep any homozygous genotype (homRef or homVar) rather than treating it as missing. 
  - So, You may introduce and also add the homozygous genotypes and the phase symbol (i.e **"|"**) using this small python parser [UpdateHomVar](https://github.com/everestial/SmallTools/tree/master/UpdateHomVar). But, **this only works in a per-sample mode**; so we will need to parse each single sample VCFs individually and merge them later on to create multisample VCF. 
***

<br>
<br>

## Next Step
## Genome Wide Haplotype phasing: 

The next step is to infer longer haplotype from each sample. For example, we can join blocks 2 and 3 and similarly other blocks in sample ms01e by calculating the LD (linkage disequilibrium) between blocks observed in other samples. The problem is more defined in this [stackoverflow question](https://codereview.stackexchange.com/questions/186396/solve-the-phase-state-between-two-haplotype-blocks-using-markov-transition-proba), however with a different dataset. The earlier version of the algorithm is also there which has changed to some degree. 
  - We can now use application [`phaseExtender`](https://github.com/everestial/phase-Extender) to extend the haplotype blocks in population of samples.
  - We can now use application [`phaseStitcher`](https://github.com/everestial/pHASE-Stitcher) to extend haplotype blocks in F1 hybrids where RBphase data from child, mom & dad, if not from F1, maternal & paternal background are available.

To proceed check out the tutorials for those two application !

**PS:** All this RBphasing can also be done using [method-B](https://github.com/everestial/phaseRB/wiki/ReadBackPhasing-Method-B-using-HapCut2) that utilizes [HapCut2](https://github.com/vibansal/HapCUT2).

<br>

## Happy Phasing !
