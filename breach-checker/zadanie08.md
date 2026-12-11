# 1

## Przed zmianą </h1>

https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/48755415070

## Po zmianie </>

https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/48756407710

#13 [lint 5/5] RUN htmlhint index.html
#13 0.157 
#13 0.165    /site/index.html
#13 0.166       L14 |...       <h1>Breach Checker - zmiana zad 3</>
#13 0.166                                                       ^ Special characters must be escaped : [ < ]. (spec-char-escape)
#13 0.166       L14 |...     <h1>Breach Checker - zmiana zad 3</>
#13 0.166                                                       ^ Special characters must be escaped : [ > ]. (spec-char-escape)
#13 0.166       L14 |        <h1>Breach Checker - zmiana zad 3</>
#13 0.166                    ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)
#13 0.166 
#13 0.168 Scanned 1 files, found 3 errors in 1 files (11 ms)
#13 ERROR: process "/bin/sh -c htmlhint index.html" did not complete successfully: exit code: 1
------
 > [lint 5/5] RUN htmlhint index.html:
0.157 
0.165    /site/index.html
0.166       L14 |...       <h1>Breach Checker - zmiana zad 3</>
0.166                                                       ^ Special characters must be escaped : [ < ]. (spec-char-escape)
0.166       L14 |...     <h1>Breach Checker - zmiana zad 3</>
0.166                                                       ^ Special characters must be escaped : [ > ]. (spec-char-escape)
0.166       L14 |        <h1>Breach Checker - zmiana zad 3</>
0.166                    ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)
0.166 
0.168 Scanned 1 files, found 3 errors in 1 files (11 ms)
------
Dockerfile:6
--------------------
   4 |     WORKDIR /site
   5 |     COPY index.html style.css script.js ./
   6 | >>> RUN htmlhint index.html
   7 |     
   8 |     # --- Etap 2: obraz końcowy - sam nginx i pliki strony ---
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c htmlhint index.html" did not complete successfully: exit code: 1
Error: Process completed with exit code 1.

## Przywrócone </h1>

https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/48756684410



# 2

## Przed zepsuciem

https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/48756994024

## Po zepsuciu

https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/48757613596

## Po naprawie

https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/48758004182

