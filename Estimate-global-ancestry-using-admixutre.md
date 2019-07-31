## What you need:<br/>
- A system to run bash script (linux-based, mac os or cygwin on ms windows)
- R and ggplot2 package
- Admixture software (http://software.genetics.ucla.edu/admixture/download.html)<br/>
- Plink software (http://www.cog-genomics.org/plink/1.9)<br/>
- Sample data (https://github.com/asthmacollaboratory/Resources/wiki/Estimate-global-ancestry-using-admixutre)<br/>
  -- Reference population genotypes (reference data)<br/>
  -- Sample population genotypes (your data/ sample data)<br/>

## Steps
0. Download sample data and start your analysis in the demo_data directory<br/>

1. Merge reference and sample data<br/>

Keep variants (MAF > 1%) that are common in both the reference and sample data using the missingness filter. Adjust the --geno threshold based on the number of samples in reference and and sample data.<br/>

`plink --bfile demo.final.v1.sample --bmerge demo.final.v1.ref --make-bed --out out.v1.merge1`

If you see error in the above command, try to flip the allele and merge again:<br/>
`plink --bfile demo.final.v1.ref --flip out.v1.merge1-merge.missnp --make-bed --out demo.final.v1.ref.flip`<br/>
`plink --bfile demo.final.v1.sample --bmerge demo.final.v1.ref.flip --make-bed --out out.v1.merge2`

If error persists, remove the problematic variants:<br/>
`plink --bfile demo.final.v1.ref.flip --exclude out.v1.merge2-merge.missnp --make-bed --out  demo.final.v1.ref.flip.exclude`<br/>
`plink --bfile demo.final.v1.sample --bmerge demo.final.v1.ref.flip.exclude --geno 0.1 --maf 0.05 --make-bed --out out.v1.merge`

<br/>2. Remove variants in high linkage disequilibrium (LD pruning)<br/>
`plink --bfile out.v1.merge --indep-pairwise 50 5 0.5 --make-bed --out out.v1.merge.2`<br/>
`plink --bfile out.v1.merge --exclude out.v1.merge.2.prune.out --make-bed --out out.v1.merge.pruned`


<br/>3. Prepare the pop file for admixture.<br/>

**Format of the pop file**: the pop file contains one column only. The value indicates the ancestral population of each reference sample, each row represents one sample in the `out.v1.merge.pruned.fam` file. The order of sample must be the same as that in the `out.v1.merge.pruned.fam` file. Use '-' for non-reference samples. The pop file must has the same file prefix as the plink input file.<br/><br/>

The provided file `out.v1.merge.popkey.txt` contains information about which samples belong to which ancestral population. We will use it to generate the pop file. <br/>
`../bin/prepare_popFp.sh out.v1.merge.popkey.txt out.v1.merge.pruned.fam`

<br/>4. Run admixutre<br/>
If admixture is not in your PATH, replace admixture with the full path to the admixture executable.<br/>
`nAnc=3`<br/>
`admixture --supervised out.v1.merge.pruned.bed $nAnc`

<br/>5. Plot global ancestry estimate using R ggplot2<br/>
`Rscript ../bin/plot_admixutre.R out.v1.merge.pruned.3.Q out.v1.merge.pruned.pop out.v1.merge.pruned.global.plot`
