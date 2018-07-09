# ReadBackPhasing (method:B) - using [HapCut2](https://github.com/vibansal/HapCUT2)

## Step 01: Compile `HapCut2`
  - Download the [HapCut2](https://github.com/vibansal/HapCUT2) in zipped format, extract it and put it in designated directory of choice. **This HapCut2 should come with empty submodules folder for samtools and htslib.**
  - Download required version of [samtools ver 1.2](https://github.com/samtools/samtools/releases/tag/1.2) in zipped format, extract it and copy/move all the content to an empty "HapCut2/submodule/samtools/" folder.
  - Download required version of [htslib ver 1.2](https://github.com/samtools/htslib/releases/tag/1.2) in zipped format, extract it and copy/move all the content to an empty "HapCut2/submodule/htslib/" folder.

<pre>
> cd HapCut2/
> HapCut2$ sudo make
> HapCut2$ sudo make install-hairs
> HapCut2$ sudo make install-hapcut2
</pre>

**This will run the build and install required files in the directory `HapCut2/build/`:**
  - `./build/extractHAIRS` - to extract reads from the BAM file that have heterozygous variants.
  - `./build/HAPCUT2` - to align extracted reads the variants data (VCF) and return the output as phased haplotype blocks.
<br>
<br>

## Step 02: Prepare required files
HapCut2 requires a sample with both BAM and VCF file. 
  - A single sample should have single BAM. If there are multiple BAMs for single sample those can be merged.
  - VCF file should be a single sample VCF with missing genotype removed. If there are multiple VCFs for same sample they can be merged/concatenated into one file.
  - gzipped VCF is not required for HapCut2, so normal VCF is fine.

**Find the name in the BAM file (Optional):**  
By mining the BAM header that has `SM` tag.
<pre>
$ samtools view -H Example/ms01e.test.bam | grep &apos;@RG&apos;
<font color="#EF2929"><b>@RG</b></font>	ID:TTAGGC	LB:F1_hybrid	PL:Illumina	SM:ms01e	PU:C4AM3ACXX
</pre>

<br>

**Create single sample VCF from multisample VCFs using one of the method given below:**
<pre>
# exclude only missing genotype represented as GT="." or GT="./."
$ bcftools view -e &apos;GT=&quot;.&quot;&apos; -s ms01e test.vcf -O v -o ms01e.only.vcf

# to include only heterozygote sites
$bcftools view -s ms01e -i &apos;GT=&quot;het&quot;&apos; test.vcf -O v -o ms01e.only.vcf
</pre>

Now, the VCF file should be ready for RBphasing.

<br>
<br>

## Step 03: Run ReadBackPhasing

*Note: 
  - **HapCut2** comes with lots of optional flags. Here we will do a simple readbackphasing using the example files. Other flags may be raised as well but look into the documentation presented in HapCut2.

##################
because the code was borrowed from `phaser` and was optimized for RBphasing, memory usage and multisample. I am not going into too much technical details, but for RBphasing purpose we are just going to use following flags: `mapq, --baseq, --paired_end, --id_separator, --pass_only`. 
  - Also, `mapq` and `baseq` may be ignored or kept at minimal if your BAM has already been pre-filtered.
  - We are also ignoring `--gw_phase_vcf` and other flags associated with it because we are not interested in phasing `GT` at the moment, rather we only want short/medium size phased blocks which are kept separate using a unique index value. When **`phaseRB`** creates a phased VCF output the **`FORMAT`** field tag **`PG`** represents the phased genotype state and **`PI`** represents the unique index of that block.
############################

Now, we can run readbackphasing for any individual using the BAM and VCF file. You may follow one or more of the given methods below and use the Example file that comes with [**`phaseRB/Examples`**](https://github.com/everestial/phaseRB/tree/master/Example) to see how **HapCut2** works.


### Extract Hairs:
<br>

<pre>$ ~/HapCUT2-2018/build/extractHAIRS --bam Example/ms01e.test.bam --vcf Example/ms01e.only.vcf --out Example/HapCutOutput/ms01eFragments

Extracting haplotype informative reads from bamfiles Example/ms01e.test.bam minQV 13 minMQ 20 maxIS 1000 

VCF file Example/ms01e.only.vcf has 118 variants 
vcffile Example/ms01e.only.vcf chromosomes 2 hetvariants 33 118
reading sorted bamfile Example/ms01e.test.bam 
processing reads mapped to chrom &quot;2&quot; 
processing reads mapped to chrom &quot;3&quot; 
cleaning buffer for prev chrom fragments 927
final cleanup of fragment list: 94 current chrom 3 22679991 prev 1
</pre>

### Make RBphased Haplotype Blocks:

<pre>
$ ~/HapCUT2-2018/build/HAPCUT2 --fragments Example/HapCutOutput/ms01eFragments --vcf Example/ms01e.only.vcf --output Example/HapCutOutput/ms01e.hapcut.phased


[2018:07:09 17:39:53] fragment file: Example/HapCutOutput/ms01eFragments
[2018:07:09 17:39:53] variantfile (VCF format):Example/ms01e.only.vcf
[2018:07:09 17:39:53] haplotypes will be output to file: Example/HapCutOutput/ms01e.hapcut.phased
[2018:07:09 17:39:53] solution convergence cutoff: 5
[2018:07:09 17:39:53] QVoffset: 33

[2018:07:09 17:39:53] Calling Max-Likelihood-Cut based haplotype assembly algorithm
[2018:07:09 17:39:53] read 118 variants from Example/ms01e.only.vcf file 
Number of non-trivial connected components 5 max-Degree 172 connected variants 32 coverage-per-variant 42.656250 
[2018:07:09 17:39:53] fragments 452 snps 118 component(blocks) 5
[2018:07:09 17:39:53] processed fragment file and variant file: fragments 452 variants 118
[2018:07:09 17:39:53] OUTPUTTING PRUNED HAPLOTYPE ASSEMBLY TO FILE Example/HapCutOutput/ms01e.hapcut.phased
</pre>


## Comparing output of RBphasedHaplotypes (between phaseRB and HapCut2)

### A small snippet of phaseRB phased VCF:  
Check file [ms01e.vcf](https://github.com/everestial/phaseRB/blob/master/Example/ms01e_PhaseRB/ms01e.vcf). 
```
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	ms01e
2	14690003	.	A	G	.	.	AC=1;AN=2	GT:PG:PB:PI:PW:PC:PM	1/0:1|0:2-14690003-A-G,2-14690020-G-C,2-14690081-G-T,2-14690177-T-C:2:|:0.5:0
2	14690020	.	G	C	.	.	AC=1;AN=2	GT:PG:PB:PI:PW:PC:PM	1/0:1|0:2-14690003-A-G,2-14690020-G-C,2-14690081-G-T,2-14690177-T-C:2:|:0.5:0
2	14690081	.	G	T	.	.	AC=1;AN=2	GT:PG:PB:PI:PW:PC:PM	0/1:0|1:2-14690003-A-G,2-14690020-G-C,2-14690081-G-T,2-14690177-T-C:2:|:0.5:0
2	14690177	.	T	C	.	.	AC=1;AN=2	GT:PG:PB:PI:PW:PC:PM	1/0:1|0:2-14690003-A-G,2-14690020-G-C,2-14690081-G-T,2-14690177-T-C:2:|:0.5:0
2	14690931	.	T	A	.	.	.	GT:PG:PB:PI:PW:PC:PM	0/1:0|1:2-14690931-T-A,2-14690964-T-A,2-14691009-A-T:2:|:0.5:0
2	14690964	.	T	A	.	.	.	GT:PG:PB:PI:PW:PC:PM	0/1:0|1:2-14690931-T-A,2-14690964-T-A,2-14691009-A-T:2:|:0.5:0
2	14691009	.	A	T	.	.	.	GT:PG:PB:PI:PW:PC:PM	0/1:0|1:2-14690931-T-A,2-14690964-T-A,2-14691009-A-T:2:|:0.5:0
```
<br>

**Phased VCF to HAPLOTYPE converted file**
```
CHROM	POS	all-alleles	ms01e:PI	ms01e:PG_al
2	14690003	A,G	1	G|A
2	14690020	G,C	1	C|G
2	14690081	G,T	1	G|T
2	14690177	T,C	1	C|T
```
<br>

### Small snippet of HapCut2 phased variants
```
BLOCK: offset: 1 len: 8 phased: 4 SPAN: 174 fragments 125
1	0	1	2	14690003	A	G	1/0	0	.	100.00
2	0	1	2	14690020	G	C	1/0	0	.	100.00
3	1	0	2	14690081	G	T	0/1	0	.	100.00
8	0	1	2	14690177	T	C	1/0	0	.	100.00
******** 
BLOCK: offset: 17 len: 19 phased: 14 SPAN: 854 fragments 172
17	0	1	2	15881764	T	C	1/0	0	.	71.64
20	0	1	2	15881944	C	T	1/0	0	.	100.00
21	0	1	2	15881974	C	A	1/0	0	.	100.00
23	1	0	2	15882091	A	T	0/1	0	.	100.00
24	0	1	2	15882328	T	A	1/0	0	.	100.00
25	0	1	2	15882364	T	G	1/0	0	.	100.00
26	0	1	2	15882451	T	C	1/0	0	.	100.00
27	0	1	2	15882454	T	C	1/0	0	.	100.00
28	0	1	2	15882493	T	C	1/0	0	.	100.00
29	0	1	2	15882505	T	A	1/0	0	.	100.00
31	0	1	2	15882592	G	A	1/0	0	.	100.00
33	0	1	2	15882607	C	T	1/0	0	.	100.00
34	0	1	2	15882615	A	G	1/0	0	.	100.00
35	0	1	2	15882618	G	C	1/0	0	.	100.00
********
```

If you looks at the phased blocks phaseRB and HapCut2 are producing the same results. These consistency is also maintained across other blocks and other sample. But, there might be some changes due to mapQ and baseq parameter, which may cause the length of phased block to be different between this two methods, but it is unlikely that the haplotype will switched (except in very rare instances).

The only downside of HapCut2 for downstream analyses is that the output of HapCut2 isn't exactly in VCF format. So, it will need some extra parsing to:
  - Add phased notation (i.e "|") for the genotype field i.e 1/0 should be converted to 1|0.
  - Add unique Block Index to have a unique ID for each blocks
  - Merge Haplotype Blocks from several sample to create a multisample Haplotype block data.

So, there is a need for extra python parser to convert this haplotype block data to HAPLOTYPE file, which then can be used in phaseExtender and phaseStitcher.


***
**Important Note:** You can see above that RBphasing with HapCut2 also ignores all the homozygous sites (both homRef and homVar). 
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
