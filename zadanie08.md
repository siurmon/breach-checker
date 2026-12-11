# Zadanie 08

> Wersja robocza: uruchomienia i wyniki poleceń należy pobrać z rzeczywistego GitHub Actions i Dockera. Skrypt `dokonczenie-zadanie08.sh` (obok katalogu repozytorium) uzupełni ten dokument automatycznie po wykonaniu wszystkich etapów.

## 1. Frontend w pipeline

- Nieudane uruchomienie `build-frontend` (commit `7f05ec823ed02ef48c9b98189ca6d26637dc2dba`): DO UZUPEŁNIENIA
- Następne zielone uruchomienie (commit `4f20e3db7a8c2c7fdf39c87bfe2dc0ed4604113f`): DO UZUPEŁNIENIA

Błąd htmlhint:

```text
DO UZUPEŁNIENIA — skopiuj rzeczywistą linię błędu z logu.
```

Job `verify` pobiera z GHCR obrazy backendu i frontendu oznaczone SHA tego samego commita, a następnie uruchamia je bez lokalnego budowania. W poprzednim pipeline tylko backend był pobierany z rejestru, a frontend był budowany lokalnie.

## 2. Latest tylko po weryfikacji

- Nieudane `verify`, pominięte `promote` (commit `5861024cb3ca6fa17d7adb9e6c5b50a223ac9166`): DO UZUPEŁNIENIA
- Następne zielone uruchomienie (commit `161de65134a2b45989af1fad0f004bdb88af099b`): DO UZUPEŁNIENIA

Oczekiwany wynik: po nieudanym uruchomieniu `latest` backendu nadal wskazuje na poprzedni poprawny obraz z commita `4f20e3db7a8c2c7fdf39c87bfe2dc0ed4604113f`, ponieważ `promote` jest pomijany. Osoba wykonująca `docker pull` bez tagu pobiera domyślnie `latest`, więc nie otrzymuje uszkodzonej wersji.

## 3. Publiczny pakiet — odczyt bez tokenu, zapis z tokenem

Po zmianie widoczności obu pakietów i wykonaniu `docker logout ghcr.io`:

```text
$ docker pull ghcr.io/franzulek/breach-checker-backend:latest
DO UZUPEŁNIENIA
```

```text
$ docker pull ghcr.io/franzulek/breach-checker-backend:161de65134a2b45989af1fad0f004bdb88af099b
DO UZUPEŁNIENIA
```

```text
$ docker images --digests ghcr.io/franzulek/breach-checker-backend
DO UZUPEŁNIENIA
```

```text
$ docker push ghcr.io/franzulek/breach-checker-backend:latest
DO UZUPEŁNIENIA
```

Oczekiwany wynik: oba tagi mają identyczny digest, czyli wskazują na ten sam obraz. Publiczna widoczność pakietu umożliwia anonimowe pobieranie, ale publikacja wymaga uwierzytelnienia i uprawnień do zapisu. Token z zakresem `write:packages` służył do publikacji obrazów w GHCR.
