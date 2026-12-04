# 1.

bez --ignore-unfixed

breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)


z --ignore-unfixed

breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)


bez --ignore-unfixed

breach-checker-backend:prod (debian 13.8)
=========================================
Total: 54 (HIGH: 54, CRITICAL: 0)


z --ignore-unfixed

breach-checker-backend:prod (debian 13.8)
=========================================
Total: 1 (HIGH: 1, CRITICAL: 0)

# 2.

wynik docker compose up -f docker-compose.yml up -d --build

[+] up 5/5
 ✔ Image breach-checker-frontend       Built                                                                                                                                                            1.1s
 ✔ Image breach-checker-backend        Built                                                                                                                                                            1.1s
 ✔ Container breach-checker-db-1       Healthy                                                                                                                                                          0.4s
 ✘ Container breach-checker-backend-1  Error dependency backend failed to start                                                                                                                         1.1s
 ✘ Container breach-checker-frontend-1 not started: condition "service_healthy" of service "backend" not met                                                                                            0.2s
dependency failed to start: container breach-checker-backend-1 exited (255)



docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system



docker compose exec backend touch /tmp/test



docker compose exec backend grep CapEff /proc/1/status
CapEff:	0000000000000000


docker compose exec backend pytest
=========================================================================================== test session starts ============================================================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items

tests/test_check.py ........                                                                                                                                                                         [100%]

============================================================================================ 8 passed in 0.03s =============================================================================================


Ustawienie read_only: true blokuje zapis w całym systemie plików kontenera (chroni przed modyfikacją plików systemowych i zrzucaniem złośliwego oprogramowania na dysk), cap_drop: [ALL] odbiera procesowi wszystkie uprzywilejowane zdolności jądra Linux, a no-new-privileges:true uniemożliwia eskalację uprawnień poprzez bity setuid/setgid. Opcja read_only wymusza blokadę zapisu na poziomie całego systemu plików kontenera niezależnie od właściciela plików, podczas gdy USER appuser ogranicza uprawnienia wyłącznie poprzez standardowe prawa dostępu do plików przypisane do konkretnego konta użytkownika.


# 3.

docker history sekret-demo:plik
IMAGE          CREATED         CREATED BY                                      SIZE      COMMENT
e25c4121453d   3 minutes ago   RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     8.19kB    buildkit.dockerfile.v0
<missing>      3 minutes ago   RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   4.1kB     buildkit.dockerfile.v0
<missing>      3 minutes ago   COPY klucz.txt /tmp/klucz.txt # buildkit        12.3kB    buildkit.dockerfile.v0


for f in obraz/blobs/sha256/*; do tar -tf "$f" 2>/dev/null | grep -qx 'tmp/klucz.txt' && tar -xOf "$f" tmp/klucz.txt; done
tajny-klucz-adam

Instrukcja RUN rm nie usuwa pliku z obrazu, ponieważ warstwy Dockera są niemodyfikowalne (tylko do dopisywania) - polecenie rm tworzy jedynie nową warstwę oznaczającą plik jako ukryty (whiteout), podczas gdy jego fizyczna zawartość pozostaje nienaruszona we wcześniejszej warstwie utworzonej przez COPY. Klucz należało przekazać bez zapisywania go w warstwach obrazu, wykorzystując mechanizm sekretów BuildKit (docker build --secret oraz RUN --mount=type=secret).