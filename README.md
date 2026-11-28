# Intranet Bickhardt Bau – instrukcja wdrożenia (ok. 30 minut, 0 zł)

Zawartość paczki:
- `index.html` – cała strona (nic nie trzeba budować),
- `data/articles.json`, `data/alerts.json`, `data/kio.json` – treści (artykuły, alerty prawne, wyroki KIO),
- `.pages.yml` – konfiguracja panelu do edycji (Pages CMS),
- `robots.txt` – prosi wyszukiwarki, by nie indeksowały strony.

## 1. GitHub (magazyn plików)
1. Załóż konto na github.com i utwórz **prywatne** repozytorium, np. `intranet-bickhardt`.
2. Wybierz „Add file → Upload files” i wgraj WSZYSTKO z tej paczki (także folder `data` i plik `.pages.yml`). Zatwierdź („Commit”).

## 2. Hosting: Cloudflare Pages (darmowy adres `nazwa.pages.dev`)
1. Załóż konto na cloudflare.com → „Workers & Pages” → „Create” → „Pages” → „Connect to Git” i wskaż repozytorium.
2. Framework: „None”. Build command: puste. Output directory: puste lub `/`. Kliknij „Save and Deploy”.
3. Po minucie strona działa pod adresem `https://nazwa.pages.dev`.

## 3. Dostęp tylko dla wybranych (Cloudflare Access, darmowo do 50 osób)
1. W Cloudflare otwórz „Zero Trust” (przy pierwszym wejściu wybierz plan Free).
2. „Access → Applications → Add an application → Self-hosted”.
3. Destination: Subdomain `*`, Domain `nazwa.pages.dev` (gwiazdka obejmuje też adresy podglądu).
4. Policy: Action „Allow”, Include → „Emails” (lista adresów pracowników) albo „Emails ending in” `@bickhardt.pl`.
5. Sprawdź w Zero Trust → Settings → Authentication, że „One-time PIN” jest włączony.
6. Otwórz stronę w oknie incognito: powinna poprosić o e-mail i kod (kod bywa w spamie).

Powyżej 50 osób Cloudflare pobiera opłatę – sprawdź aktualny cennik.

## 4. Ty jako administrator (edycja w przeglądarce)
1. Wejdź na https://app.pagescms.org i zaloguj się kontem GitHub, zainstaluj aplikację dla swojego repozytorium.
2. Zobaczysz zakładki: Alerty prawne, Artykuły, Wyroki KIO. Dodajesz/edytujesz/usuwasz wpisy w formularzu.
3. Zapis = zmiana w GitHub = Cloudflare sam odświeża stronę po ok. 1 minucie.
4. Dodatkowych moderatorów zapraszasz do repozytorium na GitHubie (Settings → Collaborators).

## 5. Edycja z pomocą Claude
- W czacie: poproś o nowy alert lub artykuł, a Claude przygotuje gotową treść albo zaktualizowany plik `data/*.json`. Wklej ją w Pages CMS albo wgraj plik na GitHub („Add file → Upload files”, nadpisze stary).
- Claude Code (opcjonalnie): po podłączeniu repozytorium może sam wprowadzać zmiany w plikach `data/`.

## Zasady przy edycji
- Pole `id` – krótkie, bez spacji i polskich znaków; nie zmieniaj go po publikacji (linki).
- Link w alercie musi zaczynać się od `https://`.
- Poziom alertu: `pilne` (czerwony), `wazne` (żółty), `info` (ciemny). Dział artykułu: `zamowienia-publiczne`, `prawo-budowlane`, `drogi`, `zmiany` albo `statystyki`.
- Artykuł o statystykach (`id: rekord`) ma wykresy wpisane w kodzie strony – edytujesz tylko jego tekst.
- Własna domena (np. intranet.twojafirma.pl): Cloudflare Pages → Custom domains; wymaga dostępu do DNS domeny.
