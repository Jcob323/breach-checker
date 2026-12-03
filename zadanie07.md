1.

breach-checker-frontend:prod (bez --ignore-unfixed):
```
Total: 13 (HIGH: 13, CRITICAL: 0)
```

breach-checker-frontend:prod (z --ignore-unfixed):
```
Total: 13 (HIGH: 13, CRITICAL: 0)
```

breach-checker-backend:prod (bez --ignore-unfixed):
```
Total: 54 (HIGH: 54, CRITICAL: 0)
```

breach-checker-backend:prod (z --ignore-unfixed):
```
Total: 1 (HIGH: 1, CRITICAL: 0)
```

Flaga --pull obniżyła liczbę podatności we frontendzie z 24 (1 CRITICAL) do 13 (0 CRITICAL), bo zaktualizowała bazowy nginx:alpine (Alpine 3.24.4 zamiast 3.24.3). W backendzie wynik się nie zmienił (54 HIGH), ponieważ baza python:3.12-slim (Debian 13.8) była już aktualna, a 53 z 54 podatności nie mają jeszcze poprawek.

2.

backend-1  | FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']

PS C:\Users\kubar\breach-checker\breach-checker> docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"
PS C:\Users\kubar\breach-checker\breach-checker> docker compose exec backend touch /tmp/test
PS C:\Users\kubar\breach-checker\breach-checker> docker compose exec backend grep CapEff /proc/1/status
CapEff: 0000000000000000

PS C:\Users\kubar\breach-checker\breach-checker> docker compose exec backend pytest
=========================================== test session starts ===========================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items

tests/test_check.py ........                                                                        [100%]

============================================ 8 passed in 0.12s ============================================

read_only: true blokuje zapis i modyfikację plików w kontenerze, cap_drop: [ALL] odbiera procesowi wszystkie uprawnienia jądra (capabilities), a no-new-privileges:true uniemożliwia zdobycie wyższych uprawnień (np. przez pliki SUID). W przeciwieństwie do USER appuser, które opiera się tylko na uprawnieniach plików (katalogi takie jak /tmp wciąż pozwalają na zapis), read_only: true blokuje zapis w całym systemie plików kontenera poza jawnie dodanymi montowaniami (tmpfs lub bind mount).

3.

PS C:\Users\kubar\nw-kurs\lab07-sekret> docker history sekret-demo:plik
IMAGE          CREATED          CREATED BY                                      SIZE      COMMENT
8a6fb7d23e3b   10 seconds ago   RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     8.19kB    buildkit.dockerfile.v0
<missing>      11 seconds ago   RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   4.1kB     buildkit.dockerfile.v0
<missing>      11 seconds ago   COPY klucz.txt /tmp/klucz.txt # buildkit        12.3kB    buildkit.dockerfile.v0
<missing>      3 weeks ago      CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      ADD alpine-minirootfs-3.22.8-x86_64.tar.gz /…   8.97MB    buildkit.dockerfile.v0

PS C:\Users\kubar\nw-kurs\lab07-sekret> Get-ChildItem obraz/blobs/sha256 | Where-Object { tar -tf $_.FullName 2>$null | Select-String '^tmp/klucz.txt$' } | ForEach-Object { tar -xOf $_.FullName tmp/klucz.txt }
tajny-klucz-jakub

RUN rm nie usuwa pliku z obrazu, lecz tylko ukrywa go w nowej warstwie, a oryginał nadal zostaje w poprzedniej warstwie utworzonej przez COPY. Klucz potrzebny przy budowaniu należy przekazać przez docker build --secret i RUN --mount=type=secret, aby nie trafił do warstw ani historii obrazu.