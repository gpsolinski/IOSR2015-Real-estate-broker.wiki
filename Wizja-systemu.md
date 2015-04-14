#Wizja systemu

Aplikacja ma służyć do wystawiania ogłoszeń o sprzedaży mieszkań/domów. Będzie oferować dodawanie bardziej szczegółowych ogłoszeń wraz z zdjęciami i dokładnym opisem, jak i krótkich anonsów. Użytkownicy poszukujący mieszkania/domu będą mogli przeglądać (i przeszukiwać oraz filtrować) dostępne oferty i zgłaszać swoje zainteresowanie, o czym zostanie powiadomiony sprzedający i dalej nawiązać kontakt ze sprzedającym. Będą też mogli wysłać przez system pytanie do sprzedającego. Możliwe będzie też dodawanie wydarzeń takich jak oglądanie domu w wyznaczony dzień i zapisy użytkowników na nie.
 
##Scenariusze i przypadki użycia

**I Użytkownik rejestruje się w systemie.**
  1. Użytkownik wybiera opcję stworzenia konta w systemie.
  2. Użytkownik podaje login, hasło, adres e-mail.
  3. Opcjonalnie, użytkownik podaje dokładne dane kontaktowe.

**II Osoba zainterasowana sprzedażą domu/mieszkania wystawia za pomocą aplikacji klienckiej posiadłość na sprzedaż.**
  1. Użytkownik wybiera opcję wystawienia ogłoszenia sprzedaży nieruchomości.
    * Jeśli użytkownik jest niezalogowany, system przekierowuje na stronę logowania.
      + Jeśli użytkownik nie ma konta, Użytkownik rejestruje się w systemie.
    * Jeśli użytkownik nie podał przy rejestracji danych kontaktowych, uzupełnia je.
  2. Użytkownik podaje podstawowe informacje o wystawianej nieruchomości.
    * Opcjonalnie użytkownik dodaje zdjęcia lub kolejne informacje.

**III Osoba zainteresowana kupnem wyszukuje dostępne oferty.**
  1. Użytkownik wpisuje w pole tekstowe frazę, po której mają być dopasowane wyniki wyszukiwania.
  2. Opcjonalnie, użytkownik używa filtrów do zawężenia wyników wyszukiwania.

**IV Osoba zainteresowana kupnem przegląda oferty i wybiera tą, którą jest zainteresowany.**
  1. Osoba zainteresowana kupnem wyszukuje dostępne oferty.
  2. Użytkownik wybiera ofertę, którą jest zainteresowany.
    * Jeśli użytkownik jest niezalogowany, system przekierowuje na stronę logowania.
      + Jeśli użytkownik nie ma konta, Użytkownik rejestruje się w systemie.
  3. Użytkownik czyta szczegóły ogłoszenia.
  4. Opcjonalnie, użytkownik zgłasza zainteresowanie ofertą, o czym system powiadamia sprzedawcę.

**V Użytkownik wysyła wiadomość do sprzedającego odnośnie ogłoszenia.**
  1. Użytkownik przegląda oferty i wybiera tą, którą jest zainteresowany.
  2. Użytkownik wysyła wiadomość do sprzedającego.
  3. Opcjonalnie sprzedający odpowiada.
  4. Kroki 3 i 4 mogą być powtarzane dowolną ilość razy.

**VI Użytkownik sprzedający nieruchomość organizuje wydarzenie lub oglądanie w wyznaczonym dniu i godzinach.**
  1. Osoba zainterasowana sprzedażą domu/mieszkania wystawia za pomocą aplikacji klienckiej posiadłość na sprzedaż.
  2. Użytkownik wybiera opcję zorganizowania wydarzenia typu oglądanie domu.
  3. Użytkownik podaje dokładną datę i ramy czasowe wydarzenia.
  4. Opcjonalnie, użytkownik wybiera ilość czasu na jednego interesanta i podzielenie wydarzenia na sloty czasowe.

**VII Użytkownik zapisuje się na oglądanie lokalu.**
  1. Użytkownik sprzedający nieruchomość organizuje wydarzenie lub oglądanie w wyznaczonym dniu i godzinach.
  2. Osoba zainteresowana kupnem przegląda oferty i wybiera tą, którą jest zainteresowany.
  3. Użytkownik zapisuje się na wolny termin.
  4. Właściciel ogłoszenia zostaje o tym poinformowany.

   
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
