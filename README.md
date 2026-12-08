# Kafelki

Gra: spadające kafelki do klikania, bez dźwięku. Jeden plik `index.html`, działa w pionie i w poziomie.

## Na ekran główny iPhone'a
1. Opublikuj repo jako stronę (GitHub Pages: Settings → Pages → branch `main`, folder `/`) albo wgraj do Cloudflare Pages.
2. Otwórz adres w Safari → Udostępnij → „Do ekranu początkowego".

## Pokaz zdjęć
W menu gry przycisk „Pokaz zdjęć". Tworzysz playlisty: wgrywasz zdjęcia z telefonu, układasz kolejność, ustawiasz czas jednego zdjęcia (1–60 s), zapętlanie i losową kolejność, dopasowanie (całe zdjęcie albo wypełnienie ekranu). Playlisty zapisują się w przeglądarce (IndexedDB) i działają offline. Sterowanie w odtwarzaczu: dotknięcie pokazuje przyciski, przesunięcie palcem lub strzałki zmieniają zdjęcie, spacja to pauza, Esc zamyka.

## Limit scrollowania
W menu gry przycisk „Limit scrollowania” (`limit.html`). Ustawiasz dzienny limit ekranów i rolek oraz wybierasz strony (Instagram, Facebook, X i inne), a strona generuje skrypt: do aplikacji Userscripts (działa automatycznie w Safari) albo kod zakładki. Skrypt liczy przewinięcia w dół, pokazuje licznik i po limicie zasłania stronę oraz blokuje scrollowanie do północy. Działa tylko w wersjach stron w Safari, nie w natywnych aplikacjach.
