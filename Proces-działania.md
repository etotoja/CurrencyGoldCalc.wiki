Proces działania Programu jest zawarty w kilku krokach:
1. Ekran tytułowy, pojawiający się po uruchomieniu Aplikacji. przedstawiający cel
programu i proszący o dalszą reakcję Użytkownika, tzn. wybór waluty albo złota,
wpisując “1” albo “2” w terminalu

2. Po wybraniu opcji “1” - Ekran wyboru waluty, gdzie Program pyta o 3 literowy kod waluty (np. USD, EUR, GBP - standard ISO 4217).<br>
  * Po wpisaniu 3 literowego kodu, Aplikacja ukazuje w następnym oknie wybraną walutę oraz jej aktualny kurs (w formie 1 X[kod waluty] = Y PLN), oraz pyta o inną datę w formacie RRRR-MM-DD. 
    * Na podstawie podanej daty Program pobiera informację o kursie waluty w danym dniu i zwraca stosowną informację.

3. Po wybraniu opcji “2” - Ekran kursu złota. Aplikacja pokazuje aktualny kurs złota, oraz pyta o inną datę w formacie RRRR-MM-DD.
  * Na podstawie podanej daty Program pobiera informację o kursie złota w danym dniu i zwraca stosowną informację.