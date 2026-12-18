# Zadanie 9

## 1.

Linie z log_attempts_total


# HELP log_attempts_total Liczba prob sprawdzenia hasel
# TYPE log_attempts_total counter
log_attempts_total{found="true"} 3.0
log_attempts_total{found="false"} 2.0


 Wartości odczytane z panelu w Grafanie

- `found="true"`: 3
- `found="false"`: 2



Etykietą licznika jest wyłącznie found, ponieważ dodanie hash_prefix naruszałoby prywatność — metryki Prometheusa są przechowywane długo i często dostępne szerzej niż logi, więc ujawniałyby rozkład prefiksów sprawdzanych haseł. Drugim powodem jest wysoka kardynalność: 5 znaków szesnastkowych to ponad milion możliwych wartości ($16^5 = 1\,048\,576$), co spowodowałoby gwałtowny wzrost liczby szeregów czasowych i zużycia pamięci w Prometheusie. Po wykonaniu docker compose up -d --build log licznik resetuje się do zera (nowe serie pojawiają się dopiero po kolejnych żądaniach), ponieważ wartości obiektu Counter są trzymane wyłącznie w pamięci RAM procesu Pythona i znikają wraz z odtworzeniem kontenera.


## 2.

Wynik kroku Usługa log zapisała próbę z joba verify

https://github.com/Adamwok/Metody-wirtualizacji/actions/runs/50247130823


Backend celowo przechwytuje wyjątki połączenia z usługą log i zawsze zwraca użytkownikowi wynik sprawdzenia, nawet gdy usługa log w ogóle nie działa albo ma błędny adres LOG_URL. Sprawdzenie samych logów usługi log w teście dymnym jest więc jedynym sposobem, żeby w CI wykryć awarię integracji między backendem a log (ciche pomijanie zapisu prób).


## 3.

Wyniki poleceń curl, TTL i DEL

1. Pierwsze sprawdzenie (przed INSERT):

{
  "found": false
}
 czas: 0.010367s


2. Dodanie skrótu do bazy i drugie sprawdzenie (z cache):

INSERT 0 1


{
  "found": false
}
 czas: 0.004892s


3. Sprawdzenie TTL i usunięcie klucza (DEL):

$ docker compose exec redis redis-cli TTL bc45408273d7e1914b741c3407b0b559764f7876
300
$ docker compose exec redis redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1


4. Trzecie sprawdzenie (po `DEL`):

{
  "found": true
}
 czas: 0.010062s

5. Zatrzymanie Redisa i czwarte sprawdzenie:

{
  "found": true
}
 czas: 0.016985s


 Linie check: hash=... z logów backendu


backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=hit
backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=niedostępny



Backend odpowiadał false mimo dodania skrótu do bazy, ponieważ przy pierwszym zapytaniu zapisał w Redisie wynik "0" z czasem życia (TTL) 300 sekund i przy kolejnym sprawdzeniu zwrócił nieaktualną wartość bezpośrednio z cache (cache=hit) bez odpytywania PostgreSQL. Problem można rozwiązać na dwa sposoby: jawnie unieważniać (usuwać DEL lub aktualizować) wpis w Redisie w momencie dodania skrótu do bazy albo skrócić czas TTL (ewentualnie nie cache'ować wyników negatywnych "0"). Gdyby w funkcji find_cached nie było bloku except redis.RedisError, zatrzymanie Redisa spowodowałoby nieobsłużony wyjątek w backendzie i błąd HTTP 500 dla użytkownika, mimo że baza PostgreSQL nadal działałaby poprawnie.



## 4. Zadanie dodatkowe

Wynik redis-cli KEYS '*':

db5cf0975874eb55f8f7ee809f4b529b21022a128ff979e98860aa2b0fc9e748

Logi backendu (pierwsze i drugie sprawdzenie skrótu 7c4a8...):

backend-1  | check: hash=7c4a8... cache=miss
backend-1  | check: hash=7c4a8... cache=hit

Zwykłe sha256(h) nie chroniłoby przed atakiem słownikowym, ponieważ funkcja SHA-256 jest publiczna i bezkluczowa — atakujący ze zrzutem pamięci Redisa mógłby po prostu policzyć sha256(sha1(hasło)) dla każdego hasła ze słownika i porównać wyniki z kluczami, bez żadnego dodatkowego sekretu. HMAC-SHA256 wymaga znajomości tajnego klucza CACHE_HMAC_KEY przechowywanego wyłącznie w backendzie, więc sam zrzut Redisa nie pozwala sprawdzić, czy dany klucz odpowiada konkretnemu hasłu. Po zmianie tajnego klucza stare wpisy w Redisie nie będą już dopasowywane (backend wyliczy inne klucze HMAC), więc pierwsze zapytania dla każdego skrótu dadzą cache=miss i odpytają bazę, a nieużywane stare klucze same znikną po upływie TTL (300 s) — nie jest to żaden problem dla poprawności działania aplikacji, powoduje jedynie chwilowy wzrost liczby zapytań do PostgreSQL.
