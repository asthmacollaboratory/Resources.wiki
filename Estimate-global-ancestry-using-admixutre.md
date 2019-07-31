## What you need:<br/>
- The Admixture software (http://software.genetics.ucla.edu/admixture/download.html)<br/>
- Sample data<br/>
  -- Reference population genotypes (reference data)<br/>
  -- Sample population genotypes (your data/ sample data)<br/>

## Steps
0. Download sample data and start your analysis in that directory<br/>
1. Merge reference and sample data<br/>

Keep common variants (MAF > 1%) that are common in both the reference and sample data using missingness filter. Adjust the --geno threshold based on the number of samples in reference and and sample data.<br/>

`plink --bfile demo.final.sample --bmerge demo.final.ref --geno 0.1 --maf 0.01 --make-bed --out demo.tmp.merge`

If you see error in the above command, try to flip the allele and merge again:<br/>
`plink --bfile demo.final.ref --flip demo.tmp.merge-merge.missnp --make-bed --out demo.ref.tmp.flip`
`plink --bfile demo.final.sample --bmerge demo.ref.tmp.flip --geno 0.1 --maf 0.01 --make-bed --out demo.tmp.merge2`

If error persists, remove the problematic variants:<br/>
`plink --bfile demo.ref.tmp.flip --exclude demo.tmp.merge2-merge.missnp --make-bed --out  demo.ref.tmp.flip.exclude`
`plink --bfile demo.final.sample --bmerge demo.ref.tmp.flip.exclude --geno 0.1 --maf 0.01 --make-bed --out demo.merge`


<br/>2. Remove variants in high linkage disequilibrium (LD pruning)<br/>
`plink --bfile demo.merge --indep-pairwise 50 5 0.5 --make-bed --out demo.merge.2`
`plink --bfile demo.merge --exclude demo.merge.2.prune.out --make-bed --out demo.merge.pruned`

<br/>3. Prepare the pop file for admixture.<br/>

The pop file contains one column that indicates the ancestral population of each reference sample, each row represent one sample in the demo.merge.pruned.fam file. The order of sample must be the same as that in the demo.merge.pruned.fam file. Use '-' for non-reference samples. The pop file must has the same file prefix as the plink input file. We will use the demo.merge.pruned.pop that is readily available.

<br/>4. Run admixutre<br/>
If admixture is not in your PATH, replace admixture with the full path to the admixture executable.
`nAnc=3`
`admixture --supervised demo.merge.pruned.bed $nAnc`

<br/>5. Plot admixutre<br/>
`Rscript bin/plot_admixutre.R`
