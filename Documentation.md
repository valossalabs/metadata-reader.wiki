# Documentation

* [Features](#main-modes)
    - [List detections](#list-detections)
    - [List detections by second](#list-detections-by-second)
    - [List categories](#list-categories)
    - [List occurrences](#list-occurrences)
    - [Summary](#summary)
    - [Plot](#plot)
    - [Metadata info](#metadata-info)

# Main Modes

This section provides information about specific features the program has with
examples on writing the commands. Most optional arguments can be combined with
each other to create more specific listing.

The examples on this page are shortened versions of output as the
output could normally contain even thousands of lines.

## List detections

This mode lists every detection in the metadata file. Without extra arguments
the usage looks like this:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections core_metadata.json
```
</summary>

Expected output:

```
detection ID,detection type,label,Valossa concept ID,GKG concept ID
16,human.face,face,,
32,human.face,face,,
48,human.face,face,,
64,human.face,face,,
80,human.face,face,,
96,human.face,face,,
112,human.face,face,,
128,human.face,face,,
144,human.face,face,,
160,human.face,face,,
176,human.face,face,,
192,human.face_group,face group,,
208,human.face_group,face group,,
225,visual.context,sky,ncHpvpjIVQWC,/m/01bqvp
243,visual.context,dusk,sclOp0gfY6XS,/m/01b3l7
259,visual.context,branch,YopRYCz131kf,/m/0b5gs
276,visual.context,gore,wpzt5ebvOkp3,
297,visual.context,facade,dcAPF-UBCA9y,/m/01x314
315,visual.context,eyewear,eQyfYM3K820P,/m/0j272k5
333,visual.context,black hair,y8ntqBRVU7aa,/m/0fc1fy
352,visual.context,public space,JGdAUHSuqxf7,/m/01lqfm
368,visual.context,wheel,PNhLunUEOQRH,/m/083wq
384,visual.context,van,fH7l-lDMRNoq,/m/0h2r6
400,visual.context,picture frame,EwSOMAd2JMYd,/m/06z37_
418,visual.context,meeting,QRFOJciVpq3g,/m/01h6cb
434,visual.context,cd,g37NDstoKblq,/m/01www
450,visual.context,sign,hQseHBqavzlh,/m/06zsq
467,visual.context,brick,FaiuAwX32I-k,/m/01g0g
484,visual.context,strangling,6tlEVBmjPSWu,/m/01_hlk
501,visual.context,melee combat,t3gO4IOZUuCy,/m/01jjts
517,visual.context,laugh,eglnTHBO8KDn,/m/01j3sz
533,visual.context,ship,b3YYtUbX1ee6,/m/06q74
550,visual.context,currency,usYD1zWqaR3q,/m/01q7l
566,visual.context,tunnel,42fDVF4wy1Uu,/m/0158vt
582,visual.context,portable communications device,kprloBafsAhC,/m/020fsy
598,audio.context,bird,azM7oyzc_KMK,/m/015p6
614,audio.context,singing bowl,K__347_scBiS,/m/0l14t7
630,audio.context,male,95bag2repe3d,/m/05zppz
646,audio.keyword.name.general,Mr. Dyle,,
662,audio.keyword.name.general,Canfield,,
678,audio.keyword.name.general,Donnie,,
694,audio.keyword.name.person,Peter Joshua,,
710,audio.keyword.name.person,Pamela,,
726,audio.keyword.name.person,Mouse,,
742,audio.keyword.name.person,Jimmy,,
758,audio.keyword.name.person,Lampert Lambert,,
774,audio.keyword.name.person,Kenan,,
790,audio.keyword.compliance,kiss,,
...
```
</details>

In this case the expected output would be `csv` *(comma separated list)*
formatted list to `sys.stdout` *(command line)*.

Program can be given extra arguments to limit the amount of detections listed.
In order to see all available arguments, run

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections --help
```
</summary>

Expected output:

```
usage: metareader list-detections [-h] [--output-file FILE] [-f {csv,free}]
                                  [-n N] [-t TYPE [TYPE ...]]
                                  [-c CATEGORY [CATEGORY ...]] [-l LABEL]
                                  [-p PERSON] [-i ID]
                                  [--detection-external-concept-id ONTOLOGY ID]
                                  [--min-confidence FLOAT]
                                  [--sort-by {prominence,detection_id}]
                                  [--extra-header {similar_to,gender} [{similar_to,gender} ...]]
                                  metadata_file

positional arguments:
  metadata_file         Valossa Core metadata file to examine

optional arguments:
  -h, --help            show this help message and exit
  --output-file FILE    Output results to FILE instead of stdout.
  -f {csv,free}, --output-format {csv,free}
                        Choose one of the supported output formats.
  -n N, --n-most-prominent-detections-per-type N
                        List only N most prominent detections from each
                        detection type, N given by user
  -t TYPE [TYPE ...], --detection-types TYPE [TYPE ...]
                        Space-separated list of detection types to read.
  -c CATEGORY [CATEGORY ...], --category CATEGORY [CATEGORY ...]
                        Space separated list of categories.
  -l LABEL, --detection-label LABEL
                        Detection label to read. Example: dog
  -p PERSON, --detection-persons PERSON
                        Comma-separated list of person names to read. Example:
                        "George Clooney,*Willis"
  -i ID, --detection-valossa-cid ID
                        Comma-separated list of Valossa Concept IDs to read.
                        Example: "sEl5Jb8H_WG7"
  --detection-external-concept-id ONTOLOGY ID
                        Name of external ontology followed by comma-separated
                        list of Concept IDs to read. Example: gkg "/m/01j61q"
  --min-confidence FLOAT
                        Specify minimum confidence from 0.5 to 1. Valossa
                        metadata does not have entries below 0.5 confidence.
                        Note that some detection types does not have
                        confidence field and in that case this argument is
                        ignored.
  --sort-by {prominence,detection_id}
                        Sort by selected method. Default: sort by detection ID
  --extra-header {similar_to,gender} [{similar_to,gender} ...]
                        Use this option to select extra headers for output.

```
</details>

### `--output-file`

Forward output to file instead of stdout. The program will overwrite a
existing file. In error situations make sure that the path to the file
exists and that the program has write rights.

### `--output-format`

This feature allows user to choose one of the supported output format. Default
format is `csv`, which was shown before. Other possible format is `free` which
aims to present more readable version in command line environment.

To get more human readable version, one can type:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections core_metadata.json --output-format free
```
</summary>

Expected output:

```
detection ID           detection type                           label   Valossa concept ID   GKG concept ID  
16                         human.face                            face                                        
32                         human.face                            face                                        
48                         human.face                            face                                        
64                         human.face                            face                                        
80                         human.face                            face                                        
96                         human.face                            face                                        
112                        human.face                            face                                        
128                        human.face                            face                                        
144                        human.face                            face                                        
160                        human.face                            face                                        
176                        human.face                            face                                        
192                  human.face_group                      face group                                        
208                  human.face_group                      face group                                        
225                    visual.context                             sky         ncHpvpjIVQWC        /m/01bqvp  
243                    visual.context                            dusk         sclOp0gfY6XS        /m/01b3l7  
259                    visual.context                          branch         YopRYCz131kf         /m/0b5gs  
276                    visual.context                            gore         wpzt5ebvOkp3                   
297                    visual.context                          facade         dcAPF-UBCA9y        /m/01x314  
315                    visual.context                         eyewear         eQyfYM3K820P       /m/0j272k5  
333                    visual.context                      black hair         y8ntqBRVU7aa        /m/0fc1fy  
352                    visual.context                    public space         JGdAUHSuqxf7        /m/01lqfm  
368                    visual.context                           wheel         PNhLunUEOQRH         /m/083wq  
384                    visual.context                             van         fH7l-lDMRNoq         /m/0h2r6  
400                    visual.context                   picture frame         EwSOMAd2JMYd        /m/06z37_  
418                    visual.context                         meeting         QRFOJciVpq3g        /m/01h6cb  
434                    visual.context                              cd         g37NDstoKblq         /m/01www  
450                    visual.context                            sign         hQseHBqavzlh         /m/06zsq  
467                    visual.context                           brick         FaiuAwX32I-k         /m/01g0g  
484                    visual.context                      strangling         6tlEVBmjPSWu        /m/01_hlk  
501                    visual.context                    melee combat         t3gO4IOZUuCy        /m/01jjts  
517                    visual.context                           laugh         eglnTHBO8KDn        /m/01j3sz  
533                    visual.context                            ship         b3YYtUbX1ee6         /m/06q74  
550                    visual.context                        currency         usYD1zWqaR3q         /m/01q7l  
566                    visual.context                          tunnel         42fDVF4wy1Uu        /m/0158vt  
582                    visual.context  portable communications device         kprloBafsAhC        /m/020fsy  
598                     audio.context                            bird         azM7oyzc_KMK         /m/015p6  
614                     audio.context                    singing bowl         K__347_scBiS        /m/0l14t7  
630                     audio.context                            male         95bag2repe3d        /m/05zppz  
646          audio.keyword.name.general                        Mr. Dyle                                        
662          audio.keyword.name.general                        Canfield                                        
678          audio.keyword.name.general                          Donnie                                        
694          audio.keyword.name.person                    Peter Joshua                                        
710          audio.keyword.name.person                          Pamela                                        
726          audio.keyword.name.person                           Mouse                                        
742          audio.keyword.name.person                           Jimmy                                        
758          audio.keyword.name.person                 Lampert Lambert                                        
774          audio.keyword.name.person                           Kenan                                        
790          audio.keyword.compliance                            kiss                                        
...
```
</details>

### `--detection-types`

Space separated list of detection types. Narrows the list to only include
detections of specified type(s). Up-to-date list of available types can be found at
[Valossa API Documentation](https://portal.valossa.com/portal/apidocs#detectiontypes)
website. If I would like to have earlier list to narrow down to include just
detections with `visual.context` type:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections core_metadata.json --detection-types visual.context
```
</summary>

Expected output:

```
detection ID,detection type,label,Valossa concept ID,GKG concept ID
227,visual.context,midnight,QBRGrGoi9osg,/m/01kv7h
231,visual.context,universe,xChFhLPiSOIW,/m/07v7c
236,visual.context,concert,tZspOGAlsyvO,/m/01jddz
240,visual.context,theatre,nejV6v6mTYLc,/m/05npqn
245,visual.context,dawn,GABzSmUvbnUR,/m/01b3kg
249,visual.context,fog,ADmYT8rT_lJK,/m/0g2z8
253,visual.context,wind,1mG3pQfz9emb,/m/03m9d0z
257,visual.context,overhead power line,2vA7GSeDIZco,/m/04w7nv
261,visual.context,woody plant,biTVmGQQ2_zp,/m/02hnx9
265,visual.context,hand,lWGax-wxSKkZ,/m/0k65p
270,visual.context,person,nGXCzd_Fk2wD,/m/01g317
274,visual.context,fluid,6OcOO9yVl9oI,/m/02yfx
280,visual.context,wave,L-ztIY-16X1J,/m/02p0sll
284,visual.context,spiral,QCBcnZDjDwqa,/m/0gn_f
291,visual.context,snow,4AxndhSkkmtF,/m/06_dn
295,visual.context,cityscape,GSJR4mWvskb7,/m/034z7h
299,visual.context,furniture,Dl9Ji_0smIO5,/m/0c_jw
305,visual.context,glasses,O4Og55vOTXcA,
309,visual.context,aiming with a gun,lVWHbppgJX93,
313,visual.context,shadow,CJz-eIKwbY5c,/m/01ft8k
317,visual.context,hair,lC4vVLdd5huQ,/m/03q69
322,visual.context,moustache,pPoFRVfjw3O9,/m/0bby24z
326,visual.context,house,zHEJuVrgONYA,/m/03jm5
331,visual.context,lip,7YbH-0o_ZSDB,/m/06pj2k
337,visual.context,cheek,WsvcZNftj5r6,/m/037p5b
341,visual.context,estate,hXDoQ3OzfChO,/m/038t8_
346,visual.context,smoking,ka8yMr6_Q9WW,/m/02vxs3q
350,visual.context,aviation,LNkyzhOawJ4r,/m/0fzyg
354,visual.context,crowd,Z6g0eYe6WZl0,/m/03qtwd
358,visual.context,rock,_qNaykAUexhk,/m/01cbzq
362,visual.context,urban area,fL8kKOyI2fI9,/m/039jbq
366,visual.context,perennial plant,FbXt6kV4HaU2,/m/036p57
370,visual.context,family car,Yc2PMXoqNEME,/m/088l6h
374,visual.context,antique car,zMvzu4zIVmo3,/m/025qfg
378,visual.context,performance car,UUHHHv-Zq5U6,/m/06j11d
382,visual.context,traffic,vT3NO_rEBnV9,/m/0btp2
386,visual.context,spring,PwQDMj_HsFPb,/m/01txr2
390,visual.context,baby,Dxa3ZX1FlLbs,/m/0jnvp
394,visual.context,ceiling,6YtszPrWdnGR,/m/03gfsp
398,visual.context,hall,YIUYyzGo2_ft,/m/0d4vn
402,visual.context,column,MtQwsMD6bZZW,/m/01_m7
406,visual.context,lobby,NkHyeSZ-eLUB,/m/027dwg0
411,visual.context,chin,H28adkY0O9wA,/m/0f9swq
416,visual.context,sitting,Dl9FR6zmJNQQ,/m/015c4z
420,visual.context,formal wear,TGTrOHfOTaK4,/m/02w3_2
424,visual.context,nail,XU773lq6-w_3,/m/023j4r
428,visual.context,gadget,Ltqf4n-x7upy,/m/02mf1n
432,visual.context,electronics,VdnrsOuyiDMO,/m/02mrp
...
```
</details>

You can also look for multiple types at same time by writing the types separated
by space:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections core_metadata.json --detection-types visual.context audio.context
```
</summary>

Expected output:

```
detection ID,detection type,label,Valossa concept ID,GKG concept ID
227,visual.context,midnight,QBRGrGoi9osg,/m/01kv7h
231,visual.context,universe,xChFhLPiSOIW,/m/07v7c
236,visual.context,concert,tZspOGAlsyvO,/m/01jddz
240,visual.context,theatre,nejV6v6mTYLc,/m/05npqn
245,visual.context,dawn,GABzSmUvbnUR,/m/01b3kg
249,visual.context,fog,ADmYT8rT_lJK,/m/0g2z8
253,visual.context,wind,1mG3pQfz9emb,/m/03m9d0z
257,visual.context,overhead power line,2vA7GSeDIZco,/m/04w7nv
261,visual.context,woody plant,biTVmGQQ2_zp,/m/02hnx9
265,visual.context,hand,lWGax-wxSKkZ,/m/0k65p
270,visual.context,person,nGXCzd_Fk2wD,/m/01g317
274,visual.context,fluid,6OcOO9yVl9oI,/m/02yfx
280,visual.context,wave,L-ztIY-16X1J,/m/02p0sll
284,visual.context,spiral,QCBcnZDjDwqa,/m/0gn_f
291,visual.context,snow,4AxndhSkkmtF,/m/06_dn
295,visual.context,cityscape,GSJR4mWvskb7,/m/034z7h
299,visual.context,furniture,Dl9Ji_0smIO5,/m/0c_jw
305,visual.context,glasses,O4Og55vOTXcA,
309,visual.context,aiming with a gun,lVWHbppgJX93,
313,visual.context,shadow,CJz-eIKwbY5c,/m/01ft8k
317,visual.context,hair,lC4vVLdd5huQ,/m/03q69
322,visual.context,moustache,pPoFRVfjw3O9,/m/0bby24z
326,visual.context,house,zHEJuVrgONYA,/m/03jm5
331,visual.context,lip,7YbH-0o_ZSDB,/m/06pj2k
337,visual.context,cheek,WsvcZNftj5r6,/m/037p5b
341,visual.context,estate,hXDoQ3OzfChO,/m/038t8_
346,visual.context,smoking,ka8yMr6_Q9WW,/m/02vxs3q
350,visual.context,aviation,LNkyzhOawJ4r,/m/0fzyg
354,visual.context,crowd,Z6g0eYe6WZl0,/m/03qtwd
358,visual.context,rock,_qNaykAUexhk,/m/01cbzq
362,visual.context,urban area,fL8kKOyI2fI9,/m/039jbq
366,visual.context,perennial plant,FbXt6kV4HaU2,/m/036p57
370,visual.context,family car,Yc2PMXoqNEME,/m/088l6h
374,visual.context,antique car,zMvzu4zIVmo3,/m/025qfg
378,visual.context,performance car,UUHHHv-Zq5U6,/m/06j11d
382,visual.context,traffic,vT3NO_rEBnV9,/m/0btp2
386,visual.context,spring,PwQDMj_HsFPb,/m/01txr2
390,visual.context,baby,Dxa3ZX1FlLbs,/m/0jnvp
394,visual.context,ceiling,6YtszPrWdnGR,/m/03gfsp
398,visual.context,hall,YIUYyzGo2_ft,/m/0d4vn
402,visual.context,column,MtQwsMD6bZZW,/m/01_m7
406,visual.context,lobby,NkHyeSZ-eLUB,/m/027dwg0
411,visual.context,chin,H28adkY0O9wA,/m/0f9swq
416,visual.context,sitting,Dl9FR6zmJNQQ,/m/015c4z
420,visual.context,formal wear,TGTrOHfOTaK4,/m/02w3_2
424,visual.context,nail,XU773lq6-w_3,/m/023j4r
428,visual.context,gadget,Ltqf4n-x7upy,/m/02mf1n
432,visual.context,electronics,VdnrsOuyiDMO,/m/02mrp
...
```
</details>

### `--detection-label`

Narrows the list to only include detections of specified label. If you need to
find if there is label named `car` you can write following:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections core_metadata.json --detection-label car
```
</summary>

Expected output:

```
detection ID,detection type,label,Valossa concept ID,GKG concept ID
349,visual.context,car,AqxmlU8SG4L1,/m/0k4j
621,audio.context,car,AqxmlU8SG4L1,/m/0k4j

```
</details>

### `--detection-persons`

This feature lists detections which have been identified as known person with
some confidence. The metadata has optional `similar_to` field for `human.face`
detections if match is found. Note that usually metadata file does not have
information of every detected person.

The command to list persons with last name Hepburn:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections core_metadata.json --detection-persons "*Hepburn"
```
</summary>

Expected output:

```
detection ID,detection type,label,Valossa concept ID,GKG concept ID,similar to
1,human.face,face,,,Audrey Hepburn

```
</details>

Note that we need to use *quotation marks* in order to prevent shell expansion of the
asterisk (could also use shell escape character).
Also when listing persons with their full name, remember to add the *quotation marks*,
because of the single whitespace between names.

### `--detection-valossa-cid`

If you know the specific **Valossa Concept ID** you can use this feature to find
out if the metadata file contains detections of the same id. For label
`automobile` the Valossa Concept ID is `AqxmlU8SG4L1` and command would look
like:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections core_metadata.json --detection-valossa-cid AqxmlU8SG4L1
```
</summary>

Expected output:

```
detection ID,detection type,label,Valossa concept ID,GKG concept ID
349,visual.context,car,AqxmlU8SG4L1,/m/0k4j
621,audio.context,car,AqxmlU8SG4L1,/m/0k4j

```
</details>

### `--detection-external-concept-id`

If you know the specific concept id for supported ontology, like **Google Knowledge Graph**,
you can use this feature to find out if the metadata file contains detections of
the id. For label `automobile` the Google Knowledge Graph ID is `/m/05r655`
and command would look like:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections core_metadata.json --detection-external-concept-id gkg /m/0k4j
```
</summary>

Expected output:

```
detection ID,detection type,label,Valossa concept ID,GKG concept ID
349,visual.context,car,AqxmlU8SG4L1,/m/0k4j
621,audio.context,car,AqxmlU8SG4L1,/m/0k4j

```
</details>

The command has two parameters, `ontology` and `concept id`. Ontology parameter
has to be equal to the field in `ext_refs`.

### `--min-confidence`

You can limit the list on placing minimum confidence level. This allows you to
see only detections of certain confidence level.

Confidence level is decimal number between 0.5 and 1 (50% and 100%
respectively). This feature looks into those confidence levels and
compares them to user specified value. If there is occurrence with higher or
equal value compared to the user input, the detection is listed.

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections core_metadata.json --min-confidence 0.95
```
</summary>

Expected output:

```
detection ID,detection type,label,Valossa concept ID,GKG concept ID
10,human.face,face,,
13,human.face,face,,
21,human.face,face,,
30,human.face,face,,
35,human.face,face,,
39,human.face,face,,
42,human.face,face,,
50,human.face,face,,
66,human.face,face,,
69,human.face,face,,
80,human.face,face,,
85,human.face,face,,
92,human.face,face,,
106,human.face,face,,
120,human.face,face,,
129,human.face,face,,
141,human.face,face,,
146,human.face,face,,
150,human.face,face,,
158,human.face,face,,
166,human.face,face,,
169,human.face,face,,
173,human.face,face,,
176,human.face,face,,
181,human.face,face,,
183,human.face,face,,
225,visual.context,sky,ncHpvpjIVQWC,/m/01bqvp
227,visual.context,midnight,QBRGrGoi9osg,/m/01kv7h
229,visual.context,nebula,YzPOkWaXOSyF,/m/05fny
231,visual.context,universe,xChFhLPiSOIW,/m/07v7c
235,visual.context,stage,5A7Ev1tIvuXG,/m/04_5hy
237,visual.context,number,ekVGrZD-t4fL,/m/05fwb
239,visual.context,earth,pXhquTETC6Fl,/m/02j71
242,visual.context,evening,hN4sbU9qVP-R,/m/04mx32
244,visual.context,morning,F4526ytuS4TJ,/m/02_ktj
246,visual.context,skyline,a8CGeZaccqP7,/m/0204fg
248,visual.context,cloud,2DDrhba88uc5,/m/0csby
250,visual.context,mist,SW_zSv8G2Y8c,/m/01bqwh
253,visual.context,wind,1mG3pQfz9emb,/m/03m9d0z
255,visual.context,sunset,135L8GgOvMvb,/m/01b2w5
258,visual.context,electrical supply,a3JZ1bSbZjye,/m/0cmsl0l
260,visual.context,plant,-HnZlIZv2IEy,/m/05s2s
262,visual.context,window,fnmBmrd_erD8,/m/0d4v4
264,visual.context,eye,H6a7yXxFcbz1,/m/014sv8
266,visual.context,face,yUVtPDOtsGqO,/m/0dzct
269,visual.context,head,VoKIdlTS-2_K,/m/04hgtk
271,visual.context,mouth,j9We1stSQyCx,/m/0283dt1
273,visual.context,liquid,D4WRKBHgDsPf,/m/04k94
...
```
</details>

Maximum confidence for each occurrence of a detection is located at `c_max`
field (except `human.face`). In the `by_second` detection grouping the
occurrences have `c` field which is confidence that the occurrence is the
detected concept at that speficic time.

For `human.face` detection type there are confidences for `gender` and
`similar_to` fields.

### `--n-most-prominent-detections-per-type`

The metadata has detection ids listed in `by_detection_type` field. By design,
the detections are ordered based on prominence in metadata so that most
important detections are listed first. We can specify the amount of detections
listed per type with this feature and most important detections should be at
top.

For listing ten most prominent detections per each type we can write:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections core_metadata.json --n-most-prominent-detections-per-type 10
```
</summary>

Expected output:

```
detection ID,detection type,label,Valossa concept ID,GKG concept ID
1,human.face,face,,
2,human.face,face,,
3,human.face,face,,
4,human.face,face,,
5,human.face,face,,
6,human.face,face,,
7,human.face,face,,
8,human.face,face,,
9,human.face,face,,
10,human.face,face,,

```
</details>


### `--extra-header`

You can add a few extra headers to the output with this option. Currently
_similar_to_ and _gender_ headers are supported. The example above returned the ten
most prominent detections from type _human.face_ so in order to have more information
on them we could add `--extra-header similar_to gender` to the command:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections core_metadata.json --n-most-prominent-detections-per-type 10 --extra-header similar_to gender
```
</summary>

Expected output:

```
detection ID,detection type,label,Valossa concept ID,GKG concept ID,similar to,gender
1,human.face,face,,,Audrey Hepburn,female
2,human.face,face,,,unknown male,male
3,human.face,face,,,unknown male,male
4,human.face,face,,,unknown female,female
5,human.face,face,,,Frank Sinatra,male
6,human.face,face,,,unknown male,male
7,human.face,face,,,unknown female,female
8,human.face,face,,,Elton John,male
9,human.face,face,,,unknown male,male
10,human.face,face,,,unknown male,male

```
</details>

### `--sort-by`

You can sort detections based on their prominence or detection ID. The prominence ordering is found at
_detection_groupings_ -> _by_detection_type_ -structure in the core metadata.

### `--category`

With this option you can list all detections from specific categories by giving
space separated list of category tags after this option. List of all available
category tags can be found at [Valossa API Documentation
](https://portal.valossa.com/portal/apidocs#detectioncategories)

Example command:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-occurrences core_metadata.json --category content_compliance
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

### Combining

Every command introduced earlier can be combined to limit detections listed
with more specific way. You can, for example, look for ten most prominent
detections with type `visual.context` and minimum confidence level of 0.99
(with shorter options):

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections core_metadata.json -t visual.context --min-confidence 0.99 -n 10
```
</summary>

Expected output:

```
detection ID,detection type,label,Valossa concept ID,GKG concept ID
224,visual.context,night,TMiZLMrVQnoG,/m/01d74z
225,visual.context,sky,ncHpvpjIVQWC,/m/01bqvp
226,visual.context,star,aBKXPCLiTTti,/m/06ngk
227,visual.context,midnight,QBRGrGoi9osg,/m/01kv7h
228,visual.context,space,1tGvOF84hZoa,/m/06wqb
229,visual.context,nebula,YzPOkWaXOSyF,/m/05fny
230,visual.context,galaxy,QNWVeDsHrcOb,/m/039b5
231,visual.context,universe,xChFhLPiSOIW,/m/07v7c

```
</details>

The output would be list of detections with type `visual.context`, maximum of
`10` entries and minimum confidence level of `0.99`.

## List detections by second

This feature lists detections present on each second.

Most basic command would be:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections-by-second core_metadata.json
```
</summary>

Expected output:

```
second,timestamp,detection ID,detection type,confidence,label,Valossa concept ID,GKG concept ID
99,00:01:39,640,visual.color,,color,,
228,00:03:48,270,visual.context,1.0,person,nGXCzd_Fk2wD,/m/01g317
294,00:04:54,235,visual.context,1.0,stage,5A7Ev1tIvuXG,/m/04_5hy
352,00:05:52,244,visual.context,0.537,morning,F4526ytuS4TJ,/m/02_ktj
423,00:07:03,260,visual.context,0.959,plant,-HnZlIZv2IEy,/m/05s2s
475,00:07:55,268,visual.context,0.998,nose,otgF-uEXOGA-,/m/0k0pj
532,00:08:52,270,visual.context,1.0,person,nGXCzd_Fk2wD,/m/01g317
593,00:09:53,235,visual.context,1.0,stage,5A7Ev1tIvuXG,/m/04_5hy
651,00:10:51,393,visual.context,0.995,living room,H0RA3YWfv7-7,/m/03f6tq
710,00:11:50,962,audio.speech,,May I see it please?,,
773,00:12:53,303,visual.context,0.883,meal,-4QuFBKdgamG,/m/0krfg
814,00:13:34,263,visual.context,0.554,glass,wv_JyJtNJVzI,/m/039jq
870,00:14:30,397,visual.context,0.614,window treatment,7qqmCcKj_MQ2,/m/0n42jw2
924,00:15:24,434,visual.context,0.885,cd,g37NDstoKblq,/m/01www
993,00:16:33,242,visual.context,0.969,evening,hN4sbU9qVP-R,/m/04mx32
1065,00:17:45,52,human.face,,face,,
1140,00:19:00,321,visual.context,0.996,adult,o8A5p-pxTvib,/m/016c68
1189,00:19:49,317,visual.context,0.989,hair,lC4vVLdd5huQ,/m/03q69
1242,00:20:42,397,visual.context,1.0,window treatment,7qqmCcKj_MQ2,/m/0n42jw2
1296,00:21:36,297,visual.context,0.564,facade,dcAPF-UBCA9y,/m/01x314
1351,00:22:31,45,human.face,,face,,
1403,00:23:23,270,visual.context,1.0,person,nGXCzd_Fk2wD,/m/01g317
1462,00:24:22,235,visual.context,0.987,stage,5A7Ev1tIvuXG,/m/04_5hy
1513,00:25:13,326,visual.context,0.905,house,zHEJuVrgONYA,/m/03jm5
1558,00:25:58,640,visual.color,,color,,
1612,00:26:52,261,visual.context,0.651,woody plant,biTVmGQQ2_zp,/m/02hnx9
1678,00:27:58,361,visual.context,0.931,crop,IuAYvmzfTTre,/m/0263lr1
1737,00:28:57,1,human.face,,face,,
1791,00:29:51,599,audio.context,0.968,speech,k1rchz3QwDwk,/m/09x0r
1853,00:30:53,270,visual.context,1.0,person,nGXCzd_Fk2wD,/m/01g317
1904,00:31:44,305,visual.context,0.97,glasses,O4Og55vOTXcA,
1965,00:32:45,326,visual.context,0.979,house,zHEJuVrgONYA,/m/03jm5
2023,00:33:43,2,human.face,,face,,
2081,00:34:41,265,visual.context,0.775,hand,lWGax-wxSKkZ,/m/0k65p
2149,00:35:49,242,visual.context,1.0,evening,hN4sbU9qVP-R,/m/04mx32
2213,00:36:53,1175,audio.speech,,thought we had an agreement. Now the girl trust,,
2274,00:37:54,1,human.face,,face,,
2338,00:38:58,298,visual.context,1.0,room,IsgDmSJBWjnl,/m/06ht1
2399,00:39:59,317,visual.context,1.0,hair,lC4vVLdd5huQ,/m/03q69
2446,00:40:46,328,visual.context,1.0,lady,Fcwa4-esfKme,/m/02pkb8
2505,00:41:45,326,visual.context,0.971,house,zHEJuVrgONYA,/m/03jm5
2553,00:42:33,308,visual.context,0.572,gun,tN6gpfG5Fmlc,/m/034qg
2600,00:43:20,326,visual.context,0.979,house,zHEJuVrgONYA,/m/03jm5
2655,00:44:15,270,visual.context,0.999,person,nGXCzd_Fk2wD,/m/01g317
2714,00:45:14,640,visual.color,,color,,
2797,00:46:37,235,visual.context,0.999,stage,5A7Ev1tIvuXG,/m/04_5hy
2856,00:47:36,599,audio.context,0.988,speech,k1rchz3QwDwk,/m/09x0r
2909,00:48:29,266,visual.context,1.0,face,yUVtPDOtsGqO,/m/0dzct
...
```
</details>

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections-by-second --help
```
</summary>

Expected output:

```
usage: metareader list-detections-by-second [-h] [--output-file FILE]
                                            [-f {csv,free,srt}]
                                            [-t TYPE [TYPE ...]]
                                            [-c CATEGORY [CATEGORY ...]]
                                            [-l LABEL] [-p PERSON] [-i ID]
                                            [--detection-external-concept-id ONTOLOGY ID]
                                            [--min-confidence FLOAT]
                                            [--start-second START_SECOND]
                                            [--length-seconds LENGTH_SECONDS]
                                            [--end-second END_SECOND]
                                            [--short] [--sentiment]
                                            [--extra-header {similar_to,gender,valence} [{similar_to,gender,valence} ...]]
                                            metadata_file

positional arguments:
  metadata_file         Valossa Core metadata file to examine

optional arguments:
  -h, --help            show this help message and exit
  --output-file FILE    Output results to FILE instead of stdout.
  -f {csv,free,srt}, --output-format {csv,free,srt}
                        Choose one of the supported output formats.
  -t TYPE [TYPE ...], --detection-types TYPE [TYPE ...]
                        Space-separated list of detection types to read.
  -c CATEGORY [CATEGORY ...], --category CATEGORY [CATEGORY ...]
                        Space separated list of categories. Asterisk (*)
                        wildcards can be used. If used from shell, remember to
                        use quotation marks with asterisk. Example:
                        human.face,"*iab*"
  -l LABEL, --detection-label LABEL
                        Detection label to read. Example: dog
  -p PERSON, --detection-persons PERSON
                        Comma-separated list of person names to read. Example:
                        "George Clooney,*Willis"
  -i ID, --detection-valossa-cid ID
                        Comma-separated list of Valossa Concept IDs to read.
                        Example: "sEl5Jb8H_WG7"
  --detection-external-concept-id ONTOLOGY ID
                        Name of external ontology followed by comma-separated
                        list of Concept IDs to read. Example: gkg "/m/01j61q"
  --min-confidence FLOAT
                        Specify minimum confidence from 0.5 to 1. Valossa
                        metadata does not have entries below 0.5 confidence.
                        Note that some detection types does not have
                        confidence field and in that case this argument is
                        ignored.
  --start-second START_SECOND
                        Specifies the start-position of the examined time
                        interval as seconds from beginning (default: 0)
  --length-seconds LENGTH_SECONDS
                        Specifies the length of the examined time interval as
                        seconds. If left out, then all remaining seconds after
                        the --start-second position are examined
  --end-second END_SECOND
                        Specifies the end-position of the examined time
                        interval as seconds from beginning (default: until the
                        end of video)
  --short               Shorter version. Each row has timestamp followed by
                        labels detected at that time. Note that each row has
                        variable amount of labels so csv might not be as
                        usable.
  --sentiment           List sentimental data in the core metadata file.
                        Sentiment Analysis is not currentlypart of the Core
                        Capabilities, so be sure to enable it beforehand.
  --extra-header {similar_to,gender,valence} [{similar_to,gender,valence} ...]
                        Use this option to select extra headers for output.

```
</details>

Most of the arguments work exactly same way as with `list-detections` and you can check
help there.

### `--output-format`

Difference compared to `list-detections` is that SubRip file format `srt` is
available. After saving the output into file you can watch the media subtitled
with for example `visual.context` detections. Example:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections-by-second core_metadata.json -f srt
```
</summary>

Expected output:

```
1
reflection, black, railroad car, train, railway
53
signage, percussion, window, yellow, logo, reflection
00:03:49,350 --> 00:03:51,350

, color, speech, light, reflection, person, medium shot, music, unknown male, morning, cloud,
183
portrait, door, wood, plant, head, face, hair, beauty, unknown female, face group, unknown male, driving, vintage car, bumper, antique car, wheel, sports car, transport, windshield, car
00:08:11,750 --> 00:08:13,750

, color, light, room, speech, furniture, window, musician,
311
clothing, glasses, unknown male, musician, stage, obviously one ticket of Passage to South America, conversation, living room, Passage to South America, America, sitting
00:12:35,400 --> 00:12:37,400

, color, light, black, window, room, night, speech, reflection, house, furniture,
439
reflection, musician, speech, Audrey Hepburn, face group, unknown female, evening, midnight, thing I really knew about trials was his name now. It seems I didn't even, window, face group, concert
00:17:01,100 --> 00:17:03,100

, color, light, music,
567
furniture, living room, house, window blind, chicken and liverwurst. No. Thank you. Mrs. Lampert., threatening person, Mrs. Lampert, Lampert, mrs, Do you know what CIA is I don't suppose it's an airline is it?, office, window treatment, conversation, CIA
00:21:24,020 --> 00:21:26,020

, color, light, person, black, speech, window, night,
695
door, to both my office and my apartment and please don't tell anyone about, Audrey Hepburn, hand, arm, classical music, muscle, reflection, string instrument, clothing, threatening person, musician, musical instrument, limb, coming to see us today. It could prove fatal for them as well as
00:25:51,790 --> 00:25:53,790

, color, light, night, reflection, stage, concert, musician, speech,
823
black, nose, face, head, Audrey Hepburn, beauty, lady, adult, mouth, hair, photo shoot, sunlight
00:30:16,340 --> 00:30:18,340

, color, light, black, person, stage, music,
951
music, wood, room, person, medium shot, door, with you? Know what? nothing, Audrey Hepburn, furniture
00:34:40,700 --> 00:34:42,700

, color, light, black, night, stage, midnight, reflection, speech,
1079
night, furniture, speech, wood, door, house, clothing, shadow, ceiling, music
00:39:05,150 --> 00:39:07,150

, color, light, black, night, person, window, room, speech,
1207
music, Audrey Hepburn, glass, lady, photo shoot, wood, head, iron, blond, hair, house, beauty, clothing, portrait, adult, woman, door, crop, limb
...
```
</details>

If you need speech-to-text transcript as srt instead, you can download
that from the [portal](https://portal.valossa.com/) and via [API request
](https://portal.valossa.com/portal/apidocs#speechtotextdownload).

### `--min-confidence`

Difference compared to `list-detections` is that labels can have different
confidence level on each second. This feature reduces labels on-second basis
rather than being simple on-off switch like in `list-detections`.

### `--start-second`

This is one of three arguments to limit timeline listed. Only two can be used
simultaneously.

### `--length-seconds`

This is one of three arguments to limit timeline listed. Only two can be used
simultaneously.

### `--end-second`

This is one of three arguments to limit timeline listed. Only two can be used
simultaneously. Example:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections-by-second core_metadata.json --start-second 600 --end-second 610
```
</summary>

Expected output:

```
second,timestamp,detection ID,detection type,confidence,label,Valossa concept ID,GKG concept ID
600,00:10:00,940,audio.speech,,husband possessed the ticket of passage on the mountain guapi itself,,
600,00:10:00,262,visual.context,0.909,window,fnmBmrd_erD8,/m/0d4v4
600,00:10:00,302,visual.context,0.99,musician,ejAP0q_P11wh,/m/09jwl
600,00:10:00,321,visual.context,0.662,adult,o8A5p-pxTvib,/m/016c68
600,00:10:00,417,visual.context,0.637,string instrument,rZLO6Yi6gLD5,/m/011_f4
600,00:10:00,270,visual.context,1.0,person,nGXCzd_Fk2wD,/m/01g317
600,00:10:00,599,audio.context,0.992,speech,k1rchz3QwDwk,/m/09x0r
601,00:10:01,2,human.face,,face,,
601,00:10:01,310,visual.context,0.349,threatening person,k7uVCaSuc7Kz,
601,00:10:01,415,visual.context,0.995,conversation,05sTzq30uQkH,/m/01h8n0
601,00:10:01,302,visual.context,0.989,musician,ejAP0q_P11wh,/m/09jwl
601,00:10:01,262,visual.context,0.803,window,fnmBmrd_erD8,/m/0d4v4
601,00:10:01,417,visual.context,0.555,string instrument,rZLO6Yi6gLD5,/m/011_f4
601,00:10:01,270,visual.context,1.0,person,nGXCzd_Fk2wD,/m/01g317
601,00:10:01,640,visual.color,,color,,
602,00:10:02,940,audio.speech,,husband possessed the ticket of passage on the mountain guapi itself,,
602,00:10:02,299,visual.context,0.952,furniture,Dl9Ji_0smIO5,/m/0c_jw
602,00:10:02,357,visual.context,0.995,speech,k1rchz3QwDwk,/m/09x0r
602,00:10:02,262,visual.context,0.836,window,fnmBmrd_erD8,/m/0d4v4
602,00:10:02,298,visual.context,0.988,room,IsgDmSJBWjnl,/m/06ht1
602,00:10:02,599,audio.context,0.996,speech,k1rchz3QwDwk,/m/09x0r
603,00:10:03,1,human.face,,face,,
603,00:10:03,940,audio.speech,,husband possessed the ticket of passage on the mountain guapi itself,,
603,00:10:03,415,visual.context,0.99,conversation,05sTzq30uQkH,/m/01h8n0
603,00:10:03,269,visual.context,0.994,head,VoKIdlTS-2_K,/m/04hgtk
603,00:10:03,262,visual.context,0.965,window,fnmBmrd_erD8,/m/0d4v4
603,00:10:03,266,visual.context,0.994,face,yUVtPDOtsGqO,/m/0dzct
603,00:10:03,317,visual.context,0.975,hair,lC4vVLdd5huQ,/m/03q69
603,00:10:03,318,visual.context,1.0,clothing,GW9ZFBe6ZVzr,/m/09j2d
603,00:10:03,357,visual.context,0.995,speech,k1rchz3QwDwk,/m/09x0r
603,00:10:03,321,visual.context,0.944,adult,o8A5p-pxTvib,/m/016c68
603,00:10:03,302,visual.context,0.989,musician,ejAP0q_P11wh,/m/09jwl
603,00:10:03,298,visual.context,0.984,room,IsgDmSJBWjnl,/m/06ht1
603,00:10:03,640,visual.color,,color,,
604,00:10:04,819,audio.keyword.name.location,,Venezuela,,
604,00:10:04,941,audio.speech,,or Venezuela this morning at 7. I'm very confused.,,
604,00:10:04,415,visual.context,0.99,conversation,05sTzq30uQkH,/m/01h8n0
604,00:10:04,269,visual.context,0.994,head,VoKIdlTS-2_K,/m/04hgtk
604,00:10:04,262,visual.context,0.965,window,fnmBmrd_erD8,/m/0d4v4
604,00:10:04,266,visual.context,0.994,face,yUVtPDOtsGqO,/m/0dzct
604,00:10:04,317,visual.context,0.985,hair,lC4vVLdd5huQ,/m/03q69
604,00:10:04,318,visual.context,1.0,clothing,GW9ZFBe6ZVzr,/m/09j2d
604,00:10:04,357,visual.context,0.988,speech,k1rchz3QwDwk,/m/09x0r
604,00:10:04,321,visual.context,0.989,adult,o8A5p-pxTvib,/m/016c68
604,00:10:04,346,visual.context,0.456,smoking,ka8yMr6_Q9WW,/m/02vxs3q
604,00:10:04,302,visual.context,0.989,musician,ejAP0q_P11wh,/m/09jwl
604,00:10:04,298,visual.context,0.975,room,IsgDmSJBWjnl,/m/06ht1
604,00:10:04,640,visual.color,,color,,
...
```
</details>

### `--short`

This combines labels that are on same second into one line entry. Example:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-detections-by-second core_metadata.json --start-second 600 --end-second 610 --short
```
</summary>

Expected output:

```
timestamp,labels
00:10:00,"['face', 'husband possessed the ticket of passage on the mountain guapi itself', 'furniture', 'light', 'window', 'speech', 'musician', 'medium shot', 'musical instrument', 'adult', 'black', 'stage', 'string instrument', 'room', 'person', 'conversation', 'speech', 'color']"
00:10:01,"['face', 'husband possessed the ticket of passage on the mountain guapi itself', 'threatening person', 'furniture', 'conversation', 'light', 'speech', 'musician', 'medium shot', 'musical instrument', 'window', 'adult', 'black', 'string instrument', 'room', 'person', 'speech', 'color']"
00:10:02,"['face', 'husband possessed the ticket of passage on the mountain guapi itself', 'threatening person', 'furniture', 'conversation', 'light', 'speech', 'musician', 'medium shot', 'window', 'adult', 'black', 'room', 'person', 'speech', 'color']"
00:10:03,"['face', 'face', 'husband possessed the ticket of passage on the mountain guapi itself', 'lady', 'conversation', 'wood', 'head', 'person', 'window', 'night', 'face', 'blond', 'hair', 'beauty', 'clothing', 'furniture', 'light', 'speech', 'stage', 'adult', 'black', 'portrait', 'medium shot', 'glasses', 'musician', 'musical instrument', 'room', 'speech', 'color']"
00:10:04,"['face', 'Venezuela', 'husband possessed the ticket of passage on the mountain guapi itself', ""or Venezuela this morning at 7. I'm very confused."", 'lady', 'conversation', 'wood', 'head', 'person', 'window', 'night', 'face', 'blond', 'hair', 'beauty', 'clothing', 'furniture', 'light', 'speech', 'stage', 'adult', 'black', 'portrait', 'tobacco products', 'medium shot', 'smoking', 'glasses', 'musician', 'musical instrument', 'room', 'speech', 'color']"
00:10:05,"['face', ""or Venezuela this morning at 7. I'm very confused."", 'lady', 'medium shot', 'head', 'person', 'window', 'night', 'face', 'stage', 'hair', 'beauty', 'clothing', 'furniture', 'light', 'blond', 'adult', 'black', 'portrait', 'tobacco products', 'wood', 'smoking', 'glasses', 'room', 'speech', 'color']"
00:10:06,"['face', ""or Venezuela this morning at 7. I'm very confused."", 'lady', 'medium shot', 'window', 'head', 'person', 'light', 'night', 'face', 'stage', 'hair', 'beauty', 'clothing', 'furniture', 'portrait', 'blond', 'smoking', 'adult', 'black', 'tobacco products', 'wood', 'glasses', 'room', 'speech', 'color']"
00:10:07,"['face', ""or Venezuela this morning at 7. I'm very confused."", 'beauty', 'medium shot', 'clothing', 'portrait', 'light', 'glasses', 'nose', 'tobacco products', 'night', 'wood', 'smoking', 'face', 'window', 'head', 'black', 'stage', 'hair', 'room', 'person', 'adult', 'speech', 'color']"
00:10:08,"['face', ""or Venezuela this morning at 7. I'm very confused."", 'nose', 'medium shot', 'head', 'person', 'light', 'night', 'living room', 'face', 'iron', 'stage', 'hair', 'house', 'beauty', 'clothing', 'furniture', 'window', 'smoking', 'adult', 'black', 'portrait', 'tobacco products', 'wood', 'glasses', 'room', 'clothing accessory', 'speech', 'color']"
00:10:09,"['He was American your husband Swiss Swiss his', 'conversation', 'medium shot', 'head', 'person', 'light', 'night', 'living room', 'face', 'iron', 'stage', 'hair', 'house', 'beauty', 'clothing', 'furniture', 'window', 'smoking', 'adult', 'black', 'portrait', 'door', 'wood', 'glasses', 'room', 'clothing accessory', 'speech', 'color']"
00:10:10,"['He was American your husband Swiss Swiss his', 'clothing', 'furniture', 'window', 'light', 'musician', 'night', 'wood', 'living room', 'iron', 'black', 'stage', 'door', 'room', 'person', 'house', 'conversation', 'speech', 'color']"

```
</details>

## List occurrences

Most of the detections have are based on occurrences and with this option you can
list them

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-occurrences --help
```
</summary>

Expected output:

```
usage: metareader list-occurrences [-h] [--output-file FILE] [-f {csv,free}]
                                   [-t TYPES [TYPES ...]]
                                   [-c CATEGORY [CATEGORY ...]] [-l LABEL]
                                   [-p PERSON] [-i ID]
                                   [--detection-external-concept-id ONTOLOGY ID]
                                   [--min-confidence FLOAT]
                                   [--start-second START_SECOND]
                                   [--length-seconds LENGTH_SECONDS]
                                   [--end-second END_SECOND]
                                   [--sort-by {start_second,valence,duration}]
                                   [--extra-header {valence,similar_to} [{valence,similar_to} ...]]
                                   metadata_file

positional arguments:
  metadata_file         Valossa Core metadata file to examine

optional arguments:
  -h, --help            show this help message and exit
  --output-file FILE    Output results to FILE instead of stdout.
  -f {csv,free}, --output-format {csv,free}
                        Choose one of the supported output formats.
  -t TYPES [TYPES ...], --detection-types TYPES [TYPES ...]
                        Space-separated list of detection types to read.
  -c CATEGORY [CATEGORY ...], --category CATEGORY [CATEGORY ...]
                        Space separated list of category tags.
  -l LABEL, --detection-label LABEL
                        Detection label to read. Example: dog
  -p PERSON, --detection-persons PERSON, --similar-to PERSON
                        Comma-separated list of person names to read. Example:
                        "George Clooney,*Willis"
  -i ID, --detection-valossa-cid ID
                        Comma-separated list of Valossa Concept IDs to read.
                        Example: "sEl5Jb8H_WG7"
  --detection-external-concept-id ONTOLOGY ID
                        Name of external ontology followed by comma-separated
                        list of Concept IDs to read. Example: gkg "/m/01j61q"
  --min-confidence FLOAT
                        Specify minimum confidence from 0.5 to 1. Valossa
                        metadata does not have entries below 0.5 confidence.
                        Note that some detection types does not have
                        confidence field and in that case this argument is
                        ignored.
  --start-second START_SECOND
                        Specifies the start-position of the examined time
                        interval as seconds from beginning (default: 0)
  --length-seconds LENGTH_SECONDS
                        Specifies the length of the examined time interval as
                        seconds. If left out, then all remaining seconds after
                        the --start-second position are examined
  --end-second END_SECOND
                        Specifies the end-position of the examined time
                        interval as seconds from beginning (default: until the
                        end of video)
  --sort-by {start_second,valence,duration}
                        Sort by selected method. Items that do not have
                        selected property will not be listed at all. Default:
                        sort by detection ID
  --extra-header {valence,similar_to} [{valence,similar_to} ...]
                        Use this option to select extra headers for output.

```
</details>

For usage examples, check the [Use-cases] wiki page.


## List categories

If you are more interested in categories than specific concepts, you can use
this mode to list all categories found in the video and combined duration for
each category.

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader list-categories --help
```
</summary>

Expected output:

```
usage: metareader list-categories [-h] [--output-file FILE] [-f {csv,free}]
                                  [-t TYPE [TYPE ...]]
                                  [-c CATEGORY [CATEGORY ...]]
                                  [--min-confidence FLOAT]
                                  [--start-second START_SECOND]
                                  [--length-seconds LENGTH_SECONDS]
                                  [--end-second END_SECOND] [-n N]
                                  metadata_file

positional arguments:
  metadata_file         Valossa Core metadata file to examine

optional arguments:
  -h, --help            show this help message and exit
  --output-file FILE    Output results to FILE instead of stdout.
  -f {csv,free}, --output-format {csv,free}
                        Choose one of the supported output formats.
  -t TYPE [TYPE ...], --detection-types TYPE [TYPE ...]
                        Space-separated list of detection types to read.
  -c CATEGORY [CATEGORY ...], --category CATEGORY [CATEGORY ...]
                        Space separated list of categories.
  --min-confidence FLOAT
                        Specify minimum confidence from 0.5 to 1. Valossa
                        metadata does not have entries below 0.5 confidence.
                        Note that some detection types does not have
                        confidence field and in that case this argument is
                        ignored.
  --start-second START_SECOND
                        Specifies the start-position of the examined time
                        interval as seconds from beginning (default: 0)
  --length-seconds LENGTH_SECONDS
                        Specifies the length of the examined time interval as
                        seconds. If left out, then all remaining seconds after
                        the --start-second position are examined
  --end-second END_SECOND
                        Specifies the end-position of the examined time
                        interval as seconds from beginning (default: until the
                        end of video)
  -n N, --n-most-longest N
                        List only N longest categories

```
</details>

## Summary

Each detection has one or multiple occurrences. These occurrences have start
time `'ss'` and end time `'se'`. When generating summary, the program
calculates total duration for each detection and the detections then are listed
with highest duration at top.

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader summary --help
```
</summary>

Expected output:

```
usage: metareader summary [-h] [--output-file FILE] [-f {csv,free}] [-t TYPE]
                          [-c CATEGORY [CATEGORY ...]] [-n N]
                          [--separate-face-identities] [--skip-unknown-faces]
                          [--emotion]
                          metadata_file

positional arguments:
  metadata_file         Valossa Core metadata file to examine

optional arguments:
  -h, --help            show this help message and exit
  --output-file FILE    Output results to FILE instead of stdout.
  -f {csv,free}, --output-format {csv,free}
                        Choose one of the supported output formats.
  -t TYPE, --detection-type TYPE
                        Detection type to read
  -c CATEGORY [CATEGORY ...], --category CATEGORY [CATEGORY ...]
                        Category tag to read. All available category tags can
                        be found at apidocs: https://portal.valossa.com/portal
                        /apidocs#detectioncategories.
  -n N, --n-most-prominent-detections-per-type N
                        List only N most prominent detections from each
                        detection type, N given by user
  --separate-face-identities
                        Summary merges human.face identities with same
                        similar_to -field. Use this if you wish to prevent
                        this merging.
  --skip-unknown-faces  Remove the human.face detections missing similar_to
                        -field from listing.
  --emotion             Show available emotion data.

```
</details>

### `--separate-face-identities`

By default the identities with same `similar_to` field are combined when using
summary option. Use this command to prevent the merging.

### `--skip-unknown-faces`

By default the `human.face` detections without `similar_to` field are listed as
`unknown female/male (det id: x)`. If you wish to list only the detections with
the `similar_to` filed, use this option.

## Plot

The summary can be also viewed in graphical form. Currently available view is
*horizontal bar chart*.

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader plot --help
```
</summary>

Expected output:

```
usage: metareader plot [-h] [--output-file FILE] [-f OUTPUT_FORMAT]
                       [--min-confidence FLOAT]
                       (--bar-summary | --transcript-sentiment-graph | --face-sentiment-graph)
                       [-n N] [-t TYPE] [--image-size IMAGE_SIZE]
                       [--separate-face-identities] [--skip-unknown-faces]
                       [--simple] [--show-title]
                       metadata_file

positional arguments:
  metadata_file         Valossa Core metadata file to examine

optional arguments:
  -h, --help            show this help message and exit
  --output-file FILE    Output results to FILE instead of stdout.
  -f OUTPUT_FORMAT, --output-format OUTPUT_FORMAT
                        Choose one of the supported output formats. Supported
                        formats depend on your system configuration.
  --min-confidence FLOAT
                        Specify minimum confidence from 0.5 to 1. Valossa
                        metadata does not have entries below 0.5 confidence.
                        Note that some detection types does not have
                        confidence field and in that case this argument is
                        ignored.
  --image-size IMAGE_SIZE
                        Resolution in pixels
  --separate-face-identities
                        On default merges human.face identities with same
                        similar_to -field. Use this if you wish to prevent
                        this merging.
  --skip-unknown-faces  Remove the human.face detections missing similar_to
                        -field from listing.
  --simple              Create 'trinary' image with three values being
                        'positive', 'neutral' and 'negative'
  --show-title          Read video title from metadata and insert to image.

required arguments:
  --bar-summary         Gives presentation of detection time of each label in
                        chosen type as bar chart.
  --transcript-sentiment-graph
                        If you have enabled sentimental analysis, you can use
                        this to output valence and intensity images.
  --face-sentiment-graph
                        If you have enabled sentimental analysis, you can use
                        this to output facial valence each in their own image
                        file.

required arguments for bar-summary:
  -n N, --n-most-prominent-detections-per-type N
                        List only N most prominent detections from chosen
                        detection type, N given by user
  -t TYPE, --detection-type TYPE
                        Detection type to read

```
</details>

Example command could look like following:

```
python -m metareader plot core_metadata.json --bar-summary -n8 -tvisual.context --output-file images/visual_context.png
```

![Example image](images/visual_context.png)

## Metadata info

This argument can be used to see version of backend when the metadata report was
generated, metadata format version and some other general information about
video file of which metadata is based.

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader metadata-info --help
```
</summary>

Expected output:

```
usage: metareader metadata-info [-h] [--output-file FILE] [-f {csv,free}]
                                metadata_file

positional arguments:
  metadata_file         Valossa Core metadata file to examine

optional arguments:
  -h, --help            show this help message and exit
  --output-file FILE    Output results to FILE instead of stdout.
  -f {csv,free}, --output-format {csv,free}
                        Choose one of the supported output formats.

```
</details>


For the core_metadata file:

<details>
<summary><sub>Click to see expected output</sub>

```
python -m metareader metadata-info core_metadata.json
```
</summary>

Expected output:

```
Metadata format:  1.4.0
Backend version:  3.1.1

Media title:      Charade
Duration:         01:53:02
Description:      

Video URL:        https://source/metadata_example.mp4

```
</details>

# Quick help

## Usage

Basic way to use this is `python -m metareader MODE [optional arguments] -- core_metadata.json`.

### The modes, select one

* `list-detections`
* `list-detections-by-second`
* `summary`
* `plot`
* `metadata-info`

### The optional arguments
* List detections:
    * `--output-file FILE`
    * `--output-format FORMAT` (or `-f`)
    * `--detection-types TYPE [TYPE2 ...]` (or `-t`)
    * `--detection-label LABEL` (or `-l`)
    * `--detection-persons PERSON[,...]` (or `-p`)
    * `--detection-valossa-cid ID` (or `-i`)
    * `--detection-external-concept-id ONTOLOGY ID`
    * `--min-confidence FLOAT` (FLOAT=[0..1])
    * `--sort-by METHOD`
    * `--extra-header HEADER [HEADER2 ...]`
    * `--n-most-prominent-detections-per-type N` (or (`-n`)
* List detections by second:
    * `--output-file FILE`
    * `--output-format FORMAT` (or `-f`)
    * `--detection-types TYPE [TYPE2 ...]` (or `-t`)
    * `--category CATEGORY [CATEGORY2 ...]` (or `-c`)
    * `--detection-label LABEL` (or `-l`)
    * `--detection-persons PERSON[,...]` (or `-p`)
    * `--detection-valossa-cid ID` (or `-i`)
    * `--detection-external-concept-id ONTOLOGY ID`
    * `--min-confidence FLOAT` (FLOAT=[0..1])
    * `--start-second N`
    * `--length-seconds N`
    * `--end-second N`
    * `--short`
    * `--sentiment`
    * `--extra-header HEADER [HEADER2 ...]`
* List categories:
    * `--output-file FILE`
    * `--output-format FORMAT` (or `-f`)
    * `--detection-types TYPE [TYPE2 ...]` (or `-t`)
    * `--category CATEGORY [CATEGORY2 ...]` (or `-c`)
    * `--min-confidence FLOAT` (FLOAT=[0..1])
    * `--start-second N`
    * `--length-seconds N`
    * `--end-second N`
    * `--n-most-longest N` or (`-n`)
* List occurrences:
    * `--output-file FILE`
    * `--output-format FORMAT` (or `-f`)
    * `--detection-types TYPE [TYPE2 ...]` (or `-t`)
    * `--category CATEGORY [CATEGORY2 ...]` (or `-c`)
    * `--detection-label LABEL` (or `-l`)
    * `--detection-persons PERSON[,...]` (or `-p`)
    * `--detection-valossa-cid ID` (or `-i`)
    * `--detection-external-concept-id ONTOLOGY ID`
    * `--min-confidence FLOAT` (FLOAT=[0..1])
    * `--start-second N`
    * `--length-seconds N`
    * `--end-second N`
    * `--sort-by METHOD`
    * `--extra-header HEADER [HEADER2 ...]`
* Summary:
    * `--output-file FILE`
    * `--output-format FORMAT` (or `-f`)
    * `--detection-type TYPE` (or `-t`)
    * `--category CATEGORY [CATEGORY2 ...]` (or `-c`)
    * `--n-most-prominent-detections-per-type N` (or `-n`)
    * `--separate-face-identities`
    * `--skip-unknown-faces`
    * `--emotion`
* Plot, `--bar-summary`
    * `--n-most-prominent-detections-per-type N` (or `-n`) **Required**
    * `--detection-type` (or `-t`) **Required**
    * `--output-file FILE`
    * `--output-format FORMAT` (or `-f`)
    * `--min-confidence FLOAT` (FLOAT=[0..1])
    * `--image-size`
    * `--separate-face-identities`
    * `--skip-unknown-faces`
    * `--simple`
    * `--show-title`

Available types are listed at [Valossa Core API Documentation](https://portal.valossa.com/portal/apidocs#detectiontypes).

### Examples

Check the potential [Use-cases] from the wiki page.

[Use-cases]: Use-cases#use-cases
