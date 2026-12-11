# Zadanie 8

## 1. Frontend w pipeline

### Przed zmianą </h1>
https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/48755415070

### Nieudane uruchomienie (build-frontend zatrzymany przez htmlhint)
https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/48756407710

```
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
```

### Następne, zielone uruchomienie (po przywróceniu </h1>)
https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/48756684410

W tym zielonym uruchomieniu job verify pobiera z rejestru GHCR i uruchamia oba zbudowane obrazy produkcyjne (breach-checker-backend oraz breach-checker-frontend), więc test dymny weryfikuje dokładnie te artefakty, które trafią na produkcję. We wcześniejszej wersji pipeline'u docker-compose.ci.yml nadpisywał tylko obraz backendu, a frontend był budowany lokalnie na runnerze z kodu źródłowego i w ogóle nie trafiał do rejestru.


## 2. Tag `latest` tylko po weryfikacji

### Przed zepsuciem
https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/48756994024

### Nieudane verify i pominięte (skipped) promote
https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/48757613596

### Następne, zielone uruchomienie (po naprawie)
https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/48758004182


Po nieudanym uruchomieniu tag latest backendu nadal wskazywał na poprzedni, w pełni działający i zweryfikowany obraz, a nie na zepsuty obraz zbindowany do 127.0.0.1 (który otrzymał wyłącznie tag ze skrótem commita). Jest to bardzo ważne dla osób lub systemów pobierających obraz bez podawania tagu, ponieważ Docker domyślnie pobiera właśnie latest - dzięki etapowi promote mają gwarancję, że nie pobiorą wersji, która nie przeszła weryfikacji.


## 3. Publiczny pakiet - odczyt bez tokenu, zapis z tokenem


**docker pull ghcr.io/adamwok/breach-checker-backend:latest**
```
    latest: Pulling from adamwok/breach-checker-backend
    40748add9f4f: Already exists
    dab5be46c48d: Pull complete
    286d8c291daa: Already exists
    720d266adf85: Pull complete
    865678c11c06: Pull complete
    c79f1b095973: Pull complete
    56d7818d2ba1: Pull complete
    e3e428093f5e: Already exists
    30cf67d7101c: Already exists
    Digest: sha256:4a3ad7911de84dafc23d07f2c2346a708dce1990d8359e8249bbbe70a15de618
    Status: Downloaded newer image for ghcr.io/adamwok/breach-checker-backend:latest
    ghcr.io/adamwok/breach-checker-backend:latest
```

**docker pull ghcr.io/adamwok/breach-checker-backend:56bcfa652574ed669fa09dde51b2c614199e06c4**
```
    56bcfa652574ed669fa09dde51b2c614199e06c4: Pulling from adamwok/breach-checker-backend
    Digest: sha256:4a3ad7911de84dafc23d07f2c2346a708dce1990d8359e8249bbbe70a15de618
    Status: Downloaded newer image for ghcr.io/adamwok/breach-checker-backend:56bcfa652574ed669fa09dde51b2c614199e06c4
    ghcr.io/adamwok/breach-checker-backend:56bcfa652574ed669fa09dde51b2c614199e06c4
```

**docker images --digests ghcr.io/adamwok/breach-checker-backend**
```
    REPOSITORY                               TAG                                        DIGEST                                                                    IMAGE ID       CREATED         SIZE
    ghcr.io/adamwok/breach-checker-backend   56bcfa652574ed669fa09dde51b2c614199e06c4   sha256:4a3ad7911de84dafc23d07f2c2346a708dce1990d8359e8249bbbe70a15de618   4a3ad7911de8   3 minutes ago   211MB
    ghcr.io/adamwok/breach-checker-backend   latest                                     sha256:4a3ad7911de84dafc23d07f2c2346a708dce1990d8359e8249bbbe70a15de618   4a3ad7911de8   3 minutes ago   211MB
```

**docker push ghcr.io/adamwok/breach-checker-backend:latest**
```
    The push refers to repository [ghcr.io/adamwok/breach-checker-backend]
    286d8c291daa: Layer already exists
    30cf67d7101c: Layer already exists
    e3e428093f5e: Layer already exists
    40748add9f4f: Layer already exists
    720d266adf85: Layer already exists
    865678c11c06: Layer already exists
    c79f1b095973: Layer already exists
    56d7818d2ba1: Layer already exists
    dab5be46c48d: Layer already exists
    error from registry: unauthenticated: User cannot be authenticated with the token provided.
```

Oba tagi (latest oraz 56bcfa652574ed669fa09dde51b2c614199e06c4) mają identyczny digest (sha256:4a3ad7911de84dafc23d07f2c2346a708dce1990d8359e8249bbbe70a15de618), co potwierdza, że wskazują na dokładnie tę samą, niezmienną zawartość obrazu wypromowaną przez job promote. Polecenie docker pull zadziałało bez logowania, ponieważ pakiet jest publiczny i każdy ma prawo jego odczytu, natomiast docker push zostało odrzucone (denied), gdyż publikacja zawsze wymaga uwierzytelnienia z prawem zapisu. Do tego właśnie służył w kroku 1 token osobisty z zakresem write:packages - pozwalał na ręczną publikację obrazu w GHCR zgodnie z zasadą najmniejszych uprawnień (bez dawania dostępu do kodu repozytoriów).
