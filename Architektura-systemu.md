##Architektura systemu

System będzie się składał z dwóch podstawowych części: Klient oraz Serwer z podsystemem przechowywania danych. 

**Klient**
Będzie to aplikacja webowa umożliwiająca, w zależności od typu zalogowanego użytkownika, przeglądanie ofert sprzedaży lub ich dodawanie oraz kontakt sprzedawcy z zainteresowanym, dodawanie i dołączanie do wydarzeń. Klient będzie się kontaktował z brokerem za pomocą wiadomości SOAP. Klasy klienta będą generowane z pliku wsdl dostarczonego wraz z serwerem. Aplikacja kliencka będzie się składała z:
- Moduł logowania
- Moduł dodawania ofert
- Moduł przeglądania ofert
- Moduł wiadomości
- Moduł wydarzeń

Ilość instancji modułu klienckiego zależy od ilości klientów, którzy uruchamiają system. Natomiast instancja przechowywania danych jest jedna i znajduje się na serwerze.

**Serwer**
Będzie to aplikacja zajmująca się odbieraniem dodawanych ofert od aplikacji klienckich, zapisywaniem ofert do bazy danych oraz rozsyłaniem tych ofert do wszystkich aktywnych aplikacji klienckich. Serwer będzie się składał z:
* brokera, przez który będą się kontaktować aplikacje klienckie
* bazy danych SQL w której będą zapisywane wszystkie oferty
* systemu, który będzie odpowiadał za połączenie brokera z bazą danych oraz będzie obsługiwał zapytania i komunikaty. System będzie zawierał moduły: Moduł logowania, Moduł obsługi dodawanych ofert, Moduł obsługi przeglądania ofert, Moduł wiadomości, Moduł wydarzeń

Ze względu na użyte technologie możemy wyszczególnić mniejsze moduły, które wykazują pomiędzy sobą interakcję:
* moduł odbierania wiadomości xml od klienta (Apache CXF);
* konwerter wiadomości xml na obiekty ActiveMQ (Active Camel);
* moduł nasłuchiwania i przekazywania ofert sprzedaży/wynajmu (ActiveMQ, implementacja przy użyciu topiców, implementacja przy użyciu kolejek);
* webservice umożliwiający logowanie/ rejestrowanie użytkownika oraz wybieranie preferencji ofert.
* dostarczenie nowemu użytkownikowi ogłoszeń z bazy danych (ActiveMQ, przy użyciu kolejek).

Podsystem przechowywania danych stanowi podłączona Centralna Baza Danych (Database System).

Poniżej przedstawiono model architektury z wyszczególnieniem technologii, które są używane w poszczególnych modułach i interakcją między nimi.

![Architektura](http://student.agh.edu.pl/~dojarosz/IOSR2015/architektura.jpg)

##Baza danych

W bazie danych chcemy przechowywać użytkowników, ich ogłoszenia oraz wiadomości, dostarczone do naszego systemu. Baza posiada trzy tabele, będące w relacjach przedstawionych na poniższym diagramie.

![Schemat bazy danych](http://student.agh.edu.pl/~dojarosz/IOSR2015/baza.jpg)

###Tabela Message
Zawiera istotne informacje na temat wiadomości przesyłanej Użytkownikowi o ofercie, która jest w zakresie jego zainteresowań (_topic_). Zawiera odniesienia do nadawcy i adresata wiadomości (_sender_ oraz _recipient_), odniesienie do oferty, której tyczy się wiadomość (_estateOffer_), czasie wysłania (_sendTime) oraz treść wiadomości (_content_). Każda wiadomość zawiera również numer porządkowy konwersacji (_conversationId_).

###Tabela User
Przechowuje informacje na temat zarejestrowanego Użytkownika w systemie. Przechowuje unikalną nazwę identyfikacyjną, która reprezentuje Użytkownika (_login_), jego imię i nazwisko (_firstName_, _lastName_), adres skrzynki elektronicznej (_email_) oraz numer telefonu (_phoneNumber_).

###Tabela EstateOffer
Zawiera informacje na temat wystawionej oferty kupna/sprzedaży nieruchomości w systemie. Przechowuje odniesienia do właściciela oferty (_owner_), tytuł oferty (_title_), datę wystawienia oferty i wygaszenia oferty w systemie (_creationTime_, _validTime_) oraz informacje dotyczące samej nieruchomości: typ nieruchomości (_estateType_), opis (_description_), całkowity metraż (_totalArea_), metraż użytkowy (_livingArea_), metraż gruntowy (_frontYardArea_, _bachYardArea_), liczba sypialni (_numberOfBedroms_), liczba kondygnacji (_numberOfFloors_), numer piętra (_floorNumber_), informację na temat kuchni oddzielnej (nie w aneksie - _seperateKitchen_) oraz liczbę miejsc postojowych (_garageForCars_).

**EstateType** jest typem wyliczeniowym posiadającym dwie właściwości _APARTAMENT_ oraz _HOUSE_.