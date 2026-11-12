1.
PS C:\Users\kubar\breach-checker\breach-checker> curl.exe http://localhost:5000/health
{"status":"ok"}
PS C:\Users\kubar\breach-checker\breach-checker> docker logs backend
Wczytano 89 hashy z /app/data/leaked-sha1.txt
 * Serving Flask app 'app'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:5000
 * Running on http://172.19.0.2:5000
Press CTRL+C to quit
172.19.0.1 - - [12/Nov/2026 15:07:24] "GET /health HTTP/1.1" 200 -
172.19.0.1 - - [12/Nov/2026 15:07:39] "GET /health HTTP/1.1" 200 -


2.
PS C:\Users\kubar\breach-checker\breach-checker> docker run --rm --network breach-net healthcheck-probe
backend: OK
PS C:\Users\kubar\breach-checker\breach-checker> docker run --rm healthcheck-probe
backend: UNREACHABLE
PS C:\Users\kubar\breach-checker\breach-checker> docker stop backend
backend
PS C:\Users\kubar\breach-checker\breach-checker> docker run --rm --network breach-net healthcheck-probe
backend: UNREACHABLE
PS C:\Users\kubar\breach-checker\breach-checker> docker start backend
backend

backend nie działa bez --network, choć backend jest uruchomiony, ze względu na to, że domyślnie sonda trafia do ogólnej sieci bridge, gdzie adres "backend" nie jest tłumaczony na adres IP oraz ze względu na to, że kontener backend znajduje się w sieci breach-net, która jest odizolowana od bridge.


3.
PS C:\Users\kubar\breach-checker\breach-checker> docker exec backend sh -c "echo notatka > /tmp/notatka.txt"
PS C:\Users\kubar\breach-checker\breach-checker> docker restart backend
backend
PS C:\Users\kubar\breach-checker\breach-checker> docker exec backend cat /tmp/notatka.txt
notatka
PS C:\Users\kubar\breach-checker\breach-checker> docker rm -f backend
backend
PS C:\Users\kubar\breach-checker\breach-checker> docker run -d --name backend --network breach-net -p 5000:5000 -v ./data/leaked-sha1.txt:/app/data/leaked-sha1.txt:ro breach-checker-backend:v1
8a2b67d5bfcde2253807c541950e8014bea10924a7f06398ea3d91836992a2e2
PS C:\Users\kubar\breach-checker\breach-checker> docker exec backend cat /tmp/notatka.txt
cat: /tmp/notatka.txt: No such file or directory

Thu Nov 12 15:23:48 UTC 2026
Thu Nov 12 15:23:55 UTC 2026

Plik notatka.txt przetrwał restart, bo Docker przetrzymuje go w warstwie zapisu, dopiero po usunięciu kontenera i stworzeniu go na nowo, plik zostaje usunięty.
Plik historia.txt przetrwał, choć oba kontenery zostały usunięte, ponieważ były one zapisane w wolumenie, który jest zarządzany przez Dockera niezależnie od zarządzania życiem konetera.
Lista wycieków przetrwałaby docker rm ze względu na to, że jest podpięta do hosta za pomocą bind mount'a, który używa pamięci hosta - dopóki nie zostanie z niego usunięty to przetrwa każde docker rm i manipulowanie kontenerami.