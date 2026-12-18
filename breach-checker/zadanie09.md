# Zadanie 9

## 1. Metryki usługi `log`

### Linie z `log_attempts_total` (wynik `wget`)

```text
# HELP log_attempts_total Liczba prob sprawdzenia hasel
# TYPE log_attempts_total counter
log_attempts_total{found="true"} 3.0
log_attempts_total{found="false"} 2.0
```

### Wartości odczytane z panelu w Grafanie

- `found="true"`: **3**
- `found="false"`: **2**

### Odpowiedź

Etykietą licznika jest wyłącznie `found`, ponieważ dodanie `hash_prefix` naruszałoby prywatność — metryki Prometheusa są przechowywane długo i często dostępne szerzej niż logi, więc ujawniałyby rozkład prefiksów sprawdzanych haseł. Drugim powodem jest wysoka kardynalność: 5 znaków szesnastkowych to ponad milion możliwych wartości ($16^5 = 1\,048\,576$), co spowodowałoby gwałtowny wzrost liczby szeregów czasowych i zużycia pamięci w Prometheusie. Po wykonaniu `docker compose up -d --build log` licznik resetuje się do zera (nowe serie pojawiają się dopiero po kolejnych żądaniach), ponieważ wartości obiektu `Counter` są trzymane wyłącznie w pamięci RAM procesu Pythona i znikają wraz z odtworzeniem kontenera.

---

## 2. Usługa `log` w pipeline

### Zielone uruchomienie workflow z jobem `build-log`

(Uzupełnione po zakończeniu uruchomienia GitHub Actions)

### Wynik kroku `Usługa log zapisała próbę` z joba `verify`

```text
(Uzupełnione po zakończeniu uruchomienia GitHub Actions)
```

### Odpowiedź

Backend celowo przechwytuje wyjątki połączenia z usługą `log` i zawsze zwraca użytkownikowi wynik sprawdzenia, nawet gdy usługa `log` w ogóle nie działa albo ma błędny adres `LOG_URL`. Sprawdzenie samych logów usługi `log` w teście dymnym jest więc jedynym sposobem, żeby w CI wykryć awarię integracji między backendem a `log` (ciche pomijanie zapisu prób).

---

## 3. Cache - szybko, ale nieaktualnie

### Wyniki poleceń `curl`, `TTL` i `DEL`

**1. Pierwsze sprawdzenie (przed `INSERT`):**
```text
{
  "found": false
}
 czas: 0.010367s
```

**2. Dodanie skrótu do bazy i drugie sprawdzenie (z cache):**
```text
INSERT 0 1
```
```text
{
  "found": false
}
 czas: 0.004892s
```

**3. Sprawdzenie `TTL` i usunięcie klucza (`DEL`):**
```text
$ docker compose exec redis redis-cli TTL bc45408273d7e1914b741c3407b0b559764f7876
300
$ docker compose exec redis redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1
```

**4. Trzecie sprawdzenie (po `DEL`):**
```text
{
  "found": true
}
 czas: 0.010062s
```

**5. Zatrzymanie Redisa i czwarte sprawdzenie:**
```text
{
  "found": true
}
 czas: 0.016985s
```

### Linie `check: hash=...` z logów backendu

```text
backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=hit
backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=niedostępny
```

### Odpowiedź

Backend odpowiadał `false` mimo dodania skrótu do bazy, ponieważ przy pierwszym zapytaniu zapisał w Redisie wynik `"0"` z czasem życia (TTL) 300 sekund i przy kolejnym sprawdzeniu zwrócił nieaktualną wartość bezpośrednio z cache (`cache=hit`) bez odpytywania PostgreSQL. Problem można rozwiązać na dwa sposoby: jawnie unieważniać (usuwać `DEL` lub aktualizować) wpis w Redisie w momencie dodania skrótu do bazy albo skrócić czas TTL (ewentualnie nie cache'ować wyników negatywnych `"0"`). Gdyby w funkcji `find_cached` nie było bloku `except redis.RedisError`, zatrzymanie Redisa spowodowałoby nieobsłużony wyjątek w backendzie i błąd HTTP 500 dla użytkownika, mimo że baza PostgreSQL nadal działałaby poprawnie.
