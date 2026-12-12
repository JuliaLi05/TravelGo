# TravelGo
TravelGo to statyczna strona internetowa biura podróży, stworzona przy użyciu HTML, CSS oraz biblioteki Bootstrap.

Celem projektu jest stworzenie estetycznej, intuicyjnej i responsywnej witryny prezentującej przykładową ofertę biura podróży. Strona została zaprojektowana z myślą o przejrzystej nawigacji, spójnej kolorystyce oraz dostosowaniu wyglądu do różnych rozmiarów ekranów.

## Struktura strony
Witryna składa się ze strony głównej oraz trzech podstron:
- **Strona główna (glowna.html)** – przedstawia biuro podróży TravelGo, zawiera baner powitalny, popularne kierunki wycieczek oraz krótki opis działalności.
- **Wycieczki (wycieczki.html)** – prezentuje przykładowe kierunki podróży w formie kart ze zdjęciami, opisami i przyciskami odnoszącymi do sekcji kontaktu (Zapytaj o wycieczkę).
- **O nas (o-nas.html)** – zawiera informacje o biurze podróży, jego wartościach oraz sekcję najczęściej zadawanych pytań (FAQ).
- **Kontakt (kontakt.html)** – zawiera formularz kontaktowy umożliwiający przygotowanie wiadomości e-mail.

Ponadto załączono mockup strony (travelgo-mockup.html), który ilustruje jej graficzny wygląd.

## Wykorzystane technologie
- **HTML5** – struktura i zawartość strony.
- **CSS3** – wygląd, układ oraz efekty wizualne.
- **Bootstrap** – gotowe komponenty i wsparcie responsywności.

## Elementy graficzne
**Logo:** Logo TravelGo zostało wykonane z wykorzystaniem znaku Unicode przedstawiającego samolot (✈ - U+2708) oraz tekstowej nazwy biura podróży. Jego wygląd dostosowano za pomocą CSS:

```css
.logo {
    color: var(--turkus);
    font-size: 1.6rem;
    font-weight: 800;
}
```
**Wykorzystane zdjęcia:**
- **Strona główna** – https://images.unsplash.com/photo-1507525428034-b723cf961d3e
- **Grecja** –  https://images.unsplash.com/photo-1613395877344-13d4a8e0d49e
- **Włochy** – https://images.unsplash.com/photo-1616234643798-12dc87da67b4
- **Egzotyka** – https://images.unsplash.com/photo-1514282401047-d79a71a590e8
  
## Responsywność
Strona została zaprojektowana z uwzględnieniem podejścia mobile-first. Za pomocą CSS Grid, Flexbox oraz reguł @media układ strony dostosowuje się do różnych rozmiarów ekranów.
Przykładowo karty wycieczek są wyświetlane w jednej kolumnie na telefonach, w dwóch kolumnach na tabletach, a w trzech kolumnach na większych ekranach. Dodatkowo zastosowano elastyczne rozmiary elementów oraz odpowiednie odstępy, aby zapewnić czytelność strony.

## Dostępność
W projekcie uwzględniono podstawowe zasady dostępności stron internetowych:
 - semantyczną strukturę HTML5
 - odpowiednią hierarchię nagłówków
 - atrybuty alt dla zdjęć
 - etykiety (label) przypisane do pól formularza
 - widoczne wyróżnienie elementów podczas nawigacji klawiaturą (:focus-visible)
 - kontrastową kolorystykę
 - obsługę preferencji ograniczenia animacji za pomocą prefers-reduced-motion

## Elementy interaktywne
### FAQ – najczęściej zadawane pytania
Na podstronie O nas znajduje się sekcja FAQ (Frequently Asked Questions), zawierająca najczęściej zadawane pytania i odpowiedzi dotyczące biura podróży.
Sekcja została wykonana z wykorzystaniem elementów HTML5:
- `<details>` – umożliwia rozwijanie i zwijanie odpowiedzi.
- `<summary>` – wyświetla treść pytania, którego kliknięcie powoduje rozwinięcie odpowiedzi.
- 
Wygląd sekcji został dostosowany za pomocą CSS. Zastosowano m.in. selektor `.faq[open]`, który zmienia wygląd rozwiniętego elementu.
### Formularz kontaktowy 
Na podstronie Kontakt znajduje się formularz kontaktowy zawierający cztery pola:
- **Imię i nazwisko** – pole tekstowe (input type="text"); pole powinno zawierać od 3 do 100 znaków
- **Adres e-mail** – pole z podstawową walidacją poprawności adresu (input type="email"), która sprawdza, czy wpisany adres ma prawidłowy format (np. nazwa@example.com); w przypadku niepoprawnego formatu przeglądarka wyświetla komunikat i blokuje zatwierdzenie formularza; wprowadzono ograniczenie do max 150 znaków
- **Temat wiadomości** – pole tekstowe (input type="text"); pole powinno zawierać od 5 do 120 znaków
- **Wiadomość** – wielowierszowe pole tekstowe (textarea); pole powinno zawierać od 10 do 1400 znaków

Do stylizacji formularza wykorzystano klasy Bootstrapa form-control i form-label. Pola formularza zostały rozmieszczone w responsywnym układzie – na większych ekranach imię i nazwisko oraz adres e-mail znajdują się obok siebie, natomiast na urządzeniach mobilnych są wyświetlane jedno pod drugim.
#### Walidacja formularza
Zastosowano następujące atrybuty:
- required – oznacza pole jako obowiązkowe.
- type="email" – sprawdza podstawową poprawność formatu adresu e-mail.
- minlength – określa minimalną liczbę znaków.
- maxlength – określa maksymalną liczbę znaków.

Wszystkie wymagane pola zostały oznaczone gwiazdką (*). Pod polami umieszczono również wskazówki informujące użytkownika o wymaganej długości tekstu.
Dodatkowo zastosowano atrybut aria-describedby, który łączy pola formularza z ich opisami, zwiększając dostępność dla osób korzystających z czytników ekranu.
Podczas nawigacji klawiaturą aktywne elementy są wyróżniane za pomocą pseudoklasy CSS :focus-visible.
#### Rozszerzane pole wiadomości
Pole Wiadomość zostało utworzone za pomocą elementu HTML <textarea>, który umożliwia wpisywanie dłuższego tekstu w wielu wierszach.
W przeciwieństwie do standardowego pola <input>, element <textarea> może być ręcznie rozszerzany przez użytkownika, jeśli pozwalają na to ustawienia przeglądarki i CSS. Dzięki temu można dostosować jego wysokość do długości wpisywanej wiadomości.
Zastosowanie tego elementu poprawia wygodę korzystania z formularza i pozwala na czytelne wprowadzanie dłuższych zapytań dotyczących wycieczek.
#### Działanie formularza
Formularz wykorzystuje mechanizm mailto:, który umożliwia otwarcie domyślnej aplikacji pocztowej użytkownika z przygotowaną wiadomością.
Wiadomość nie jest wysyłana automatycznie – użytkownik musi samodzielnie zatwierdzić jej wysłanie w programie pocztowym. Działanie formularza zależy od konfiguracji poczty na urządzeniu.
W formularzu zastosowano również atrybut required, który wymaga uzupełnienia wskazanych pól przed próbą wysłania formularza.
