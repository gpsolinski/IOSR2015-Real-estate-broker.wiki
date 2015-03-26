#Wizja systemu

Aplikacja ma wspomagać sprzedawców nieruchomości
 
##Przypadki użycia

1. Osoba zainterasowana sprzedażą domu/mieszkania wystawia za pomocą aplikacji klienckiej posiadłość na sprzedaż.
1. Osoba zainteresowana kupnem przegląda oferty i wybiera ktorąś.
1. Sprzedawca jest powiadamiany o tym, że ktoś wybrał jego ofertę.

##Architektura systemu

Aplikacja internetowa na bazie web service'u

##Przegląd technologii

**Apache Camel**
zapewnia obiektową implementacją Eterprise Integration Patterns, używając API (albo Domain Specific Language) do konfiguaracji zasad routingu i pośrednictwa.
Nie potrzebuje plików konfiguracyjnych w XMLu (ale jest to wspierane).

**Apache ActiveMQ**
Open-sourcowy broker wiadomości napisany w Javie z pełnym klientem JMS. Wpiera komunikację z więcej niż ednym klientem/serwerem. Komunikacja jest zarządzana przy użyciu takich featurów:
* tworzenie klastrów
* korzystania z dowolnej bazy danych
* JMS
* pamięci wirtualnej, podręcznej i journal persistency

Używa Apache ServiceMix, Mule, ale również Apache Camel, Apache CXF.

**OSGi**
pomaga wyspecyfikować system modułowy i platformy serwisowe w Javie, implowanelementując gotowe dynamiczne komponenty modelu. Aplikacje i komponenty, pochodzą z tzw. bundli, które mogą być zainstalowane, zastopowane, uruchomione lub odinstalowane. Cykl życia aplikacji jest zaimplementowany zgodnie z ustalonymi zasadami. Serwis rejestracyjny bundli umożliwia odnalezienie najnowszej implementacji serwisu, usunięcie serwisu lub płynną adaptację najnowszej paczki.
