1.

Z błędem:
https://github.com/Jcob323/breach-checker/actions/runs/48576131300

#13 0.255       L14 |        <h1>Breach Checker
#13 0.256                    ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)
#13 0.256 
#13 0.258 Scanned 1 files, found 1 errors in 1 files (17 ms)

Bezblędny:
https://github.com/Jcob323/breach-checker/actions/runs/48577104555

Teraz docker-compose.ci.yml pobiera z rejestru GHCR oba gotowe obrazy produkcyjne (backend i frontend) zbudowane w poprzednich krokach, więc test weryfikuje dokładnie te artefakty, które trafią do użytkownika. Wcześniej z rejestru pobierany był tylko obraz backendu, a frontend nie był testowany jako obraz produkcyjny.

2.

Z błędem:
https://github.com/Jcob323/breach-checker/actions/runs/48580231966

Bezbłędny:
https://github.com/Jcob323/breach-checker/actions/runs/48580819205

Po nieudanym uruchomieniu tag latest backendu nadal wskazywał na poprzedni, działający obraz z wcześniejszego zielonego przebiegu, ponieważ zepsuty obraz otrzymał wyłącznie tag z skrótem commita, a job promote został pominięty. Jest to kluczowe dla każdego, kto pobiera obraz bez podawania konkretnego tagu (Docker domyślnie pobiera wtedy :latest), gdyż chroni to użytkowników i środowiska przed pobraniem uszkodzonej wersji aplikacji.

3.

PS C:\Users\kubar\breach-checker\breach-checker> docker pull ghcr.io/jcob323/breach-checker-backend:latest
latest: Pulling from jcob323/breach-checker-backend
2ffed14658e4: Pull complete
5fc0f20e9739: Pull complete
0e095a123d0f: Pull complete
28180e979a95: Pull complete
7ab388fb32cb: Pull complete
Digest: sha256:03ef517c15e35dfc79ed3a664734f408105f8345df1b2319914a753e64dd9a1d
Status: Downloaded newer image for ghcr.io/jcob323/breach-checker-backend:latest
ghcr.io/jcob323/breach-checker-backend:latest

PS C:\Users\kubar\breach-checker\breach-checker> docker pull ghcr.io/jcob323/breach-checker-backend:531a624183b0e0453ee35e667dbe32ad34c31fee
531a624183b0e0453ee35e667dbe32ad34c31fee: Pulling from jcob323/breach-checker-backend
Digest: sha256:03ef517c15e35dfc79ed3a664734f408105f8345df1b2319914a753e64dd9a1d
Status: Downloaded newer image for ghcr.io/jcob323/breach-checker-backend:531a624183b0e0453ee35e667dbe32ad34c31fee
ghcr.io/jcob323/breach-checker-backend:531a624183b0e0453ee35e667dbe32ad34c31fee

PS C:\Users\kubar\breach-checker\breach-checker> docker images --digests ghcr.io/jcob323/breach-checker-backend
REPOSITORY                               TAG                                        DIGEST                                                                    IMAGE ID       CREATED         SIZE
ghcr.io/jcob323/breach-checker-backend   531a624183b0e0453ee35e667dbe32ad34c31fee   sha256:03ef517c15e35dfc79ed3a664734f408105f8345df1b2319914a753e64dd9a1d   03ef517c15e3   3 minutes ago   211MB
ghcr.io/jcob323/breach-checker-backend   latest                                     sha256:03ef517c15e35dfc79ed3a664734f408105f8345df1b2319914a753e64dd9a1d   03ef517c15e3   3 minutes ago   211MB

PS C:\Users\kubar\breach-checker\breach-checker> docker push ghcr.io/jcob323/breach-checker-backend:latest
The push refers to repository [ghcr.io/jcob323/breach-checker-backend]
e3e428093f5e: Layer already exists
30cf67d7101c: Layer already exists
286d8c291daa: Layer already exists
40748add9f4f: Layer already exists
28180e979a95: Layer already exists
5fc0f20e9739: Layer already exists
0e095a123d0f: Layer already exists
7ab388fb32cb: Layer already exists
2ffed14658e4: Layer already exists
latest: digest: sha256:03ef517c15e35dfc79ed3a664734f408105f8345df1b2319914a753e64dd9a1d size: 2199

Oba tagi (`latest` oraz hash ostatniego commita `531a624183b0e0453ee35e667dbe32ad34c31fee`) mają dokładnie ten sam `DIGEST` (`sha256:03ef517c15e35dfc79ed3a664734f408105f8345df1b2319914a753e64dd9a1d`) i `IMAGE ID`, co potwierdza, że wskazują na ten sam obraz zatwierdzony w kroku `promote`. Polecenie `docker pull` zadziałało bez autoryzacji, ponieważ po zmianie widoczności na publiczną pakiet jest dostępny do odczytu dla każdego. Zapis (`docker push`) w GHCR wymaga uwierzytelnienia użytkownika z uprawnieniem zapisu — w pipeline'ie służył do tego token `GITHUB_TOKEN` z zakresem `write:packages`, natomiast lokalnie na Windowsie mimo `docker logout` polecenie również przeszło, ponieważ Docker Desktop Credential Helper przechował token w menedżerze poświadczeń systemu.