1.
[+] up 6/6
 ✔ Image breach-checker-frontend       Built                                                          2.4s
 ✔ Image breach-checker-backend        Built                                                          2.4s
 ✔ Network breach-checker_default      Created                                                        0.0s
 ✔ Container breach-checker-db-1       Healthy                                                        6.2s
 ✔ Container breach-checker-backend-1  Healthy                                                       11.8s
 ✔ Container breach-checker-frontend-1 Started 

PS C:\Users\kubar\breach-checker\breach-checker> docker compose ps
NAME                        IMAGE                     COMMAND                  SERVICE    CREATED              STATUS                        PORTS
breach-checker-backend-1    breach-checker-backend    "python app.py"          backend    About a minute ago   Up About a minute (healthy)   5000/tcp
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db         About a minute ago   Up About a minute (healthy)   5432/tcp
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend   About a minute ago   Up About a minute             0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

2.
PS C:\Users\kubar\breach-checker\breach-checker> docker compose exec db psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1
PS C:\Users\kubar\breach-checker\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}
PS C:\Users\kubar\breach-checker\breach-checker> docker compose down
[+] down 4/4
 ✔ Container breach-checker-frontend-1 Removed                                                        0.5s
 ✔ Container breach-checker-backend-1  Removed                                                        3.2s
 ✔ Container breach-checker-db-1       Removed                                                        0.2s
 ✔ Network breach-checker_default      Removed                                                        0.2s
PS C:\Users\kubar\breach-checker\breach-checker> docker compose up -d
[+] up 4/4
 ✔ Network breach-checker_default      Created                                                        0.1s
 ✔ Container breach-checker-db-1       Healthy                                                        6.0s
 ✔ Container breach-checker-backend-1  Healthy                                                       11.6s
 ✔ Container breach-checker-frontend-1 Started                                                       11.8s
PS C:\Users\kubar\breach-checker\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}
PS C:\Users\kubar\breach-checker\breach-checker> docker compose down -v
[+] down 5/5
 ✔ Container breach-checker-frontend-1 Removed                                                        0.5s
 ✔ Container breach-checker-backend-1  Removed                                                        3.3s
 ✔ Container breach-checker-db-1       Removed                                                        0.2s
 ✔ Network breach-checker_default      Removed                                                        0.2s
 ✔ Volume breach-checker_pgdata        Removed                                                        0.0s
PS C:\Users\kubar\breach-checker\breach-checker> docker compose up -d
[+] up 5/5
 ✔ Network breach-checker_default      Created                                                        0.0s
 ✔ Volume breach-checker_pgdata        Created                                                        0.0s
 ✔ Container breach-checker-db-1       Healthy                                                        6.0s
 ✔ Container breach-checker-backend-1  Healthy                                                       11.6s
 ✔ Container breach-checker-frontend-1 Started                                                       11.8s
PS C:\Users\kubar\breach-checker\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}

Odpowiedzi API po INSERT oraz po down + up, zwraca true, gdyż dane te są przechowywane na wolumenie, który po usunięciu (docker compose down -v) usunął nowy wpis oraz wgrał 89 skrótów ze skryptu inicjalizującego

3.
PS C:\Users\kubar\breach-checker\breach-checker> docker compose ps
NAME                        IMAGE                     COMMAND                  SERVICE    CREATED          STATUS                    PORTS
breach-checker-backend-1    breach-checker-backend    "python app.py"          backend    15 seconds ago   Up 8 seconds (healthy)    5000/tcp
breach-checker-backend-2    breach-checker-backend    "python app.py"          backend    15 seconds ago   Up 8 seconds (healthy)    5000/tcp
breach-checker-backend-3    breach-checker-backend    "python app.py"          backend    15 seconds ago   Up 8 seconds (healthy)    5000/tcp
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db         15 seconds ago   Up 14 seconds (healthy)   5432/tcp
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend   15 seconds ago   Up 2 seconds              0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

PS C:\Users\kubar\breach-checker\breach-checker> docker compose exec frontend nslookup backend
Server:         127.0.0.11
Address:        127.0.0.11:53

Non-authoritative answer:

Non-authoritative answer:
Name:   backend
Address: 172.19.0.4
Name:   backend
Address: 172.19.0.5
Name:   backend
Address: 172.19.0.3

backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:58] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:59] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:59] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:59] "POST /check HTTP/1.1" 200 -
backend-2  | check: hash=bc454...
backend-2  | 172.19.0.6 - - [19/Nov/2026 14:55:59] "POST /check HTTP/1.1"

backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:43] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:43] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:43] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:43] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:43] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:43] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:43] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:43] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:43] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:43] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:44] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:44] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:44] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:44] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:44] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:56:07] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:56:12] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:56:17] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:56:22] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:56:27] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:56:33] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:56:38] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:56:43] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:56:48] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:56:53] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:56:58] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:57:03] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:57:08] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:57:13] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:57:19] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:57:24] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:57:29] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:57:34] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:57:39] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:57:44] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:57:49] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:57:54] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:58:00] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:58:05] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:58:10] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:58:15] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:58:20] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:58:25] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:58:30] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:58:35] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:58:41] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [19/Nov/2026 14:58:46] "GET /health HTTP/1.1" 200 -
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:44] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:44] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:44] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:44] "POST /check HTTP/1.1" 200 -
backend-3  | check: hash=bc454...
backend-3  | 172.19.0.6 - - [19/Nov/2026 14:58:44] "POST /check HTTP/1.1" 200 -

Przed restartem frontendu ruch trafiał do jednej repliki, bo nginx tłumaczy nazwę backend na adaresy tylko raz przy starcie i przechowuje ten adres w pamięci podręcznej, a po restarcie frontendu nginx znowu przetłumaczył domenę i uzyskał adres backend-3. Gdyby backend miał dalej zdefiniowane mapowanie portu 5000:5000 skalowanie nie powiodło by się, ponieważ na hoście tylko jeden kontener może nasłuchiwać na jednym porcie.


Dodatkowe.
W razie przejęcia kontenera backendu atakujący uzyska dostęp do bazy wyłącznie z prawem `SELECT` na tabeli `leaked_hashes`, dzięki czemu nie będzie mógł modyfikować ani usuwać danych (`INSERT`, `UPDATE`, `DELETE`, `DROP`), zmieniać struktury bazy ani eskalować uprawnień na administratora serwera PostgreSQL – szkody po stronie bazy ograniczają się wyłącznie do nieautoryzowanego odczytu tej jednej tabeli.