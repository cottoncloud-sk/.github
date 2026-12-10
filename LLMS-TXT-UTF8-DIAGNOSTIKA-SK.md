# Diagnostika pokazenej diakritiky v `llms.txt`

Ak v Chrome vidíte `WordPress vĂ˝voj`, overte zvlášť bajty súboru, hlavičku verejnej odpovede a kartu, na ktorej sa chyba prejavila. Pri oprave CottonCloud 4. decembra 2026 sa všetky tri kontroly ukázali ako potrebné.

## 1. Skontrolujte odpoveď pre verejnú adresu

Spustite požiadavku GET. Nahraďte adresu vlastnou, prípadne si overte referenčnú odpoveď CottonCloud.

```sh
curl -fsS --compressed -D - -o /dev/null https://cottoncloud.sk/llms.txt
```

Hľadajte HTTP 200 a `Content-Type: text/plain; charset=utf-8`. Ak vidíte presmerovanie, skontrolujte aj cieľovú adresu. Pri CottonCloud mal pôvodný GET stav 200 a hlavičku `text/plain` bez kódovania. Chrome následne na dotknutých kartách zobrazoval slovenčinu chybne.

## 2. Overte prvý riadok priamo z bajtov

```sh
python3 - <<'PY'
from urllib.request import Request, urlopen

url = "https://cottoncloud.sk/llms.txt"
request = Request(url, headers={"User-Agent": "Mozilla/5.0"})
with urlopen(request, timeout=15) as response:
    print("Adresa:", response.geturl())
    print("Typ:", response.headers.get("Content-Type"))
    heading = response.read().decode("utf-8").splitlines()[0]
    print("Nadpis:", heading)
PY
```

Úspešné dekódovanie ešte nepreukazuje, že text má správnu diakritiku. Skontrolujte známe slovo alebo celý očakávaný nadpis. Ak príkaz ukáže správny nadpis a HTTP hlavička kódovanie vynecháva, opravte obsluhu verejnej adresy. Statický súbor môže vybavovať webový server ešte predtým, ako požiadavku dostane WordPress. Pri CottonCloud vracal pôvodný súbor správne bajty a hlavičku bez kódovania. Po oprave ostal verejný text bajtovo rovnaký a odpoveď dostala explicitné UTF‑8.

## 3. Použite aj pôvodnú kartu

Otvorte presnú verejnú adresu v prehliadači a skontrolujte rovnaký nadpis. Ak nová odpoveď z terminálu prešla a stará karta ešte ukazuje chybu, použite obnovenie mimo cache. Na macOS je to v Chrome **⌘⇧R**, na Windows a Linuxe **Ctrl+Shift+R**. Pri CottonCloud tento krok opravil zobrazenie oboch otvorených kariet. Preskúšajte aj návrat na pôvodnú kartu. Ak je text stále chybný, v paneli Network porovnajte skutočnú cieľovú URL a hlavičku `Content-Type` s výstupom terminálu.

[Referenčný súbor CottonCloud](https://cottoncloud.sk/llms.txt) · [HTTP špecifikácia pre Content-Type](https://www.rfc-editor.org/rfc/rfc9110.html#name-content-type) · [Klávesové skratky Chrome](https://support.google.com/chrome/answer/157179)

Pripravil CottonCloud s pomocou AI na základe pozorovaní z produkčnej opravy a kontroly v Chrome.
