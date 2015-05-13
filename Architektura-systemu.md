##Architektura
System składa się z następujących komponentów:
* modułu klienckiego;
* podsystemu przechowywania danych.

Ilość instancji modułu klienckiego zależy od ilości klientów, którzy uruchamiają system. Natomiast instancja przechowywania danych jest jedna i znajduje się na serwerze.

Podsystem przechowywania danych stanowi podłączona Centralna Baza Danych (Database System).

Możemy wyszczególnić mniejsze moduły, które wykazują pomiędzy sobą interakcję:
* moduł odbierania wiadomości xml od klienta (Apache CXF);
* konwerter wiadomości xml na obiekty ActiveMQ (Active Camel);
* moduł nasłuchiwania i przekazywania ofert sprzedaży/wynajmu (ActiveMQ, implementacja przy użyciu topiców, implementacja przy użyciu kolejek);
* webservice umożliwiający logowanie/ rejestrowanie użytkownika oraz wybieranie preferencji ofert.
* dostarczenie nowemu użytkownikowi ogłoszeń z bazy danych (ActiveMQ, przy użyciu kolejek).

Poniżej przedstawiono model architektury z wyszczególnieniem technologii, które są używane w poszczególnych modułach i interakcją między nimi.

![Architektura](http://student.agh.edu.pl/~dojarosz/IOSR2015/architektura.jpg)

##Baza danych:

W bazie danych chcemy przechowywać użytkowników, ich ogłoszenia oraz wiadomości, dostarczone do naszego systemu. Baza posiada cztery tabele, będące w relacjach przedstawionych na poniższym diagramie.

![Schemat bazy danych](http://student.agh.edu.pl/~dojarosz/IOSR2015/baza.jpg)