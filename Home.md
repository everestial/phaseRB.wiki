Welcome to the phaseRB wiki!

**Compile `phaseRB`**

# Setup
Before `phaseRB` can be run the read variant mapper module must be compiled. This requires [Cython](http://cython.org) and can be performed with the following command: "python2.7 setup.py build_ext --inplace". **NOTE** Cython requires the package python-devel to be installed. This can be installed using a package manager using e.g. "yum install python-devel.x86_64".

<pre>
> cd phaseRB/
> python setup.py build_ext --inplace
> cd ../../
</pre>

<br>

**Running haplotype phasing in memory efficient mode:**
<pre>
python phaser.py --bam realigned_ms01e.chr2n3.bam --vcf phased.MySpF1.chr2n3.vcf.gz --sample ms01e --o ms01e --mapq 40 --baseq 10 --paired_end 1 --id_separator - --pass_only 0 --process_slow 1
</pre>





