# Welcome to the BBI wiki

The biotic indices included in this package are:

## AMBI (Borja et al., 2000)
formula : _AMBI = [(0xGI)+(1.5xGII)+(3xGIII)+(4.5xGIV)+(6xGV)] / 100_

where _GI_ - _GV_ are the relative abundance of all taxa belonging to respective ecological groups.<br/><br/>
The ecological quality status are defined:<br/>
0   < AMBI < 1.2 = very good<br/>
1.2 < AMBI < 3.3 = good<br/>
3.3 < AMBI < 4.3 = moderate<br/>
4.3 < AMBI < 5.5 = bad<br/>
5.5 < AMBI < 6   = very bad<br/>

## ISI 2012 (Rygg 2002)
formula : _ISI = ∑ws / Ns_

where _w_ is the ecological weight of the taxa _s_, and _N_ is the number of taxa with an ISI weight in the sample.<br/><br/>
The ecological quality status are defined:<br/>
0   < ISI < 4.5 = very good<br/>
4.5 < ISI < 6.1 = good<br/>
6.1 < ISI < 7.5 = moderate<br/>
7.5 < ISI < 9.6 = bad<br/>
9.6 < ISI < 13  = very bad<br/>

## NSI (Rygg & Norling, 2013)
formula : _NSI = ∑aws / TotA_

where _a_ is the abundance, _w_ is the sensitivity value of the taxa _s_, and _TotA_ is the total abundance of taxa with a sensitivity value present in the sample.<br/><br/>
The ecological quality status are defined:<br/>
0   < ISI < 4.5 = very bad<br/>
4.5 < ISI < 6.1 = bad<br/>
6.1 < ISI < 7.5 = moderate<br/>
7.5 < ISI < 9.6 = good<br/>
9.6 < ISI < 13  = very good<br/>

## NQI1 (Rygg & Norling, 2013)
formula : _NQI1 = 0.5x(1-AMBI/7)+0.5[log(Sambi)/log(log(∑Nambi))]/2.7 x ∑Nambi / (∑Nambi + 5)_

where _AMBI_ is the AMBI index value for the sample, _Sambi_ is the number of taxa with an ecological group, _Nambi_ is the total abundance of taxa with an ecological group.<br/><br/>
The ecological quality status are defined:<br/>
0    < NQI1 < 0.31 = very bad<br/>
0.31 < NQI1 < 0.49 = bad<br/>
0.49 < NQI1 < 0.63 = moderate<br/>
0.63 < NQI1 < 0.82 = good<br/>
0.82 < NQI1 < 1  = very good<br/>


## BENTIX
formula : _BENTIX = [(6xGI)+2x(GII+GIII)] / 100_

where _GI_ - _GIII_ are the relative abundance of all taxa belonging to respective ecological groups.<br/><br/>
The ecological quality status are defined:<br/>
0    < BENTIX < 2 = very bad<br/>
2 < BENTIX < 2.5 = bad<br/>
2.5 < BENTIX < 3.5 = moderate<br/>
3.5 < BENTIX < 4.5 = good<br/>
4.5 < BENTIX < 6  = very good<br/>



# References
<br/>
Borja, A., Franco, J., Pérez, V., 2000. A Marine Biotic Index to Establish the Ecological Quality of Soft-Bottom Benthos Within European Estuarine and Coastal Environments. Marine Pollution Bulletin 40, 1100–1114. doi:10.1016/S0025-326X(00)00061-8

[PDF](http://www.ecasa.org.uk/Documents/AMBI-MarineBioticIndex.pdf)

<br/>
<br/>
Rygg, B., 2013. Norwegian Sensitivity Index (NSI) for marine macroinvertebrates, and an update of Indicator Species Index (ISI). Norwegian Institute for Water Research 

[PDF](https://www.researchgate.net/profile/Brage_Rygg/publication/235911123_REPORT_SNO_6475-2013_Norwegian_Sensitivity_Index_NSI_for_marine_macroinvertebrates_and_an_update_of_Indicator_Species_Index_ISI/links/02bfe5140c99d9b533000000/REPORT-SNO-6475-2013-Norwegian-Sensitivity-Index-NSI-for-marine-macroinvertebrates-and-an-update-of-Indicator-Species-Index-ISI.pdf)
<br/>
<br/>
Rygg, B., 2002. Indicator species index for assessing benthic ecological quality in marine waters of Norway. Norwegian Institute for Water Research
<br/>
<br/>

