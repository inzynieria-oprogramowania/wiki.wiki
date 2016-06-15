* function nowy()

Wywołuje skrypt.php z odpowiednim argumentem w adresie, a następnie wywołuje funkcję
odpowiedz()

* function odpowiedz()

Funkcja odpowiedz sprawdza czy połączenie zostało ustanowione poprawnie oraz czy
strona istnieje, jeśli tak to odpowiedzi z serwera „skrypt.php” wysyłane sa do main.php
do panelu o nazwie „pole”.

* function wygeneruj()

Funkcja odpowiedz sprawdza czy połączenie zostało ustanowione poprawnie oraz czy
strona istnieje, jeśli tak to odpowiedzi z serwera „skrypt.php” wysyłane są do main.php
do panelu o nazwie „kod€”.

*  function resetuj()

Funkcja resetuj wywołuje odpowiednią funkcje w pliku skrypt.php, oraz wywołuje
funkcję wyczyść, które mają za zadanie zresetowanie wszystkich wprowadzonych
danych, oraz usuwa plik kalendarz.ics

* function wyczysc()

Funkcja wyczyść czyści dane w pliku main.php w panelach „pole” oraz „kod”.

* function pobierz()

Funkcja pobierz wywołuje plik skrypt.php z odpowiednim argumentem oraz pobiera plik
kalendarz.ics