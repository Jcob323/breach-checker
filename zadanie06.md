1.

PS C:\Users\kubar\breach-checker\breach-checker> docker compose exec backend pytest -v
=========================================== test session starts ===========================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items

tests/test_check.py::test_leaked_hash_is_found PASSED                                               [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED                                          [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                                                 [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED                                     [ 50%]
tests/test_check.py::test_uppercase_leaked_hash_is_found PASSED                                     [ 62%]
tests/test_check.py::test_short_hash_is_rejected PASSED                                             [ 75%]
tests/test_check.py::test_non_hex_hash_is_rejected PASSED                                           [ 87%]
tests/test_check.py::test_non_json_body_is_rejected PASSED                                          [100%]

============================================ 8 passed in 0.15s ============================================

PS C:\Users\kubar\breach-checker\breach-checker> docker compose exec backend pytest -v
=========================================== test session starts ===========================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items

tests/test_check.py::test_leaked_hash_is_found PASSED                                               [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED                                          [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                                                 [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED                                     [ 50%]
tests/test_check.py::test_uppercase_leaked_hash_is_found FAILED                                     [ 62%]
tests/test_check.py::test_short_hash_is_rejected PASSED                                             [ 75%]
tests/test_check.py::test_non_hex_hash_is_rejected PASSED                                           [ 87%]
tests/test_check.py::test_non_json_body_is_rejected PASSED                                          [100%]

PS C:\Users\kubar\breach-checker\breach-checker> docker compose exec backend pytest
=========================================== test session starts ===========================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items

tests/test_check.py ....F...                                                                        [100%]

================================================ FAILURES =================================================
___________________________________ test_uppercase_leaked_hash_is_found ___________________________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_leaked_hash_is_found(client):
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:29: AssertionError
========================================= short test summary info =========================================
FAILED tests/test_check.py::test_uppercase_leaked_hash_is_found - assert 400 == 200
======================================= 1 failed, 7 passed in 0.16s =======================================

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"

Dlaczego testy z zajęć nie wykryły usunięcia .lower()?
Testy napisane podczas zajęć używały wyłącznie stałych LEAKED i NOT_LEAKED zapisanych małymi literami (a-f), a wszystkie skróty w bazie danych również są przechowywane małymi literami. Bez przypadku testowego przekazującego skrót zawierający wielkie litery (A-F) brak normalizacji przez .lower() nie wpływał na wynik zapytania do bazy.

2.

PS C:\Users\kubar\breach-checker\breach-checker> '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -o blad.html -w "HTTP %{http_code}\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
HTTP 500

PS C:\Users\kubar\breach-checker\breach-checker> docker compose ps -a
NAME                        IMAGE                                                                     COMMAND                  SERVICE    CREATED          STATUS                     PORTS
breach-checker-backend-1    breach-checker-backend                                                    "flask --app app run…"   backend    32 minutes ago   Exited (1) 5 seconds ago
breach-checker-db-1         postgres:16-alpine                                                        "docker-entrypoint.s…"   db         7 days ago       Exited (0) 2 minutes ago
breach-checker-frontend-1   sha256:882a5a63ea901fda7afbbb9e26c446c92ae3b1a089c2a88c099274e9f4ecd925   "/docker-entrypoint.…"   frontend   7 days ago       Up 32 minutes              0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
PS C:\Users\kubar\breach-checker\breach-checker> docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' breach-checker-backend-1
exited 1

Kryterium	Awaria 	Blokada 
status w docker compose ps:	Po restarcie Exited (1) (przed restartem nadal Up (healthy), bo /health nie odpytuje bazy),	Up (healthy)
CPU w docker stats:	Brak procesu po restarcie (0.00% / -),	Bliskie 0% (~0.00%)
ostatnie linie logów:	Ślad stosu błędu (Traceback) z wyjątkiem psycopg2.OperationalError,	check: hash=... bez kończącego wpisu POST /check ... 200 (zapytanie zawieszone)
co dostał klient:	Odpowiedź HTTP 500 ze stroną debuggera Werkzeug (blad.html),	Błąd 504 Gateway Time-out z Nginx („Brak połączenia z backendem”)
po jakim czasie	Natychmiast (poniżej 1 sekundy),	Po 60 sekundach (domyślny timeout proxy w Nginx)

Zawartość blad.html i zagrożenie bezpieczeństwa na produkcji
Plik blad.html zawierał interaktywną stronę błędu debuggera Flaska ze szczegółowym śladem stosu (traceback), fragmentami kodu źródłowego aplikacji, parametrami połączenia z bazą danych oraz konsolą Pythona w przeglądarce.
Udostępnienie takiej odpowiedzi na serwerze produkcyjnym ujawnia atakującemu wewnętrzną architekturę i kod źródłowy systemu, a wbudowana konsola debuggera (chroniona jedynie kodem PIN) grozi zdalnym wykonaniem kodu na serwerze.

3.

PS C:\Users\kubar\breach-checker\breach-checker> curl.exe http://localhost:8080/nginx.conf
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

PS C:\Users\kubar\breach-checker\breach-checker> curl.exe -I http://localhost:8080/nginx.conf
HTTP/1.1 404 Not Found
Server: nginx/1.31.8
Date: Thu, 26 Nov 2026 15:22:34 GMT
Content-Type: text/html
Content-Length: 153
Connection: keep-alive

W pliku frontend/Dockerfile do katalogu serwowanego przez Nginx (/usr/share/nginx/html/) kopiowane są wyłącznie jawnie wskazane pliki strony (index.html, style.css, script.js), natomiast nginx.conf trafia do katalogu konfiguracji serwera (/etc/nginx/conf.d/), a Dockerfile w ogóle nie jest kopiowany do obrazu. Podmontowanie całego katalogu do przestrzeni serwowanej przez serwer WWW udostępnia publicznie przez HTTP wszystkie znajdujące się w nim pliki pomocnicze, konfiguracyjne (jak nginx.conf czy Dockerfile) oraz ewentualne pliki wrażliwe (np. .env czy .git), ujawniając atakującemu wewnętrzną strukturę i konfigurację systemu.