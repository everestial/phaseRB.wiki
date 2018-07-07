Welcome to the phaseRB wiki!

## Step 01: Compile `phaseRB`
Before `phaseRB` can be run the read variant mapper module must be compiled. This requires [Cython](http://cython.org) and can be performed with the following command: "python2.7 setup.py build_ext --inplace". **NOTE** Cython requires the package python-devel to be installed. This can be installed using a package manager using e.g. "yum install python-devel.x86_64".

<pre>
> cd phaseRB/
> python setup.py build_ext --inplace
> cd ../../
</pre>

**This will run the phaseRB through Cython compiler and creates 3 different files: **
  - `read_variant_map.c`
  - `read_variant_map.so` 
  - and folder named `build` with file `read_variant_map.o`

<br>

## Step 02: Run ReadBackPhasing
Now, we can run readbackphasing for any individual using the BAM and VCF file for that individual. We may follow one or more of the given methods below.

**Run haplotype phasing for a single sample:**
<pre>$ python phaser.py --bam Example/ms01e.test.bam --vcf Example/test.vcf.gz --sample ms01e --o Example/ms01e_PhaseRB/ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 

##################################################
              Welcome to phASER v1.0.1
  Author: Stephane Castel (scastel@nygenome.org)
  Updated by: Bishwa K. Giri (bkgiri@uncg.edu)
##################################################

#1. Loading heterozygous variants into intervals...
Running phaserRB in single sample mode.

###############################################
Processing sample named ms01e
    using all the chromosomes ...
    processing VCF...
    Memory efficient mode is deactivated.
    If RAM is limited the process in memory efficient mode using the flag &quot;--process_slow&quot;.
     creating variant mapping table...
          4 heterozygous sites being used for phasing (0 filtered, 0 indels excluded, 4 unphased)


#2. Retrieving reads that overlap heterozygous sites...
     file: Example/ms01e.test.bam
          minimum mapq: 40
          mapping reads to variants...
               completed chromosome 3...
               completed chromosome 2...
          processing mapped reads...
          using alignment score cutoff of 191
          retrieved 200 reads
#3. Identifying connected variants...
     calculating sequencing noise level...
     sequencing noise level estimated at 0.000000
     creating read sets...
     generating read connectivity map...
     testing variant connections versus noise...
     0 variant connections dropped because of conflicting configurations (threshold = 0.010000)
     3 variants covered by at least 1 read
#4. Identifying haplotype blocks...
#5. Phasing blocks...
#6. Outputting haplotypes...
#7. Outputting phased VCF...
     GT field is not being updated with phASER genome wide phase. This can be changed using the --gw_phase_vcf argument.
     Compressing and tabix indexing output VCF...

     COMPLETED using 200 reads in 0 seconds using 1 threads
     PHASED  2 of 4 all variants (= 0.500000) with at least one other variant
     GENOME WIDE PHASED  0 of 4 unphased variants (= 0.000000)
     GENOME WIDE PHASE CORRECTED  0 of 4 variants (= 0.000000)
     Global maximum memory usage: 53.55 (mb)

COMPLETED ReadBackPhasing of sample named ms01e in 00:00:00 minutes.

The End :)  :)
</pre>

<br>

**To include indels**
<pre>$ python phaser.py --bam Example/ms01e.test.bam --vcf Example/test.vcf.gz --sample ms01e --o Example/ms01e_PhaseRB/ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 --include_indels 1
</pre>

<br>

**To use only one chromosome**
<pre>$ python phaser.py --bam Example/ms01e.test.bam --vcf Example/test.vcf.gz --sample ms01e --o Example/ms01e_PhaseRB/ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 --chr 2
</pre>

<br>

**Run haplotype phasing for a single sample with multiple BAMs:**  
*Note: you can supply multiple bam for one single sample, but not multiple VCF.  
If you have multiple BAM files from the same genome (or individual) it may be provided together as comma separated file. The BAM files from genomic and RNAseq reads may be provided together.

<pre>$ python phaser.py --bam Example/ms01e.test02.bam,Example/ms01e.test.bam --vcf Example/test.vcf.gz --sample ms01e --o Example/ms01e_PhaseRB/ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 

##################################################
              Welcome to phASER v1.0.1
  Author: Stephane Castel (scastel@nygenome.org)
  Updated by: Bishwa K. Giri (bkgiri@uncg.edu)
##################################################

#1. Loading heterozygous variants into intervals...
Running phaserRB in single sample mode.

###############################################
Processing sample named ms01e
    using all the chromosomes ...
    processing VCF...
    Memory efficient mode is deactivated.
    If RAM is limited the process in memory efficient mode using the flag &quot;--process_slow&quot;.
     creating variant mapping table...
          4 heterozygous sites being used for phasing (0 filtered, 0 indels excluded, 4 unphased)


#2. Retrieving reads that overlap heterozygous sites...
     file: Example/ms01e.test02.bam
          minimum mapq: 40
          mapping reads to variants...
               completed chromosome 3...
               completed chromosome 2...
          processing mapped reads...
          using alignment score cutoff of 191
          retrieved 200 reads
     file: Example/ms01e.test.bam
          minimum mapq: 40
          mapping reads to variants...
               completed chromosome 3...
               completed chromosome 2...
          processing mapped reads...
          using alignment score cutoff of 191
          retrieved 200 reads
#3. Identifying connected variants...
     calculating sequencing noise level...
     sequencing noise level estimated at 0.000000
     creating read sets...
     generating read connectivity map...
     testing variant connections versus noise...
     0 variant connections dropped because of conflicting configurations (threshold = 0.010000)
     3 variants covered by at least 1 read
#4. Identifying haplotype blocks...
#5. Phasing blocks...
#6. Outputting haplotypes...
#7. Outputting phased VCF...
     GT field is not being updated with phASER genome wide phase. This can be changed using the --gw_phase_vcf argument.
     Compressing and tabix indexing output VCF...

     COMPLETED using 400 reads in 0 seconds using 1 threads
     PHASED  2 of 4 all variants (= 0.500000) with at least one other variant
     GENOME WIDE PHASED  0 of 4 unphased variants (= 0.000000)
     GENOME WIDE PHASE CORRECTED  0 of 4 variants (= 0.000000)
     Global maximum memory usage: 53.58 (mb)

COMPLETED ReadBackPhasing of sample named ms01e in 00:00:00 minutes.

The End :)  :)
</pre>

<br>

**Running haplotype phasing in memory efficient mode:**  
If there are numerous scaffolds (or chromosomes) or if your don't have as much memory to load all the aligned BAM reads onto memory, you may process phaser in a memory efficient mode. **Actually, if RAM is limited running on memory efficient mode is way faster than not, where input BAM file >= 1/2 RAM memory.**

<pre>$ python phaser.py --bam Example/ms01e.test.bam --vcf Example/test.f1Only.vcf.gz --sample ms01e --o Example/ms01e_PhaseRB/ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 --process_slow 1

##################################################
              Welcome to phASER v1.0.1
  Author: Stephane Castel (scastel@nygenome.org)
  Updated by: Bishwa K. Giri (bkgiri@uncg.edu)
##################################################

#1. Loading heterozygous variants into intervals...
Running phaserRB in single sample mode.

###############################################
Processing sample named ms01e
    using all the chromosomes ...
    processing VCF...
    ReadBackPhasing is proceeding in a memory efficient mode.
    This process runs RBphasing for each chromosome separately.
(&apos;unq chr list&apos;, [&apos;2&apos;, &apos;3&apos;])
     creating variant mapping table...
          34 heterozygous sites being used for phasing (0 filtered, 2 indels excluded, 36 unphased)

2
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
     Global maximum memory usage: 54.54 (mb)

     creating variant mapping table...
          9 heterozygous sites being used for phasing (0 filtered, 0 indels excluded, 9 unphased)

3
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

     COMPLETED using 250 reads in 0 seconds using 1 threads
     PHASED  8 of 9 all variants (= 0.888889) with at least one other variant
     GENOME WIDE PHASED  0 of 9 unphased variants (= 0.000000)
     GENOME WIDE PHASE CORRECTED  0 of 9 variants (= 0.000000)
     Global maximum memory usage: 54.54 (mb)

#8. Merging the results from several contigs/chromosome ...
    - Merging splitted text files *.haplotypes.txt into one file for the given sample &quot;ms01e&quot;
    - Merging splitted text files *.haplotypic_counts.txt into one file for the given sample &quot;ms01e&quot;
    - Concatenating splitted VCFs for sample &quot;ms01e&quot;
    - Merging splitted text files *.variant_connections.txt into one file for the given sample &quot;ms01e&quot;
    - Merging splitted text files *.allele_config.txt into one file for the given sample &quot;ms01e&quot;
    - Merging splitted text files *.allelic_counts.txt into one file for the given sample &quot;ms01e&quot;

COMPLETED ReadBackPhasing of sample named ms01e in 00:00:00 minutes.

The End :)  :)
</pre>

<br>

**Running haplotype phasing in all/multi sample mode:**
Need following extra flags 
  - `--multi_sample` is indicated as 1 (to include all the samples) or use comma separated sample names
  - `--multi_bam` is indicated with `# + matching string names` for the bam files
  - `--o` flag should also be indicated with `#` to capture matching string name.
  - `merged_vcf` can be raised to merged the VCF of the multiple samples into one.
  - *Note: you may use `process_slow` with or without in multi/all sample mode.

<pre>$ python phaser.py --multi_bam Example/#.test.bam --vcf Example/test.f1Only.vcf.gz --multi_sample 1 --o Example/PhaseRB_multiSamples/#.phased --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 --process_slow 1 --merged_vcf Example/PhaseRB_multiSamples/allsample.phased.merged
</pre>

**If you want only few multiple samples**
<pre>python phaser.py --multi_bam Example/#.test.bam --vcf Example/test.f1Only.vcf.gz --multi_sample ms01e,ms02g --o Example/PhaseRB_multiSamples/#.phased --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 --process_slow 1 --merged_vcf Example/PhaseRB_multiSamples/allsample.phased.merged</pre>

<br>

## More tutorials to come ......

