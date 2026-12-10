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

