Dane wejściowe:

– $plik - nazwa pliku, w którym będzie wygenerowany kod ical

– $tabela – nazwa tabeli w bazie danych

Funkcja wygeneruj pobiera z adresu url date oraz pobiera dane z bazy danych mysql z tabeli 
„ical" i za pomocą tych danych tworzy plik „kalendarz.ics” odpowiednio sformatowany, tak aby 
został poprawnie zaimportowany do kalendarza google.