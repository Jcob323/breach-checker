Data skanu: 2026-12-03
Wersja Trivy: aquasec/trivy:0.76.0 (poziomy HIGH, CRITICAL)

Wyniki:
- breach-checker-frontend:przed (alpine 3.24.3) - rozmiar: 225 MB (content: 58.3 MB), wszystkie: 24 (23 HIGH, 1 CRITICAL), z poprawką: 24 (23 HIGH, 1 CRITICAL)
- breach-checker-frontend:prod (alpine 3.24.4) - rozmiar: 102 MB (content: 28.8 MB), wszystkie: 13 (13 HIGH, 0 CRITICAL), z poprawką: 13 (13 HIGH, 0 CRITICAL)
- breach-checker-backend:dev (debian 13.8) - rozmiar: 227 MB (content: 55.6 MB), wszystkie: 54 (54 HIGH, 0 CRITICAL), z poprawką: 1 (1 HIGH, 0 CRITICAL)
- breach-checker-backend:prod (debian 13.8) - rozmiar: 211 MB (content: 52 MB), wszystkie: 54 (54 HIGH, 0 CRITICAL), z poprawką: 1 (1 HIGH, 0 CRITICAL)

Zastosowanie multi-stage build we frontendzie usunęło Node.js i htmlhint, zmniejszając obraz z 225 MB do 102 MB, a --pull zaktualizowało nginx:alpine (Alpine 3.24.3 do 3.24.4) i obniżyło liczbę podatności z 24 do 13 (0 CRITICAL). W backendzie (python:3.12-slim, Debian 13.8) 53 z 54 podatności HIGH nie mają jeszcze poprawki, więc nie da się ich usunąć bez zmiany obrazu bazowego. Pozostałe podatności z poprawką (13 we frontendzie i 1 w backendzie) wynikają z opóźnienia między wydaniem łatek w dystrybucjach a aktualizacją obrazów na Docker Hub. Kolejny skan zostanie wykonany przed następnym wdrożeniem oraz cyklicznie raz w tygodniu.