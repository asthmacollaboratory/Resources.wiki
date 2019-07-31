## What you need:<br/>
- Reference population genotypes (reference data)<br/>
- Sample population genotypes (your data/ sample data)<br/>
- Admixure software (http://software.genetics.ucla.edu/admixture/download.html)<br/>
- Sample data 

## Steps
1. Merge reference and sample data

Keep common variants (MAF > 1%) that are common in both the reference and sample data using missingness filter. Adjust the --geno threshold based on the number of samples in reference and and sample data.

`plink --bfile demo.final.sample --bmerge demo.final.ref --geno 0.1 --maf 0.01 --make-bed --out demo.tmp.merge`

If you see error in the above command, try to flip the allele and merge again:
`plink --bfile demo.final.ref --flip demo.tmp.merge-merge.missnp --make-bed --out demo.ref.tmp.flip`
`plink --bfile demo.final.sample --bmerge demo.ref.tmp.flip --geno 0.1 --maf 0.01 --make-bed --out demo.tmp.merge2`

If error persists, remove the problematic variants:
`plink --bfile demo.ref.tmp.flip --exclude demo.tmp.merge2-merge.missnp --make-bed --out  demo.ref.tmp.flip.exclude`
`plink --bfile demo.final.sample --bmerge demo.ref.tmp.flip.exclude --geno 0.1 --maf 0.01 --make-bed --out demo.merge`

2. Remove variants in high linkage disequilibrium (LD pruning)
`plink --bfile demo.merge --indep-pairwise 50 5 0.5 --make-bed --out demo.merge.2`
`plink --bfile demo.merge --exclude demo.merge.2.prune.out --make-bed --out demo.merge.pruned`

3. 

