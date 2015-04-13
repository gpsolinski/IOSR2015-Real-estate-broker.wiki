#Wizja systemu

Aplikacja ma służyć do wystawiania ogłoszeń o sprzedaży mieszkań/domów. Będzie oferować dodawanie bardziej szczegółowych ogłoszeń wraz z zdjęciami i dokładnym opisem, jak i krótkich anonsów. Użytkownicy poszukujący mieszkania/domu będą mogli przeglądać (i przeszukiwać oraz filtrować) dostępne oferty i zgłaszać swoje zainteresowanie, o czym zostanie powiadomiony sprzedający i dalej nawiązać kontakt ze sprzedającym. Będą też mogli wysłać przez system pytanie do sprzedającego. Możliwe będzie też dodawanie wydarzeń takich jak oglądanie domu w wyznaczony dzień i zapisy użytkowników na nie.
 
##Scenariusze i przypadki użycia

I Osoba zainterasowana sprzedażą domu/mieszkania wystawia za pomocą aplikacji klienckiej posiadłość na sprzedaż.
  1. Użytkownik wybiera opcję wystawienia ogłoszenia sprzedaży nieruchomości.
    * Jeśli użytkownik jest niezalogowany, system przekierowuje na stronę logowania.
      + Jeśli użytkownik nie ma konta, rejestruje się, podając nazwę użytkownika i hasło.
    * Użytkownik podaje dane kontaktowe.
  2. Użytkownik podaje podstawowe informacje o wystawianej nieruchomości.
    * Opcjonalnie użytkownik dodaje zdjęcia lub kolejne informacje.



II Osoba zainteresowana kupnem przegląda oferty i wybiera ktorąś.
  1. Użytkownik przegląda oferty dostępne w systemie.
    * Może wyszukiwać ofert po frazie bądź innych kryteriach, lub wyświetlić wszystkie.
  2. Użytkownik wybiera ofertę, którą jest zainteresowany.
    * Jeśli użytkownik jest niezalogowany, system przekierowuje na stronę logowania.
      + Jeśli użytkownik nie ma konta, rejestruje się, podając nazwę użytkownika i hasło.
  3. Użytkownik czyta szczegóły ogłoszenia.
    * Użytkownik może wysłać wiadomość (pytanie) do sprzedającego.
  4. Użytkownik zgłasza zainteresowanie ofertą, o czym system powiadamia sprzedawcę.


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
