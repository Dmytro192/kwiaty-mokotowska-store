# Kwiaty na Mokotowskiej — Sklep internetowy (Landing & Cart)

[PL](#pl) | [EN](#en)

---

## PL

Responsywna strona typu storefront / katalog na jednej stronie (`index.html`) dla lokalnej pracowni i sklepu z kwiatami w Warszawie (**ul. Mokotowska 49**).

### Funkcjonalności
* **Katalog z filtrami i wyszukiwarką:** filtrowanie po kategoriach (*Bukiety cięte*, *Rośliny doniczkowe*, *Kompozycje w szkle i pudełkach*), okazjach (*Na urodziny*, *Na prezent*, *Do domu*), szybkie wyszukiwanie po nazwie i składzie oraz sortowanie po cenie.
* **Warianty produktów i interaktywna karta:** wybór rozmiaru, liczby łodyg, doniczki lub zestawu z wazonem z natychmiastowym przeliczeniem ceny oraz zmianą ilości (`- / +`) bezpośrednio na karcie produktu.
* **Wysuwany koszyk (Cart Drawer):** podgląd pozycji, zmiana ilości, usuwanie, bilecik z życzeniami, przełącznik *Dostawa w Warszawie* (+25 zł, gratis od 250 zł) / *Odbiór osobisty* (0 zł) oraz automatyczne wyliczanie brakującej kwoty do darmowej dostawy.
* **Formularz zamówienia:** walidacja danych, wybór daty i przedziału godzinowego, warunkowe pole adresu dostawy, zgoda RODO, honeypot oraz obsługa **Web3Forms** (z trybem demonstracyjnym zapisującym ostatnie zamówienie w `localStorage` pod kluczem `kwiatyMokotowska:lastOrder`).
* **Dostępność i SEO:** semantyczny HTML5, metadane Open Graph, dane strukturalne JSON-LD (`Florist`), obsługa klawiatury (`Esc`, pułapka fokusu w koszyku, `:focus-visible`) oraz poszanowanie `prefers-reduced-motion`.

### Uruchomienie i konfiguracja
1. Otwórz `index.html` w przeglądarce lub opublikuj repozytorium na **GitHub Pages** / **Vercel**.
2. Aby włączyć wysyłkę zamówień na e-mail przez Web3Forms, podmień `YOUR_ACCESS_KEY` w stałej `ACCESS_KEY` wewnątrz `<script>`.

---

## EN

Single-file responsive flower shop storefront and catalog (`index.html`) for a local florist shop in Warsaw (**ul. Mokotowska 49**).

### Key Features
* **Filterable & Searchable Catalog:** filter by category (*Cut Bouquets*, *Potted Plants*, *Glass & Box Arrangements*), occasion (*Birthday*, *Gift*, *Home*), instant search by name or composition, and price sorting.
* **Product Variants & Live Controls:** choose bouquet size, stem count, pot size, or vase bundle with live price updates and inline `- / +` quantity controls once added.
* **Slide-over Cart Drawer:** item management, complimentary gift note, *Warsaw Delivery* (+25 PLN, free from 250 PLN) vs. *Store Pickup* (0 PLN), and remaining amount indicator for free delivery.
* **Order Checkout Flow:** field validation, delivery date and time slot selection, conditional delivery address field, GDPR consent checkbox, honeypot field, and **Web3Forms** integration (with a local demo fallback storing the last order in `localStorage` under `kwiatyMokotowska:lastOrder`).
* **Accessibility & SEO:** semantic HTML5, Open Graph tags, JSON-LD (`Florist`) structured data, keyboard navigation (`Esc`, focus trap in drawer, `:focus-visible`), and `prefers-reduced-motion` support.

### Setup
1. Open `index.html` in a browser or deploy to **GitHub Pages** / **Vercel**.
2. Replace `YOUR_ACCESS_KEY` in the `ACCESS_KEY` constant inside `<script>` to connect live submissions via Web3Forms.
