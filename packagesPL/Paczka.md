# Paczka

## W jaki sposób zadanie jest sprawdzane?

#### Wersja opisowa

Program wysłany do oceny na SIO2 jest uruchamiany na przygotowanych przez autora zadania testach.
Każdy test jest opisany przez plik wejściowy, plik wyjściowy, limit czasu oraz limit pamięci.
Zawartość pliku wejściowego jest przekazywana na standardowe wejście przesłanego do oceny progamu.
Jeżeli program zakończy się poprawnie, a podczas wykonania nie przekroczy limitu czasu
ani limitu pamięci, jego wyjście jest porównywane z zawartością pliku wyjściowego.
Jeżeli wyjście programu jest zgodne z oczekiwanym (tj. opisanym w pliku wyjściowym) wyjściem,
za dany test przyznawane są punkty.

#### Wersja wypunktowana

1. Zgłoszenie uczestnika trafia na sio2.
2. Kod jest kompilowany w bezpiecznym środowisku.
3. Kod jest uruchamiany na testach (plikach wejściowych)
4. Wynik działania programu jest porównywany z odpowiednim (plikiem wejściowym). 

## Czym jest paczka

Paczka to skompresowane archiwum które zawiera m. in. treści zadań, testy i plik konfiguracyjny.
Dopuszczalne formaty to: tar, tar.bz2, tar.gz, tgz, tz2 oraz zip.
Wewnątrz archiwum powinien znajdować się katalog o nazwie odpowiadającej skrótowi zadania.
Skrót zadania to ciąg małych liter alfabetu łacińskiego (tradycyjnie o długości 3 znaków)
identyfikujący zadanie. Zazwyczaj są to pierwsze trzy litery nazwy zadania.
Spróbujmy przygotować teraz najprostrzą paczkę.

(POMYSŁ)
Naszym zadaniem będzie podnieś liczbę do kwadratu.
Nadać skrót zadania i posługiwać się nomenklaturą w praktyce.

### Katalogi

Najprostrza paczka musi zawierać poniższe katalogi:

- doc - z treścią zadania;
- prog - z rozwiązaniem wzorcowym;
- in - pliki wejściowe;
- out - pliki wyjściowe;

### Treść

(REDAKCJA)
Treść zadania to dokument w formacie pdf.
Możemy go wygenerować w dowolny sposób (word, TEX, google docs).
W naszym przypadku będzie to [kwa.pdf](link/do/kwa.pdf).
(TREŚCI MOGĄ BYĆ TEŻ W HTMLU JEŚLI DOBRZE PAMIĘTAM)

### Pliki wejściowe i wyjściowe

Na SIO2 testy oznaczane są kolejnymi liczbami naturalnymi.
Nazwy plików wejściowych składają się ze skrótu zadania numeru testu,
a ich rozszerzenie to .in.
Dla plików wyjściowych rozszerzenie to .out.

(NIE WIEM CZY LEPIEJ PISAĆ O IN/OUT CZY OD RAZU O IN + WZORCÓWKA DO GENEROWANIA OUTÓW)


### Rozwiązanie wzorcowe

Do wygenerowania testów potrzebne nam będzie rozwiązanie wzorcowe.
Może ono zostać napisane w C++, lub Pythonie.
Rozwiązanie wzorcowe powinno dbać o białe znaki
(brak spacji na końcu linii, plik zakończony pustą linią).
Spokojnie, uczestnicy nie bedą musieli o nie dbać.
Na potrzeby tego tutoriala zostało zaimplementowane rozwiązania w obu językach.
Tutaj rozwiązanie wzorcowe w C++ [kwa.cpp](link/do/kwa.cpp),
tutaj w Pythonie [kwa1.py](link/do/kwa1.py).

### Plik konfiguracyjny

Plik konfiguracyjny
W celu określenia limitów czasu, limitów pamięci, nazwy zadania i punktacji używa się pliku
konfiguracyjnego, umieszczanego w głównym katalogu paczki pod nazwą config.yml.
Plik powinien zawierać:
- title - nazwę zadania
- time_limit - limit czasowy (jeden wszystkich testów)
- memory_limit - limit pamięciowy (jeden dla wszystkich testów)
- scores - punktacje dla każdego testu
(ROZŁOŻYĆ NA OSOBNE PARAGRAFY TO ZA MAŁO SZCZEGÓLNIE O SCORES)
(EWENTUALNIE ROZPISAĆ DLA ZAAWANSOWANEJ PACZKI)


