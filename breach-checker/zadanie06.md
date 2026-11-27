# 1.
     docker compose exec backend pytest -v
=========================== test session starts ============================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items

tests/test_check.py::test_leaked_hash_is_found PASSED                [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED           [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                  [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED      [ 50%]
tests/test_check.py::test_uppercase_hash_is_found PASSED             [ 62%]
tests/test_check.py::test_too_short_hash_is_rejected PASSED          [ 75%]
tests/test_check.py::test_non_hex_hash_is_rejected PASSED            [ 87%]
tests/test_check.py::test_non_json_body_is_rejected PASSED           [100%]

============================ 8 passed in 0.35s =============================

 docker compose exec backend pytest
=========================== test session starts ============================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items

tests/test_check.py ....F...                                         [100%]

================================= FAILURES =================================
_______________________ test_uppercase_hash_is_found _______________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_hash_is_found(client):
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:28: AssertionError
========================= short test summary info ==========================
FAILED tests/test_check.py::test_uppercase_hash_is_found - assert 400 == 200
======================= 1 failed, 7 passed in 0.36s ========================

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"

Testy z zajęć nie wykryły usunięcia .lower(), ponieważ wszystkie użyte w nich skróty (LEAKED i NOT_LEAKED) były zapisane wyłącznie małymi literami. Żaden test nie weryfikował poprawności obsługi skrótów SHA-1 zawierających wielkie litery.

# 2.

 '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -o blad.html -w "HTTP %{http_code}\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
HTTP 500

docker compose ps -a
NAME                        IMAGE                     COMMAND                  SERVICE    CREATED          STATUS                     PORTS
breach-checker-backend-1    breach-checker-backend    "flask --app app run…"   backend    51 minutes ago   Exited (1) 4 seconds ago
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db         51 minutes ago   Exited (0) 2 minutes ago
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend   51 minutes ago   Up 51 minutes              0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' breach-checker-backend-1
exited 1


| Kryterium | Awaria (zatrzymana baza + restart backendu) | Blokada (LOCK TABLE)
|---|---|---|
| Status w docker compose ps | Exited (1) | Up ... (healthy) |
| CPU w docker stats | brak (kontener zatrzymany) | ~0% |
| Ostatnie linie logów | Traceback i psycopg2.OperationalError (brak połączenia z db) | check: hash=..., brak linii POST /check ... 200 |
| Co dostał klient | przed restartem: HTTP 500 (strona błędu Flaska); po restarcie: 502 Bad Gateway | 504 Gateway Time-out (od nginx) |
| Po jakim czasie | natychmiast | po 60 sekundach (timeout nginx) |

Plik blad.html zawierał stronę błędu debuggera Flask/Werkzeug z pełnym śladem stosu (traceback), fragmentami kodu źródłowego backendu oraz ścieżkami plików w kontenerze. Na serwerze produkcyjnym taka odpowiedź ujawnia atakującemu wewnętrzną strukturę aplikacji i szczegóły infrastruktury, a interaktywny debugger stwarza ryzyko zdalnego wykonania kodu Pythona na serwerze po przełamaniu lub odgadnięciu kodu PIN.

# 3.

curl.exe http://localhost:8080/nginx.conf
server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}


curl.exe -I http://localhost:8080/nginx.conf
HTTP/1.1 404 Not Found
Server: nginx/1.31.8
Date: Fri, 27 Nov 2026 10:21:17 GMT
Content-Type: text/html
Content-Length: 153
Connection: keep-alive

Obraz produkcyjny nie ma tego problemu, ponieważ frontend/Dockerfile kopiuje do /usr/share/nginx/html wyłącznie konkretne pliki statyczne (index.html, style.css, script.js), a nie cały katalog frontend/. Montowanie całego katalogu projektu do katalogu serwowanego przez serwer WWW wystawia publicznie pliki konfiguracyjne i infrastrukturalne (nginx.conf, Dockerfile), a także potencjalne sekrety lub pliki środowiskowe.
