#Wizja systemu

Aplikacja ma służyć do wystawiania ogłoszeń o sprzedaży mieszkań/domów. Będzie oferować dodawanie bardziej szczegółowych ogłoszeń wraz z zdjęciami i dokładnym opisem, jak i krótkich anonsów. Użytkownicy poszukujący mieszkania/domu będą mogli przeglądać (i przeszukiwać oraz filtrować) dostępne oferty i zgłaszać swoje zainteresowanie, o czym zostanie powiadomiony sprzedający i dalej nawiązać kontakt ze sprzedającym. Będą też mogli wysłać przez system pytanie do sprzedającego. Możliwe będzie też dodawanie wydarzeń takich jak oglądanie domu w wyznaczony dzień i zapisy użytkowników na nie.
 
##Scenariusze i przypadki użycia

**I Użytkownik rejestruje się w systemie.**
  1. Użytkownik wybiera opcję stworzenia konta w systemie.
  2. Użytkownik podaje login, hasło, adres e-mail.
  3. Opcjonalnie, użytkownik podaje dokładne dane kontaktowe.

![](http://student.agh.edu.pl/~solinski/iosr2015/U%c5%bcytkownik%20rejestruje%20si%c4%99%20w%20systemie.jpg)

***

**II Osoba zainterasowana sprzedażą domu/mieszkania wystawia za pomocą aplikacji klienckiej posiadłość na sprzedaż.**
  1. Użytkownik wybiera opcję wystawienia ogłoszenia sprzedaży nieruchomości.
    * Jeśli użytkownik jest niezalogowany, system przekierowuje na stronę logowania.
      + Jeśli użytkownik nie ma konta, Użytkownik rejestruje się w systemie.
    * Jeśli użytkownik nie podał przy rejestracji danych kontaktowych, uzupełnia je.
  2. Użytkownik podaje podstawowe informacje o wystawianej nieruchomości.
    * Opcjonalnie użytkownik dodaje zdjęcia lub kolejne informacje.

![](http://student.agh.edu.pl/~solinski/iosr2015/Utw%c3%b3rz%20wydarzenie.jpg)

***

**III Osoba zainteresowana kupnem wyszukuje dostępne oferty.**
  1. Użytkownik wpisuje w pole tekstowe frazę, po której mają być dopasowane wyniki wyszukiwania.
  2. Opcjonalnie, użytkownik używa filtrów do zawężenia wyników wyszukiwania.

![](http://student.agh.edu.pl/~solinski/iosr2015/Wyszukaj%20ofert%c4%99.jpg)

***

**IV Osoba zainteresowana kupnem przegląda oferty i wybiera tą, którą jest zainteresowany.**
  1. Osoba zainteresowana kupnem wyszukuje dostępne oferty.
  2. Użytkownik wybiera ofertę, którą jest zainteresowany.
    * Jeśli użytkownik jest niezalogowany, system przekierowuje na stronę logowania.
      + Jeśli użytkownik nie ma konta, Użytkownik rejestruje się w systemie.
  3. Użytkownik czyta szczegóły ogłoszenia.
  4. Opcjonalnie, użytkownik zgłasza zainteresowanie ofertą, o czym system powiadamia sprzedawcę.

![](http://student.agh.edu.pl/~solinski/iosr2015/Zg%c5%82oszenie%20ch%c4%99ci%20obejrzenia%20lokalu.jpg)

***

**V Użytkownik wysyła wiadomość do sprzedającego odnośnie ogłoszenia.**
  1. Użytkownik przegląda oferty i wybiera tą, którą jest zainteresowany.
  2. Użytkownik wysyła wiadomość do sprzedającego.
  3. Opcjonalnie sprzedający odpowiada.
  4. Kroki 3 i 4 mogą być powtarzane dowolną ilość razy.

![](http://student.agh.edu.pl/~solinski/iosr2015/U%c5%bcytkownik%20wysy%c5%82a%20wiadomo%c5%9b%c4%87%20do%20sprzedaj%c4%85cego%20odno%c5%9bnie%20og%c5%82oszenia.jpg)

***

**VI Użytkownik sprzedający nieruchomość organizuje wydarzenie lub oglądanie w wyznaczonym dniu i godzinach.**
  1. Osoba zainterasowana sprzedażą domu/mieszkania wystawia za pomocą aplikacji klienckiej posiadłość na sprzedaż.
  2. Użytkownik wybiera opcję zorganizowania wydarzenia typu oglądanie domu.
  3. Użytkownik podaje dokładną datę i ramy czasowe wydarzenia.
  4. Opcjonalnie, użytkownik wybiera ilość czasu na jednego interesanta i podzielenie wydarzenia na sloty czasowe.

![](http://student.agh.edu.pl/~solinski/iosr2015/Utw%c3%b3rz%20wydarzenie.jpg)

***

**VII Użytkownik zapisuje się na oglądanie lokalu.**
  1. Użytkownik sprzedający nieruchomość organizuje wydarzenie lub oglądanie w wyznaczonym dniu i godzinach.
  2. Osoba zainteresowana kupnem przegląda oferty i wybiera tą, którą jest zainteresowany.
  3. Użytkownik zapisuje się na wolny termin.
  4. Właściciel ogłoszenia zostaje o tym poinformowany.

![](http://student.agh.edu.pl/~solinski/iosr2015/U%c5%bcytkownik%20zapisuje%20si%c4%99%20na%20ogl%c4%85danie%20lokalu.jpg)

   
##Architektura systemu

System będzie się składał z dwóch podstawowych części: Klient oraz Serwer.

**Klient**
Będzie to aplikacja desktopowa umożliwiająca, w zależności od typu zalogowanego użytkownika, przeglądanie ofert sprzedaży lub ich dodawanie oraz kontakt sprzedawcy z zainteresowanym, dodawanie i dołączanie do wydarzeń. Klient będzie się kontaktował z brokerem za pomocą wiadomości SOAP. Klasy klienta będą generowane z pliku wsdl dostarczonego wraz z serwerem. Aplikacja kliencka będzie się składała z:
- Moduł logowania
- Moduł dodawania ofert
- Moduł przeglądania ofert
- Moduł wiadomości
- Moduł wydarzeń

**Serwer**
Będzie to aplikacja zajmująca się odbieraniem dodawanych ofert od aplikacji klienckich, zapisywaniem ofert do bazy danych oraz rozsyłaniem tych ofert do wszystkich aktywnych aplikacji klienckich. Serwer będzie się składał z:
* brokera, przez który będą się kontaktować aplikacje klienckie
* bazy danych SQL w której będą zapisywane wszystkie oferty
* systemu, który będzie odpowiadał za połączenie brokera z bazą danych oraz będzie obsługiwał zapytania i komunikaty. System będzie zawierał moduły: Moduł logowania, Moduł obsługi dodawanych ofert, Moduł obsługi przeglądania ofert, Moduł wiadomości, Moduł wydarzeń

##Techniki projektowe
 Technika projektowa i użyta technologia:
 * version control - będziemy używać systemu Git, repozytorium na GitHubie
 * issue tracker - na Githubie
 * testy jednostkowe - JUnit
 * budowanie projektu - Maven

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