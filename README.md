# v-cancrosa.github.io — bramka

Główny adres uniwersum V Cancrosa. Sam nic nie pokazuje: po chwili prowadzi do postaci (wejście główne).

- `index.html` — znak „jeden ponad nimi” i przejście do **V_Cancrosa-One-and-Fursonas**.
- `404.html` — poprawia wielkość liter w nazwie strony, resztę odsyła do postaci.

| Adres | Repo |
|---|---|
| `/V_Cancrosa-One-and-Fursonas/` | postacie — The One Above Them |
| `/V_Cancrosa_Entertainment/` | kanały — YouTube, Twitch, TikTok… |
| `studio.vulpescancrosa.workers.dev` | studio — na Cloudflare, za zamkiem (Access); repo prywatne |

Własna domena: plik `CNAME` w **tym** repo + rekordy DNS. Wtedy wszystkie strony działają pod domeną, np. `domena.pl/V_Cancrosa_Entertainment/`.

## Ochrona przed scrapingiem (dla całej domeny)

Ten plik `robots.txt` i `.well-known/` leżą w korzeniu domeny, więc działają dla **wszystkich** stron pod
`v-cancrosa.github.io` — postaci, kanałów i CodePenFolders. Pełnej blokady na GitHub Pages nie ma (każdy plik da się
pobrać z sieci), ale każda warstwa odsiewa inny rodzaj gościa:

| Kto | Co go zatrzymuje |
|---|---|
| boty AI (GPTBot, ClaudeBot, CCBot, Google-Extended, Bytespider, Meta…) | `robots.txt` — zakaz wstępu na całą domenę; w każdej stronie `<meta name="robots" content="noai, noimageai">` |
| zbieracze danych w UE | zastrzeżenie TDM (art. 4 ust. 3 dyrektywy 2019/790): `.well-known/tdmrep.json` + `<meta name="tdm-reservation" content="1">` |
| programy do kopiowania całej strony (HTTrack, wget…) | `robots.txt` — domyślnie go słuchają |
| wyszukiwarka obrazów Google | `robots.txt` — art nie trafia do Google Grafika (zwykłe wyniki zostają) |
| boty, które **łamią** `robots.txt` | `archiwum/` — labirynt (poniżej) |
| ludzie z prawym klikiem, druk, kopiowanie | `uni/guard.js` w repo postaci — odpowiada postać, u której próbują |

### `archiwum/` — labirynt

Każda strona ma niewidoczny link do `/archiwum/` (dla ludzi i czytników ekranu ukryty, w `robots.txt` zakazany).
Wchodzi tam tylko bot, który zakaz zignorował — i dostaje 48 stron „szkiców HD bez znaku wodnego”:
bełkot ułożony łańcuchem Markowa ze słów postaci (bez nicków i nazw prawdziwych artystów), linki
z losowymi `?k=…` (setki „różnych” adresów do przejścia) i obrazki, które są wabikami
`archiwum/plik/<postać>.webp` — „TO NIE JEST ART”, z kwestią postaci. Ten sam wabik dostaje
przeglądarka sterowana automatem (Selenium, Puppeteer, Playwright) zamiast prawdziwego artu.

Na górze każdej strony labiryntu jest notka dla ludzi z linkiem z powrotem. Strony mają `noindex`, bez licznika odwiedzin.
Generator (`labirynt.py`) leży w prywatnym repo studia, w `narzedzia/`.
