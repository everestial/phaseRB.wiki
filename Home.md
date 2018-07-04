Welcome to the phaseRB wiki!

## Step 01: Compile `phaseRB`
Before `phaseRB` can be run the read variant mapper module must be compiled. This requires [Cython](http://cython.org) and can be performed with the following command: "python2.7 setup.py build_ext --inplace". **NOTE** Cython requires the package python-devel to be installed. This can be installed using a package manager using e.g. "yum install python-devel.x86_64".

<pre>
> cd phaseRB/
> python setup.py build_ext --inplace
> cd ../../
</pre>

<br>
<br>

## Step 02: Run ReadBackPhasing
Running readbackphasing for any individual requires BAM and VCF file for that individual. 

**Run haplotype phasing for a single sample:**
<pre>
python phaser.py --bam realigned_ms01e.chr2n3.bam --vcf phased.MySpF1.chr2n3.vcf.gz --sample ms01e --o ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0
</pre>

<br>

**Run haplotype phasing for a single sample with multiple BAMs:**  
If you have multiple BAM files from the same genome (or individual) it may be provided together as comma separated file. The BAM files from genomic and RNAseq reads may be provided together.
<pre>
python phaser.py --bam realigned_ms01eBam01.chr2n3.bam,realigned_ms01eBam02.chr2n3.bam --vcf phased.MySpF1.chr2n3.vcf.gz --sample ms01e --o ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0
</pre>

<br>

**Running haplotype phasing in memory efficient mode:**
<pre>
python phaser.py --bam realigned_ms01e.chr2n3.bam --vcf phased.MySpF1.chr2n3.vcf.gz --sample ms01e --o ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 --process_slow 1
</pre>





