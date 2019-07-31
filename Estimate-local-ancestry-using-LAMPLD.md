## What you need:<br/>
- SHAPEIT software for phasing (https://mathgen.stats.ox.ac.uk/genetics_software/shapeit/shapeit.html#download)
- GRCH37 genetic map from HAPMAP project for SHAPEIT (ftp://ftp.ncbi.nlm.nih.gov/hapmap/recombination/2011-01_phaseII_B37/genetic_map_HapMapII_GRCh37.tar.gz)
- LAMPLD software (http://lamp.icsi.berkeley.edu/lamp/)
- Demo data (https://github.com/asthmacollaboratory/Resources/local_ancestry_LAMPLD)<br/>
  -- Reference population genotypes (reference data, usually from 1000 Genomes)<br/>
  -- Sample population genotypes (your data/ sample data)<br/>

<br/>**IMPORTANT: The demo data in this workflow only contains < 500 markers and is provided for demonstrating the data formatting step only. High marker density is necessary to run a more accurate estimation on local ancestry. You may also use run the demo analysis distributed with the LAMPLD software.**<br/>

## Steps<br/>
<br/>1. Merge reference and sample data<br/>
See https://github.com/asthmacollaboratory/Resources/wiki/Estimate-global-ancestry-using-admixutre

<br/>2. Remove AT/CG SNPs<br/>
CODE

<br/>3. Extract reference sample for phasing step<br/>
`plink --bfile demo.merge.xATCG.22 --keep demo.refNew.txt --make-bed --out demo.merge.xATCG.ref.22`

<br/>4. Format genetic map for phasing<br/>
`for chr in {1..22};`<br/>
`do`<br/>
`    cat genetic_map_GRCh37_chr$i.txt | awk '{print "\t""\t"}' > genetic_map_GRCh37_chr$i.mod.txt`<br/>
`done`<br/>

<br/>5. Phasing using SHAPEIT<br/>
`shapeit -B demo.merge.xATCG.ref.22 -M genetic_map_GRCh37_chr$i.mod.txt -O demo.merge.xATCG.ref.phased.22 -T 10`

<br/>6. Create LAMPLD input files for ancestral data (one file for each ancestral population)<br/>
`Rscript bin/r_Format_LAMPLD_Ancestrals.R`

<br/>7. Make sample genotype data in numeric format using the merged data from step 1 and reference allele from step 6.  Use “--keep” flag to format sample genotype data only so ancestral data are not included.<br/>
`plink --bfile demo.merge.xATCG.22  --keep demo.sampleNew.txt --a2-allele $outFpI.merge.xATCG.ref.phased.allele.22.txt --recode A --out demo.merge.xATCG.sample.22`

<br/>8. Format the file from step 7 for LAMPLD (sample.hap)<br/>
`sed '1d' demo.merge.xATCG.sample.22.raw > temp1.txt`<br/>
`cut -d' ' -f7- temp1.txt > temp2.txt`<br/>
`sed 's/ //g' temp2.txt > temp3.txt`<br/>
`sed 's/NA/?/g' temp3.txt > demo.merge.xATCG.sample.22.hap`<br/>

<br/>9. Extract sample ID using the file from step 7 for formatting LAMPLD output later<br/>
`cut -d' ' -f1,2 demo.merge.xATCG.sample.22.raw | sed '1d' > demo.merge.xATCG.sample.s.22.txt`

<br/>10. Run LAMPLD<br/>
`nAnc=3`<br/>
`winSize=290`<br/>
`unolanc $nAnc $winSize 15 demo.merge.xATCG.ref.phased.pos.22.txt demo.merge.xATCG.ref.phased.CEU.22.txt demo.merge.xATCG.ref.phased.YRI.22.txt demo.merge.xATCG.ref.phased.NAM.22.txt demo.merge.xATCG.sample.22.txt demo.merge.xATCG.LAMPLD.22`

<br/>11. Format LAMPLD raw output using perl script available in LAMPLD package<br/>
`perl convertLAMPLDout.pl demo.merge.xATCG.LAMPLD.22 demo.merge.xATCG.LAMPLD.long.22.txt`

<br/>12. For 3 ancestral populations, replace the population label by numeric local ancestry<br/>
sed 's/0/9/g' demo.merge.xATCG.LAMPLD.long.22.txt > temp1.txt<br/>
sed 's/1/0/g' temp1.txt > temp2.txt<br/>
sed 's/2/0/g' temp2.txt > temp3.txt<br/>
sed 's/9/1/g' temp3.txt > demo.merge.xATCG.LAMPLD.ceu.22.txt<br/>
sed 's/1/0/g' demo.merge.xATCG.LAMPLD.long.22.txt > temp1.txt<br/>
sed 's/2/1/g' temp1.txt > demo.merge.xATCG.LAMPLD.yri.22.txt<br/>
sed 's/2/0/g' demo.merge.xATCG.LAMPLD.long.22.txt > demo.merge.xATCG.LAMPLD.nam.22.txt<br/>

<br/>13. Format the file from step 12 into dosage file for each ancestry<br/>
CODE




