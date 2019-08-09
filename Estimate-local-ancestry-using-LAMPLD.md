## What you need:<br/>
- A system to run bash script (linux-based, mac os or cygwin on ms windows)<br>
- R and ggplot2 package<br/>
- Plink software (http://www.cog-genomics.org/plink/1.9)<br/>
- SHAPEIT software for phasing (https://mathgen.stats.ox.ac.uk/genetics_software/shapeit/shapeit.html#download)
- GRCH37 genetic map from HAPMAP project for SHAPEIT (ftp://ftp.ncbi.nlm.nih.gov/hapmap/recombination/2011-01_phaseII_B37/genetic_map_HapMapII_GRCh37.tar.gz)<br/>
- LAMPLD software (http://lamp.icsi.berkeley.edu/lamp/)<br/>
- Demo data (https://github.com/asthmacollaboratory/Resources/local_ancestry_LAMPLD)<br/>
  -- Reference population genotypes (reference data, usually from 1000 Genomes)<br/>
  -- Sample population genotypes (your data/ sample data)<br/>

<br/>**IMPORTANT: The demo data in this workflow only contains 340 markers and is provided for demonstrating the data formatting steps only. Higher marker density is necessary to run a more accurate estimation on local ancestry. You may also run the demo analysis distributed with the LAMPLD software.**<br/>

## Steps

<br/>0. Download sample data and start your analysis in the demo_data directory<br/>

<br/>1. Merge reference and sample data<br/>
See step 1 of [https://github.com/asthmacollaboratory/Resources/wiki/Estimate-global-ancestry-using-admixutre](https://github.com/asthmacollaboratory/Resources/wiki/Estimate-global-ancestry-using-admixutre)<br>

<br/>2. Remove AT/CG SNPs<br/>

Identify AT/CG SNPs to be removed<br/>
`../bin/remove_ATGC.sh out.v1.merge`

Remove the AT/CG SNPs using plink<br/>
`fpI=out.v1.merge`<br/>
`plink --bfile $fpI --chr 22 --exclude $fpI.removeATCG.txt --make-bed --out $fpI.xATCG.22`

<br/>3. Extract reference sample for phasing step<br/>
`plink --bfile $fpI.xATCG.22 --keep demo.refNew.txt --make-bed --out $fpI.xATCG.ref.22`

<br/>4. Format genetic map for phasing using shapeit. A copy of the output file of this step `genetic_map_GRCh37_chr22.mod.txt` is also provided.<br/>
`for chr in {1..22};`<br/>
`do`<br/>
`    cat genetic_map_GRCh37_chr$i.txt | awk '{print "\t""\t"}' > genetic_map_GRCh37_chr$i.mod.txt`<br/>
`done`<br/>

<br/>5. Phasing using SHAPEIT<br/>
`shapeit -B $fpI.xATCG.ref.22 -M genetic_map_GRCh37_chr22.mod.txt -O $fpI.xATCG.ref.phased.22 -T 10`

<br/>6. Create LAMPLD input files for ancestral data (one file for each ancestral population)<br/>
`Rscript ../bin/r_Format_LAMPLD_Ancestrals.R $fpI.xATCG.ref.phased demo.refNew.ceu.txt demo.refNew.yri.txt demo.refNew.nam.txt`

<br/>7. Make sample genotype data in numeric format using the merged data from step 1 and reference allele from step 6.  Use “--keep” flag to format sample genotype data only so ancestral data are not included.<br/>
`plink --bfile $fpI.xATCG.22  --keep demo.sampleNew.txt --a1-allele $fpI.xATCG.ref.phased.allele.22.txt --recode A --out $fpI.xATCG.sample.22`

<br/>8. Format the file from step 7 for LAMPLD (sample.hap)<br/>
`sed '1d' $fpI.xATCG.sample.22.raw > temp1.txt`<br/>
`cut -d' ' -f7- temp1.txt > temp2.txt`<br/>
`sed 's/ //g' temp2.txt > temp3.txt`<br/>
`sed 's/NA/?/g' temp3.txt > $fpI.xATCG.sample.22.hap`<br/>
`rm -rf temp1.txt`<br/>
`rm -rf temp2.txt`<br/>
`rm -rf temp3.txt`<br/>

<br/>9. Extract sample ID using the file from step 7 for formatting LAMPLD output later<br/>
`cut -d' ' -f1,2 $fpI.xATCG.sample.22.raw | sed '1d' > $fpI.xATCG.sample.s.22.txt`

<br/>10. Run LAMPLD<br/>
`nAnc=3`<br/>
`winSize=290`<br/>
`unolanc $nAnc $winSize 15 $fpI.xATCG.ref.phased.pos.22.txt $fpI.xATCG.ref.phased.CEU.22.txt $fpI.xATCG.ref.phased.YRI.22.txt $fpI.xATCG.ref.phased.NAM.22.txt $fpI.xATCG.sample.22.hap $fpI.xATCG.LAMPLD.22`

<br/>11. Format LAMPLD raw output using perl script available in LAMPLD package<br/>

If convertLAMPLDout.pl is not found in your path, replace `convertLAMPLDout.pl` with the full path.<br/><br/>
In the long format file, each individual is represented by two lines. 0, 1 and 2 represents the ancestral populations used in the LAMPLD command line input. In our example, 0=ceu, 1=yri, 2=nam<br/>
`perl convertLAMPLDout.pl $fpI.xATCG.LAMPLD.22 $fpI.xATCG.LAMPLD.long.22.txt`

<br/>12. For 3 ancestral populations, replace the population label by numeric local ancestry<br/>
<br/>    0=ceu, 1=yri, 2=nam<br/>
`sed 's/0/9/g' $fpI.xATCG.LAMPLD.long.22.txt > temp1.txt`<br/>
`sed 's/1/0/g' temp1.txt > temp2.txt`<br/>
`sed 's/2/0/g' temp2.txt > temp3.txt`<br/>
`sed 's/9/1/g' temp3.txt > $fpI.xATCG.LAMPLD.ceu.22.txt`<br/>
`sed 's/1/0/g' $fpI.xATCG.LAMPLD.long.22.txt > temp1.txt`<br/>
`sed 's/2/1/g' temp1.txt > $fpI.xATCG.LAMPLD.nam.22.txt`<br/>
`sed 's/2/0/g' $fpI.xATCG.LAMPLD.long.22.txt > $fpI.xATCG.LAMPLD.yri.22.txt`<br/>
`rm -rf temp*.txt`

<br/>13. Format the file from step 12 into dosage file for each ancestry<br/>
`../bin/format_LAMPLD_dosage.sh $fpI`


Credits:
Bogdan Pasanius' Lab and Donglei Hu

