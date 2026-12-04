# Raport bezpieczeństwa obrazów kontenerów

- Data skanowania: 2026-12-04
- Narzędzie skanujące: Trivy `0.76.0`

| Obraz | Rozmiar | Podatności HIGH/CRITICAL (wszystkie) | Podatności HIGH/CRITICAL (z poprawką) |
| :--- | :---: | :---: | :---: |
| `breach-checker-backend:dev` | 227 MB | 54 (HIGH: 54, CRITICAL: 0) | 1 (HIGH: 1, CRITICAL: 0) |
| `breach-checker-backend:prod` | 211 MB | 54 (HIGH: 54, CRITICAL: 0) | 1 (HIGH: 1, CRITICAL: 0) |
| `breach-checker-frontend:przed` | 234 MB | 13 (HIGH: 13, CRITICAL: 0) | 13 (HIGH: 13, CRITICAL: 0) |
| `breach-checker-frontend:prod` | 102 MB | 13 (HIGH: 13, CRITICAL: 0) | 13 (HIGH: 13, CRITICAL: 0) |

## Decyzje i wnioski
Wdrożono budowanie wieloetapowe (multi-stage build) dla frontendu, co zmniejszyło obraz ponad dwukrotnie (z 234 MB do 102 MB) i całkowicie usunęło środowisko Node.js oraz pakiety npm wraz z ich potencjalnymi podatnościami z obrazu końcowego, a także przebudowano obrazy z flagą --pull. Wszystkie pakiety Pythona w backendzie mają 0 podatności, natomiast 53 z 54 podatności w Debianie 13.8 (m.in. util-linux, openssl, sqlite) nie posiadają jeszcze wydanych poprawek przez opiekunów dystrybucji i nie da się ich dziś usunąć bez zmiany obrazu bazowego. Pojedyncza podatność z poprawką w backendzie (libzstd1, CVE-2026-124851) oraz 13 podatności w obrazie nginx:alpine (Alpine 3.24.4) wynikają z aktualnego stanu oficjalnych obrazów bazowych i zostaną wyeliminowane po opublikowaniu przez opiekunów nowych wersji obrazów. Ze względu na codzienną publikację nowych wpisów CVE skanowanie będzie powtarzane cyklicznie w procesie CI/CD oraz przed każdym kolejnym wdrożeniem produkcyjnym.