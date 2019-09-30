# Use-cases

Several example use-cases for Valossa Parser Tool and Valossa Insight
Tools. If you have a possible use-case for us, we would be happy to
include it here: just add an issue to the
[Issues](https://github.com/valossalabs/metadata-reader/issues)-page
describing the use-case and we will take look at it.

## Table of contents

1. [Finding the time coded occurrences of all recognized people
   ](#finding-the-time-coded-occurrences-of-all-recognized-people-also-all-the-unknown-people)
2. [Finding the emotionally most positive / negative shots and occurrences of Audrey Hepburn
   ](#finding-the-emotionally-most-positive--negative-shots-and-occurrences-of-audrey-hepburn)
3. [Listing all adult or unwanted recognitions for audiovisual content moderation
   ](#listing-all-adult-or-unwanted-recognitions-for-audiovisual-content-moderation)
4. [Listing detections for your specialized model using recognition category tags (e.g. all soccer event tags from the soccer model)
   ](#listing-detections-for-your-specialized-model-using-recognition-category-tags-eg-all-soccer-event-tags-from-the-soccer-model)
5. [Finding all appearances and mentions of brands and organizations
   ](#finding-all-appearances-and-mentions-of-brands-and-organizations)
6. [Extracting all recognition concepts in a custom time segment
   ](#extracting-all-recognition-concepts-in-a-custom-time-segment)
7. [Listing all visual object tags with category tags and appearance time sequences, ordered by the longest appearing at the top
   ](#listing-all-visual-object-tags-with-category-tags-and-appearance-time-sequences-ordered-by-the-longest-appearing-at-the-top)


## Finding the time coded occurrences of all recognized people (also, all the unknown people)

The tool has an option [`list-occurrences`], which goes through all
detections and lists each detection id, label, start time of occurrence
and end time of occurrence, among other things, as csv format.

The detection type of the human face detections is _human.face_,
so we definitely want to filter the results with
`--detection-type human.face` option. We also are interested in the
names of recognized people so we should also use
`--extra-header similar_to` option.

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-occurrences --detection-type human.face --extra-header similar_to -- core_metadata.json
```
</summary>

Expected output:

```
detection ID,detection type,label,start second,end second,shot index,confidence,category tags,similar to,face_recognition_confidence
1,human.face,face,480.68,481.96,130,,,Audrey Hepburn,0.889
1,human.face,face,736.08,738.36,165,,,Audrey Hepburn,0.889
1,human.face,face,798.48,803.0,186,,,Audrey Hepburn,0.889
1,human.face,face,961.88,972.2,212,,,Audrey Hepburn,0.889
1,human.face,face,1170.48,1172.96,249,,,Audrey Hepburn,0.889
1,human.face,face,1275.88,1276.8,270,,,Audrey Hepburn,0.889
1,human.face,face,1390.28,1392.4,292,,,Audrey Hepburn,0.889
1,human.face,face,1496.32,1501.08,308,,,Audrey Hepburn,0.889
1,human.face,face,1686.68,1687.24,352,,,Audrey Hepburn,0.889
1,human.face,face,1835.88,1839.16,383,,,Audrey Hepburn,0.889
1,human.face,face,2009.28,2013.76,421,,,Audrey Hepburn,0.889
1,human.face,face,2108.08,2113.2,448,,,Audrey Hepburn,0.889
1,human.face,face,2409.32,2410.52,476,,,Audrey Hepburn,0.889
1,human.face,face,2504.28,2506.64,499,,,Audrey Hepburn,0.889
1,human.face,face,2659.28,2660.76,524,,,Audrey Hepburn,0.889
1,human.face,face,2838.08,2844.12,535,,,Audrey Hepburn,0.889
1,human.face,face,3031.28,3033.12,574,,,Audrey Hepburn,0.889
1,human.face,face,3533.68,3543.68,658,,,Audrey Hepburn,0.889
1,human.face,face,3686.48,3687.36,677,,,Audrey Hepburn,0.889
1,human.face,face,3889.28,3898.36,710,,,Audrey Hepburn,0.889
1,human.face,face,4014.68,4015.96,733,,,Audrey Hepburn,0.889
1,human.face,face,4226.28,4227.76,761,,,Audrey Hepburn,0.889
1,human.face,face,4352.28,4353.8,785,,,Audrey Hepburn,0.889
1,human.face,face,4462.88,4465.28,804,,,Audrey Hepburn,0.889
1,human.face,face,4604.28,4607.4,820,,,Audrey Hepburn,0.889
1,human.face,face,4904.68,4909.68,851,,,Audrey Hepburn,0.889
1,human.face,face,5104.48,5107.24,877,,,Audrey Hepburn,0.889
1,human.face,face,5266.88,5272.56,905,,,Audrey Hepburn,0.889
1,human.face,face,5508.08,5515.12,965,,,Audrey Hepburn,0.889
1,human.face,face,5651.88,5654.6,1008,,,Audrey Hepburn,0.889
1,human.face,face,5753.08,5776.96,1031,,,Audrey Hepburn,0.889
1,human.face,face,5955.08,5957.0,1093,,,Audrey Hepburn,0.889
1,human.face,face,6219.28,6226.24,1175,,,Audrey Hepburn,0.889
1,human.face,face,6650.56,6651.72,1292,,,Audrey Hepburn,0.889
2,human.face,face,319.48,321.04,82,,,unknown male (det ID: 2),
2,human.face,face,390.08,392.4,110,,,unknown male (det ID: 2),
2,human.face,face,652.44,660.4,157,,,unknown male (det ID: 2),
2,human.face,face,774.28,778.16,174,,,unknown male (det ID: 2),
2,human.face,face,954.28,956.92,209,,,unknown male (det ID: 2),
2,human.face,face,1683.08,1683.88,352,,,unknown male (det ID: 2),
2,human.face,face,2023.84,2024.52,422,,,unknown male (det ID: 2),
2,human.face,face,2388.0,2400.04,476,,,unknown male (det ID: 2),
2,human.face,face,3033.28,3034.84,575,,,unknown male (det ID: 2),
2,human.face,face,3242.48,3249.32,598,,,unknown male (det ID: 2),
2,human.face,face,3590.48,3599.84,668,,,unknown male (det ID: 2),
2,human.face,face,3753.28,3767.44,692,,,unknown male (det ID: 2),
2,human.face,face,3991.48,3992.68,723,,,unknown male (det ID: 2),
2,human.face,face,4120.08,4125.4,752,,,unknown male (det ID: 2),
...
```
</details>


## Finding the emotionally most positive / negative shots and occurrences of Audrey Hepburn

As Sentiment Analysis is currently not part of Core Capabilities,
make sure to enable it when analysing the video. After that we should
use [`list-occurrences`] mode with
`--detection-persons "Audrey Hepburn"` and `--extra-header valence`
options.

Finally I think easiest way to find most positive and negative shots
is to use `--sort-by valence` option which causes most positive
occurrences to be at the top of csv and most negative occurrences
at the bottom. Note that an occurrence will not be listed if a valence
value can not be found for it.

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-occurrences --detection-persons "Audrey Hepburn" --extra-header valence --sort-by valence -- core_metadata.json
```
</summary>

Expected output:

```
detection ID,detection type,label,start second,end second,shot index,confidence,category tags,valence from -1.0 to 1.0,similar to,face_recognition_confidence
1,human.face,face,4409.68,4412.16,797,,,0.943,Audrey Hepburn,0.889
1,human.face,face,1704.92,1713.68,355,,,0.847,Audrey Hepburn,0.889
1,human.face,face,4429.08,4430.04,798,,,0.729,Audrey Hepburn,0.889
1,human.face,face,4383.08,4384.8,793,,,0.59,Audrey Hepburn,0.889
1,human.face,face,4254.28,4258.56,769,,,0.508,Audrey Hepburn,0.889
1,human.face,face,3637.48,3640.08,672,,,0.492,Audrey Hepburn,0.889
1,human.face,face,4288.16,4288.76,774,,,0.446,Audrey Hepburn,0.889
1,human.face,face,441.88,444.44,122,,,0.431,Audrey Hepburn,0.889
1,human.face,face,1212.68,1213.8,258,,,0.421,Audrey Hepburn,0.889
1,human.face,face,708.88,720.04,163,,,0.413,Audrey Hepburn,0.889
1,human.face,face,5753.08,5776.96,1031,,,0.357,Audrey Hepburn,0.889
1,human.face,face,1536.28,1542.68,322,,,0.328,Audrey Hepburn,0.889
1,human.face,face,1577.88,1596.36,334,,,0.279,Audrey Hepburn,0.889
1,human.face,face,5780.88,5791.16,1035,,,0.239,Audrey Hepburn,0.889
1,human.face,face,4698.28,4707.04,833,,,0.232,Audrey Hepburn,0.889
1,human.face,face,259.88,262.24,71,,,0.204,Audrey Hepburn,0.889
1,human.face,face,1686.68,1687.24,352,,,0.18,Audrey Hepburn,0.889
1,human.face,face,5900.48,5902.84,1069,,,0.176,Audrey Hepburn,0.889
1,human.face,face,5695.28,5699.36,1016,,,0.17,Audrey Hepburn,0.889
1,human.face,face,5336.28,5339.8,920,,,0.16,Audrey Hepburn,0.889
1,human.face,face,6034.48,6051.48,1114,,,0.151,Audrey Hepburn,0.889
1,human.face,face,1638.88,1644.24,350,,,0.143,Audrey Hepburn,0.889
1,human.face,face,3648.28,3649.08,673,,,0.137,Audrey Hepburn,0.889
1,human.face,face,227.48,231.88,65,,,0.089,Audrey Hepburn,0.889
1,human.face,face,5316.08,5317.64,916,,,0.078,Audrey Hepburn,0.889
1,human.face,face,2386.48,2393.2,476,,,0.064,Audrey Hepburn,0.889
1,human.face,face,1374.28,1375.28,288,,,0.053,Audrey Hepburn,0.889
1,human.face,face,5717.88,5719.24,1019,,,0.05,Audrey Hepburn,0.889
1,human.face,face,1113.28,1120.56,242,,,0.038,Audrey Hepburn,0.889
1,human.face,face,1275.88,1276.8,270,,,0.024,Audrey Hepburn,0.889
1,human.face,face,5361.28,5362.32,926,,,0.019,Audrey Hepburn,0.889
1,human.face,face,660.48,668.68,158,,,0.01,Audrey Hepburn,0.889
1,human.face,face,4102.48,4108.52,749,,,0.007,Audrey Hepburn,0.889
1,human.face,face,1278.68,1279.64,270,,,-0.019,Audrey Hepburn,0.889
1,human.face,face,1241.48,1243.4,262,,,-0.035,Audrey Hepburn,0.889
1,human.face,face,683.68,696.68,161,,,-0.048,Audrey Hepburn,0.889
1,human.face,face,4916.08,4924.0,853,,,-0.054,Audrey Hepburn,0.889
1,human.face,face,5671.08,5673.48,1012,,,-0.058,Audrey Hepburn,0.889
1,human.face,face,951.68,954.24,208,,,-0.066,Audrey Hepburn,0.889
1,human.face,face,4295.48,4302.52,776,,,-0.078,Audrey Hepburn,0.889
1,human.face,face,4449.88,4454.6,802,,,-0.08,Audrey Hepburn,0.889
1,human.face,face,671.88,672.48,160,,,-0.084,Audrey Hepburn,0.889
1,human.face,face,761.76,766.28,173,,,-0.09,Audrey Hepburn,0.889
1,human.face,face,2656.48,2657.2,524,,,-0.095,Audrey Hepburn,0.889
1,human.face,face,3533.68,3543.68,658,,,-0.106,Audrey Hepburn,0.889
1,human.face,face,1150.88,1155.12,247,,,-0.121,Audrey Hepburn,0.889
1,human.face,face,1779.48,1780.48,370,,,-0.123,Audrey Hepburn,0.889
1,human.face,face,4231.28,4232.04,763,,,-0.124,Audrey Hepburn,0.889
...
```
</details>


## Listing all adult or unwanted recognitions for audiovisual content moderation

Valossa Core Metadata has category tag _content_compliance_ for detections that
might contain material not appropriate for children, for example. The goal here is
to find these occurrences, so we should use mode [`list-occurrences`] with option
`--category content_compliance`.

If you wish to list other category tag, up-to-date list of all
the tags can be found at [API
Documentation](https://portal.valossa.com/portal/apidocs#detectioncategories).
You can also list all category tags found in the video with
[`list-categories`] mode and choose from there.

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-occurrences --category content_compliance -- core_metadata.json
```
</summary>

Expected output:

```
detection ID,detection type,label,start second,end second,shot index,confidence,category tags
275,visual.context,open wound,5720.84,5721.28,1022,0.544,content_compliance explicit_content violence injury
306,visual.context,weapon,1186.6,1188.24,251,0.821,content_compliance gun_weapon
306,visual.context,weapon,2975.76,2976.2,562,0.66,content_compliance gun_weapon
306,visual.context,weapon,3295.12,3296.4,611,0.927,content_compliance gun_weapon
306,visual.context,weapon,4442.16,4442.56,801,0.742,content_compliance gun_weapon
306,visual.context,weapon,5752.48,5753.12,1030,0.818,content_compliance gun_weapon
306,visual.context,weapon,6288.76,6294.04,1191,0.992,content_compliance gun_weapon
308,visual.context,gun,958.36,958.56,210,0.745,content_compliance gun_weapon
308,visual.context,gun,2552.88,2554.64,508,0.586,content_compliance gun_weapon
308,visual.context,gun,3990.0,3991.08,722,0.979,content_compliance gun_weapon
308,visual.context,gun,5459.4,5471.12,959,0.987,content_compliance gun_weapon
308,visual.context,gun,6261.08,6263.8,1184,0.98,content_compliance gun_weapon
309,visual.context,aiming with a gun,861.4,862.08,193,0.305,content_compliance violence threat_of_violence
309,visual.context,aiming with a gun,2538.44,2538.64,504,0.281,content_compliance violence threat_of_violence
309,visual.context,aiming with a gun,3387.76,3389.72,647,0.801,content_compliance violence threat_of_violence
309,visual.context,aiming with a gun,4403.84,4407.04,796,0.743,content_compliance violence threat_of_violence
309,visual.context,aiming with a gun,5033.16,5033.36,865,0.417,content_compliance violence threat_of_violence
309,visual.context,aiming with a gun,6226.68,6227.56,1176,0.446,content_compliance violence threat_of_violence
309,visual.context,aiming with a gun,6499.0,6500.8,1260,0.841,content_compliance violence threat_of_violence
310,visual.context,threatening person,601.48,601.68,155,0.349,content_compliance violence threat_of_violence
310,visual.context,threatening person,1228.84,1231.68,260,0.497,content_compliance violence threat_of_violence
310,visual.context,threatening person,1810.36,1810.8,382,0.434,content_compliance violence threat_of_violence
310,visual.context,threatening person,2549.56,2549.72,508,0.328,content_compliance violence threat_of_violence
310,visual.context,threatening person,3159.32,3162.4,584,0.53,content_compliance violence threat_of_violence
310,visual.context,threatening person,3296.0,3296.2,611,0.374,content_compliance violence threat_of_violence
310,visual.context,threatening person,3476.24,3476.4,657,0.266,content_compliance violence threat_of_violence
310,visual.context,threatening person,3811.12,3811.52,706,0.427,content_compliance violence threat_of_violence
310,visual.context,threatening person,4403.84,4407.04,796,0.703,content_compliance violence threat_of_violence
310,visual.context,threatening person,4827.76,4828.2,845,0.373,content_compliance violence threat_of_violence
310,visual.context,threatening person,5032.92,5033.36,865,0.468,content_compliance violence threat_of_violence
310,visual.context,threatening person,6010.24,6010.64,1108,0.653,content_compliance violence threat_of_violence
310,visual.context,threatening person,6289.0,6294.04,1192,0.975,content_compliance violence threat_of_violence
310,visual.context,threatening person,6666.32,6667.2,1296,0.428,content_compliance violence threat_of_violence
346,visual.context,smoking,807.64,810.48,187,0.929,content_compliance substance_use
346,visual.context,smoking,1603.48,1604.16,338,0.436,content_compliance substance_use
346,visual.context,smoking,1866.76,1869.12,396,0.999,content_compliance substance_use
346,visual.context,smoking,2738.0,2745.08,530,1.0,content_compliance substance_use
346,visual.context,smoking,2877.12,2882.2,538,0.999,content_compliance substance_use
346,visual.context,smoking,3621.56,3622.2,671,0.372,content_compliance substance_use
346,visual.context,smoking,4148.4,4148.8,757,0.273,content_compliance substance_use
346,visual.context,smoking,5073.08,5076.04,872,0.544,content_compliance substance_use
346,visual.context,smoking,6025.48,6025.64,1111,0.342,content_compliance substance_use
346,visual.context,smoking,6230.4,6231.28,1177,0.511,content_compliance substance_use
355,visual.context,hand-to-hand combat,508.4,509.44,133,0.73,content_compliance violence act_of_violence
355,visual.context,hand-to-hand combat,1883.08,1885.68,406,0.375,content_compliance violence act_of_violence
355,visual.context,hand-to-hand combat,2783.12,2784.2,531,0.38,content_compliance violence act_of_violence
355,visual.context,hand-to-hand combat,3349.56,3349.96,628,0.395,content_compliance violence act_of_violence
355,visual.context,hand-to-hand combat,3521.56,3521.96,658,0.655,content_compliance violence act_of_violence
...
```
</details>


## Listing detections for your specialized model using recognition category tags (e.g. all soccer event tags from the soccer model)

Detections made by Extended Models have the category tag for the
specific model, e.g. _football_soccer_ for association football model.
Depending on what data you need to extract you might use for example
[`list-detections`], [`list-detections-by-second`] or
[`list-occurrences`] modes.

List all detections with football_soccer category tag:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-occurrences --category football_soccer -- football_metadata.json
```
</summary>

Expected output:

```
detection ID,detection type,label,start second,end second,shot index,confidence,category tags
25,visual.context,scoring in football,43.36,44.04,13,0.685,football_soccer
25,visual.context,scoring in football,54.88,55.08,15,0.744,football_soccer
25,visual.context,scoring in football,64.24,64.68,19,0.671,football_soccer
25,visual.context,scoring in football,88.0,89.4,25,0.89,football_soccer
25,visual.context,scoring in football,105.04,105.72,29,0.82,football_soccer
25,visual.context,scoring in football,189.4,190.04,48,0.683,football_soccer
25,visual.context,scoring in football,195.64,196.72,51,0.617,football_soccer
25,visual.context,scoring in football,251.4,252.28,78,0.74,football_soccer
25,visual.context,scoring in football,311.04,312.56,95,0.632,football_soccer
25,visual.context,scoring in football,363.72,364.12,109,0.721,football_soccer
25,visual.context,scoring in football,386.6,387.44,118,0.768,football_soccer
25,visual.context,scoring in football,396.4,396.56,120,0.729,football_soccer
25,visual.context,scoring in football,472.16,472.36,140,0.692,football_soccer
25,visual.context,scoring in football,487.96,489.44,144,0.783,football_soccer
25,visual.context,scoring in football,622.6,623.76,174,0.977,football_soccer
25,visual.context,scoring in football,654.28,655.44,187,0.88,football_soccer
33,visual.context,penalty kick,77.68,80.28,22,0.706,football_soccer
33,visual.context,penalty kick,162.08,169.36,44,0.957,football_soccer
33,visual.context,penalty kick,178.08,178.28,46,0.852,football_soccer
33,visual.context,penalty kick,240.76,241.36,74,0.792,football_soccer
33,visual.context,penalty kick,448.16,448.8,133,0.859,football_soccer
33,visual.context,penalty kick,649.24,651.12,184,0.805,football_soccer
33,visual.context,penalty kick,658.6,659.04,189,0.798,football_soccer
33,visual.context,penalty kick,662.68,663.12,189,0.585,football_soccer
33,visual.context,penalty kick,685.24,685.44,197,0.638,football_soccer
46,visual.context,yellow card,171.2,171.36,46,0.667,football_soccer
55,visual.context,goal celebration,451.04,452.12,135,0.651,football_soccer
57,visual.context,sliding tackle,468.16,470.36,140,0.932,football_soccer
62,visual.context,corner kick,477.04,479.92,142,0.822,football_soccer
63,visual.context,kick-off,713.32,713.76,205,0.86,football_soccer

```
</details>


## Finding all appearances and mentions of brands and organizations

Brands and products have own category tag `brand_product` so we can filter
with option `--category brand_product`. We can then list all occurrences
of brands and products with mode [`list-occurrences`]:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-occurrences --category brand_product -- core_metadata.json
```
</summary>

Expected output:

```
detection ID,detection type,label,start second,end second,shot index,confidence,category tags
281,visual.context,logo,64.96,70.2,18,1.0,graphics brand_product logo
281,visual.context,logo,75.04,75.48,25,0.939,graphics brand_product logo
281,visual.context,logo,79.84,80.28,25,0.999,graphics brand_product logo
281,visual.context,logo,93.76,103.08,26,0.999,graphics brand_product logo
281,visual.context,logo,110.08,115.08,28,0.994,graphics brand_product logo
281,visual.context,logo,146.52,146.92,36,0.886,graphics brand_product logo
281,visual.context,logo,149.4,152.48,37,0.994,graphics brand_product logo
281,visual.context,logo,155.64,159.16,38,0.98,graphics brand_product logo
281,visual.context,logo,164.96,165.16,38,0.917,graphics brand_product logo
281,visual.context,logo,168.96,170.04,38,0.998,graphics brand_product logo
281,visual.context,logo,177.4,182.04,49,1.0,graphics brand_product logo
281,visual.context,logo,2985.12,2987.08,564,1.0,graphics brand_product logo
281,visual.context,logo,3293.12,3295.08,610,0.999,graphics brand_product logo
281,visual.context,logo,5143.24,5143.88,887,0.619,graphics brand_product logo

```
</details>


## Extracting all recognition concepts in a custom time segment

In order to list all detections found in range \[10, 20\] we can use
either mode [`list-detections-by-second`] or [`list-occurrences`] with
options `--start-second 10` and `--end-second 20`.

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections-by-second --start-second 10 --end-second 20 -- core_metadata.json
```
</summary>

Expected output:

```
second,timestamp,detection ID,detection type,confidence,label,Valossa concept ID,GKG concept ID
10,00:00:10,224,visual.context,1.0,night,TMiZLMrVQnoG,/m/01d74z
10,00:00:10,226,visual.context,0.998,star,aBKXPCLiTTti,/m/06ngk
10,00:00:10,239,visual.context,0.995,earth,pXhquTETC6Fl,/m/02j71
10,00:00:10,228,visual.context,1.0,space,1tGvOF84hZoa,/m/06wqb
10,00:00:10,238,visual.context,0.998,planet,n1Qd1YPhQ9Oa,/m/05qc_
10,00:00:10,225,visual.context,0.997,sky,ncHpvpjIVQWC,/m/01bqvp
10,00:00:10,237,visual.context,0.68,number,ekVGrZD-t4fL,/m/05fwb
10,00:00:10,235,visual.context,0.755,stage,5A7Ev1tIvuXG,/m/04_5hy
10,00:00:10,231,visual.context,0.999,universe,xChFhLPiSOIW,/m/07v7c
10,00:00:10,227,visual.context,1.0,midnight,QBRGrGoi9osg,/m/01kv7h
10,00:00:10,240,visual.context,0.709,theatre,nejV6v6mTYLc,/m/05npqn
10,00:00:10,595,audio.context,0.902,music,F4TQO8tKYNSL,/m/04rlf
10,00:00:10,640,visual.color,,color,,
11,00:00:11,224,visual.context,1.0,night,TMiZLMrVQnoG,/m/01d74z
11,00:00:11,226,visual.context,0.998,star,aBKXPCLiTTti,/m/06ngk
11,00:00:11,239,visual.context,0.997,earth,pXhquTETC6Fl,/m/02j71
11,00:00:11,228,visual.context,1.0,space,1tGvOF84hZoa,/m/06wqb
11,00:00:11,238,visual.context,0.998,planet,n1Qd1YPhQ9Oa,/m/05qc_
11,00:00:11,225,visual.context,0.997,sky,ncHpvpjIVQWC,/m/01bqvp
11,00:00:11,237,visual.context,0.528,number,ekVGrZD-t4fL,/m/05fwb
11,00:00:11,235,visual.context,0.874,stage,5A7Ev1tIvuXG,/m/04_5hy
11,00:00:11,231,visual.context,0.999,universe,xChFhLPiSOIW,/m/07v7c
11,00:00:11,227,visual.context,1.0,midnight,QBRGrGoi9osg,/m/01kv7h
11,00:00:11,240,visual.context,0.709,theatre,nejV6v6mTYLc,/m/05npqn
11,00:00:11,595,audio.context,0.9,music,F4TQO8tKYNSL,/m/04rlf
11,00:00:11,640,visual.color,,color,,
12,00:00:12,224,visual.context,1.0,night,TMiZLMrVQnoG,/m/01d74z
12,00:00:12,226,visual.context,0.995,star,aBKXPCLiTTti,/m/06ngk
12,00:00:12,239,visual.context,0.998,earth,pXhquTETC6Fl,/m/02j71
12,00:00:12,228,visual.context,1.0,space,1tGvOF84hZoa,/m/06wqb
12,00:00:12,238,visual.context,0.998,planet,n1Qd1YPhQ9Oa,/m/05qc_
12,00:00:12,225,visual.context,0.996,sky,ncHpvpjIVQWC,/m/01bqvp
12,00:00:12,235,visual.context,0.874,stage,5A7Ev1tIvuXG,/m/04_5hy
12,00:00:12,231,visual.context,0.999,universe,xChFhLPiSOIW,/m/07v7c
12,00:00:12,227,visual.context,1.0,midnight,QBRGrGoi9osg,/m/01kv7h
12,00:00:12,240,visual.context,0.793,theatre,nejV6v6mTYLc,/m/05npqn
12,00:00:12,595,audio.context,0.89,music,F4TQO8tKYNSL,/m/04rlf
12,00:00:12,640,visual.color,,color,,
13,00:00:13,224,visual.context,1.0,night,TMiZLMrVQnoG,/m/01d74z
13,00:00:13,226,visual.context,0.994,star,aBKXPCLiTTti,/m/06ngk
13,00:00:13,239,visual.context,0.999,earth,pXhquTETC6Fl,/m/02j71
13,00:00:13,228,visual.context,1.0,space,1tGvOF84hZoa,/m/06wqb
13,00:00:13,238,visual.context,0.999,planet,n1Qd1YPhQ9Oa,/m/05qc_
13,00:00:13,225,visual.context,0.996,sky,ncHpvpjIVQWC,/m/01bqvp
13,00:00:13,235,visual.context,0.874,stage,5A7Ev1tIvuXG,/m/04_5hy
13,00:00:13,231,visual.context,0.989,universe,xChFhLPiSOIW,/m/07v7c
13,00:00:13,227,visual.context,1.0,midnight,QBRGrGoi9osg,/m/01kv7h
13,00:00:13,240,visual.context,0.962,theatre,nejV6v6mTYLc,/m/05npqn
...
```
</details>

or

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-occurrences --start-second 10 --end-second 20 -- core_metadata.json
```
</summary>

Expected output:

```
detection ID,detection type,label,start second,end second,shot index,confidence,category tags
224,visual.context,night,1.52,15.16,0,1.0,natural_phenomena
224,visual.context,night,18.24,63.24,1,1.0,natural_phenomena
225,visual.context,sky,1.76,15.36,0,1.0,nonlive_natural
225,visual.context,sky,18.24,51.72,1,1.0,nonlive_natural
226,visual.context,star,1.76,15.16,0,1.0,nonlive_natural
227,visual.context,midnight,1.76,15.6,0,1.0,natural_phenomena
227,visual.context,midnight,18.24,51.48,1,1.0,natural_phenomena
228,visual.context,space,1.76,15.16,0,1.0,place_scene
231,visual.context,universe,2.72,15.16,0,0.999,place_scene nonlive_natural
235,visual.context,stage,6.8,12.16,0,0.999,place_scene
235,visual.context,stage,15.4,15.84,0,0.98,place_scene
237,visual.context,number,7.76,10.08,0,0.897,graphics
237,visual.context,number,15.4,15.84,0,0.872,graphics
238,visual.context,planet,8.48,15.16,0,0.999,place_scene nonlive_natural
239,visual.context,earth,8.48,15.16,0,0.999,place_scene nonlive_natural
240,visual.context,theatre,10.32,14.44,0,0.962,place_scene buildings_architecture
242,visual.context,evening,18.44,20.48,1,0.986,natural_phenomena
243,visual.context,dusk,18.44,20.04,1,0.988,natural_phenomena
244,visual.context,morning,18.68,20.04,1,0.989,natural_phenomena
245,visual.context,dawn,18.68,19.12,1,0.914,natural_phenomena
246,visual.context,skyline,18.68,19.12,1,0.85,place_scene
247,visual.context,sunlight,18.68,19.36,1,0.71,natural_phenomena
595,audio.context,music,0.0,20.0,0,0.902,music
596,audio.context,"bird vocalization, bird call, bird song",19.0,22.0,1,0.615,
597,audio.context,"chirp, tweet",20.0,22.0,1,0.6,
598,audio.context,bird,20.0,22.0,1,0.535,fauna
640,visual.color,color,0.0,6782.56,0,,

```
</details>


## Listing all visual object tags with category tags and appearance time sequences, ordered by the longest appearing at the top

In order to list all occurrances of visual objects we are using option
`--detection-type visual.context` with mode `list-occurrences`. On
default the occurrences are ordered by detection id so we need to use
option `--sort-by duration` to list longest occurrences first.

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-occurrences --detection-type visual.context --sort-by duration -- core_metadata.json
```
</summary>

Expected output:

```
detection ID,detection type,label,start second,end second,shot index,confidence,category tags
262,visual.context,window,3931.12,4002.4,712,1.0,home_garden
318,visual.context,clothing,3063.32,3101.08,580,1.0,fashion_wear
299,visual.context,furniture,4348.68,4376.12,784,1.0,home_garden
296,visual.context,wood,2455.32,2477.28,488,0.995,materials
247,visual.context,sunlight,1594.12,1613.04,335,0.994,natural_phenomena
328,visual.context,lady,6034.48,6051.04,1114,1.0,human_features
328,visual.context,lady,4236.52,4251.04,765,0.967,human_features
317,visual.context,hair,2869.32,2882.2,537,1.0,human_features
321,visual.context,adult,4348.48,4360.2,784,0.999,human_features
357,visual.context,speech,1253.32,1264.08,267,0.998,professions_work
318,visual.context,clothing,1455.16,1464.96,304,0.98,fashion_wear
385,visual.context,door,2422.0,2431.08,479,0.957,other_manmade_object
266,visual.context,face,5114.4,5122.64,879,0.992,human_features
296,visual.context,wood,3109.32,3117.08,582,0.951,materials
318,visual.context,clothing,6190.68,6198.04,1166,0.985,fashion_wear
298,visual.context,room,6352.24,6359.12,1220,0.948,place_scene home_garden
270,visual.context,person,5524.92,5531.36,972,1.0,human_features
318,visual.context,clothing,5266.48,5272.64,905,0.991,fashion_wear
297,visual.context,facade,6086.6,6092.36,1123,0.972,buildings_architecture
343,visual.context,people,4237.24,4242.72,765,0.95,human_features
334,visual.context,woman,901.48,906.72,200,0.98,human_features
438,visual.context,music,997.24,1002.24,217,0.984,music
265,visual.context,hand,4079.56,4084.2,744,1.0,human_features
318,visual.context,clothing,1791.88,1796.4,375,0.922,fashion_wear
357,visual.context,speech,1675.96,1680.24,351,0.997,professions_work
282,visual.context,symbol,66.16,70.2,19,0.97,graphics
305,visual.context,glasses,6651.32,6655.2,1292,0.992,human_features other_manmade_object
421,visual.context,groom,3448.68,3452.4,655,0.881,celebrations_holidays fashion_wear
236,visual.context,concert,2268.68,2272.2,468,0.796,music
227,visual.context,midnight,2595.76,2599.08,517,0.998,natural_phenomena
354,visual.context,crowd,5366.84,5370.04,927,0.992,human_life_social
448,visual.context,rock concert,1647.4,1650.48,350,0.991,music
235,visual.context,stage,2530.24,2533.08,502,0.984,place_scene
307,visual.context,projectile weapon,4404.32,4407.04,796,0.846,
321,visual.context,adult,1011.16,1013.76,218,0.999,human_features
567,visual.context,track,6126.76,6129.28,1132,0.999,place_scene traffic
236,visual.context,concert,951.88,954.24,208,0.802,music
588,visual.context,stone carving,6620.4,6622.64,1289,0.994,visual_arts_crafts
326,visual.context,house,2034.28,2036.4,423,0.947,place_scene buildings_architecture home_garden
318,visual.context,clothing,5388.32,5390.36,945,0.625,fashion_wear
310,visual.context,threatening person,3148.24,3150.2,584,0.659,content_compliance violence threat_of_violence
225,visual.context,sky,1616.44,1618.32,341,0.993,nonlive_natural
324,visual.context,iron,5488.24,5490.04,963,0.959,materials
482,visual.context,footwear,2413.56,2415.28,477,0.719,fashion_wear
317,visual.context,hair,4248.52,4250.12,767,0.674,human_features
301,visual.context,musical instrument,3989.76,3991.28,722,0.918,music
385,visual.context,door,709.0,710.4,163,0.975,other_manmade_object
562,visual.context,eyelash,5732.84,5734.2,1028,0.961,human_features
...
```
</details>

[`list-detections`]: Documentation#list-detections
[`list-detections-by-second`]: Documentation#list-detections-by-second
[`list-occurrences`]: Documentation#list-occurrences
[`list-categories`]: Documentation#list-categories
[`summary`]: Documentation#summary
[`plot`]: Documentation#plot
[`metadata-info`]: Documentation#metadata-info
