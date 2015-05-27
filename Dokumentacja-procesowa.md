#Proces realizacji
Produkt będzie obejmował oprogramowanie, wspierające wystawiania ofert sprzedaży mieszkań i domów, jak również umożliwiające przeglądanie i filtrowanie dodanych wcześniej ogłoszeń, jak również informowanie Klienta o ofertach, którymi jest zainteresowany.
Ze względu na charakter projektowy produktu, przyjęliśmy realizację produktu w języku uniwersalnym i wieloplatformowym - języku Java.

##Wstępne założenia i cel
###Wymagania funkcjonalne
Poniżej opisujemy przyjęte na początku wymagania, dotyczące realizowanej aplikacji.
* rozróżnienie dwóch typów użytkowników - Klient oraz Sprzedający;
* przeglądanie istniejących ofert;
* filtrowanie ofert według przypisanych przez wystawiającego kategorii;
* dostarczanie nowych ogłoszeń bezpośrednio do Klienta, według wcześniej wybranych przez niego preferencji;
* możliwość odpowiedzenia na ogłoszenie;
* możliwość wysłania zapytania do Sprzedającego;
* dodawanie wydarzeń oglądania domu/mieszkania.

###Wymagania niefunkcjonalne
* szybkość działania
* interfejs graficzny użytkownika

##Ocena ryzyka
Analiza wykonywalności produktu skupiła się głównie na realizacji czasowej.
Potencjalnymi zagrożeniami dla projektu mogą być:
* zbyt mała ilość czasu na zadany poziom skomplikowania projektu;
* zbyt duża ilość określonych funkcjonalności;
* słaba komunikacja pomiędzy członkami zespołu;
* problemy technologiczne - zły dobór technologii, realizujących poszczególne moduły aplikacji;
* zmiana wymagań w trakcie realizacji;
* niespójności lub braki w dokumentacji.

##Przebieg prac
Poniżej opisano proces tworzenia systemu od początku prac, przez konfigurację do krystalizacji ostatecznej wersji, dostarczonej w tym projekcie.

##Przyjęta metodologia
Projekt realizowano zgodnie z założeniami metodologii przyrostowej. W tym celu organizowano spotkania zespołowe, pracę nad projektem dzielono na mniejsze taski, zastosowano również metodę pair programming.

Przy tworzeniu projektu zastosowano pomocnicze narzędzia i technologie:
* JUnit, ułatwiający realizację testów jednostkowych;
* Maven, realizujący spójność w budowaniu projektu;
* issue tracker, udostępniony na serwerze GitHub.

Zdecydowano realizować projekt w oparciu o system kontroli wersji, dostarczonego przez GitHub.

##Przegląd użytych technologii
* **Apache Camel**
zapewnia obiektową implementację Enterprise Integration Patterns, używają API (albo Domain Specific Language) do konfiguaracji zasad routingu i pośrednictwa.
Nie potrzebuje plików konfiguracyjnych w XMLu (ale jest to wspierane).
* **Apache ActiveMQ**
Open-sourcowy broker wiadomości napisany w Javie z pełnym klientem JMS. Wpiera komunikację z więcej niż ednym klientem/serwerem. Komunikacja jest zarządzana przy użyciu takich featurów:
* tworzenie klastrów
* korzystania z dowolnej bazy danych
* JMS
* pamięci wirtualnej, podręcznej i journal persistency

Używa Apache ServiceMix, Mule, ale również Apache Camel, Apache CXF.
* **Apache CXF**
// dopisac
* **OSGi**
pomaga wyspecyfikować system modułowy i platformy serwisowe w Javie, implowanelementując gotowe dynamiczne komponenty modelu. Aplikacje i komponenty, pochodzą z tzw. bundli, które mogą być zainstalowane, zastopowane, uruchomione lub odinstalowane. Cykl życia aplikacji jest zaimplementowany zgodnie z ustalonymi zasadami. Serwis rejestracyjny bundli umożliwia odnalezienie najnowszej implementacji serwisu, usunięcie serwisu lub płynną adaptację najnowszej paczki.

##Testy aplikacji
![Testy](http://student.agh.edu.pl/~dojarosz/IOSR2015/testy.jpg)

##Podsumowanie procesu projektowego
Czas procesu projektowego był ograniczony. Większość założonych celów zostało zrealizowane, poza funkcjonalnością dodawania wydarzeń oglądania mieszkania. System działa sprawnie o czym świadczą testy przedstawione w poprzednim punkcie.

##Podział prac
* Michał Adamczyk - opis architektury, implementacja części modelu, prezentacja;
* Dawid Czech - notatki ze spotkań, opis architektury, implementacja części realizującej kontakt z klientem;
* Dorota Jarosz-Tatara - notatki ze spotkań, dokumentacja procesowa, opis architektury, przyjętych technologii, prezentacja;
* Grzegorz Soliński - notatki ze spotkań, opis wizji produktu, przypadków użycia, implementacja modelu, część persystencji oraz testy systemu.