# HTML: poznámky na zopakovanie

Pri každom prvku nájdeš, na čo slúži, či je **párový** alebo **nepárový**, príklad a odkaz na dokumentáciu **MDN Web Docs**.

> 💡 **Ako používať MDN:** stránky sú v angličtine (použi preklad v prehliadači, ak potrebuješ). Väčšina stránok prvkov má hneď hore okno **Try it**, v ktorom môžeš kód upraviť a hneď vidíš výsledok. Nižšie nájdeš aj zoznam **atribútov** daného prvku.

---

## 0. Rýchly prehľad

| Prvok | Na čo slúži | Typ |
|---|---|---|
| `<!DOCTYPE html>` | oznamuje, že ide o HTML5 | nepárový |
| `<html>` | obalí celú stránku | párový |
| `<head>` | informácie o stránke (neviditeľné) | párový |
| `<meta>` | nastavenie stránky (diakritika, mobil) | nepárový |
| `<title>` | názov v záložke prehliadača | párový |
| `<body>` | viditeľný obsah stránky | párový |
| `<h1>` až `<h6>` | nadpisy | párový |
| `<p>` | odsek | párový |
| `<ul>` / `<ol>` / `<li>` | zoznamy | párové |
| `<img>` | obrázok | nepárový |
| `<strong>` | dôležitý text (hrubé písmo) | párový |
| `<em>` | zdôraznený text (kurzíva) | párový |
| `<a>` | odkaz | párový |



**Párový tag** má otvárací `<p>` a zatvárací `</p>` tag a obsah je medzi nimi.
**Nepárový tag** nemá zatvárací tag a nemá žiadny obsah medzi tagmi, napr. `<img>`, `<br>`, `<hr>`, `<meta>`.

**Atribút** je doplňujúca informácia v otváracom tagu v tvare `názov="hodnota"`, napr. `<a href="stranka.html">`. Tu `href` je atribút a `"stranka.html"` jeho hodnota.

---

## 1. Základná štruktúra stránky

```html
<!DOCTYPE html>
<html lang="sk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Názov mojej stránky</title>
</head>
<body>

    Tu je obsah, ktorý uvidí návštevník.

</body>
</html>
```

| Riadok | Vysvetlenie | Typ |
|---|---|---|
| `<!DOCTYPE html>` | Hovorí prehliadaču, že dokument je v HTML5. Píše sa vždy na prvý riadok. | nepárový |
| `<html lang="sk">` | Koreňový prvok. Atribút **`lang`** určuje jazyk stránky (`sk` = slovenčina). | párový |
| `<head>` | „Zákulisie" stránky. Nezobrazuje sa, obsahuje informácie o stránke. | párový |
| `<meta charset="UTF-8">` | Správne zobrazenie diakritiky (č, š, ž, ľ…). Atribút **`charset`** = znaková sada. | nepárový |
| `<meta name="viewport" …>` | Správne zobrazenie na mobile. | nepárový |
| `<title>` | Text, ktorý vidíš v záložke prehliadača. | párový |
| `<body>` | Všetko, čo návštevník **vidí** na stránke. | párový |

**Pravidlá:**
- Pre každý otvorený tag musíš nezabudnúť na zatvárací.
- Tagy sa správne **vnárajú**: čo otvoríš posledné, zatvor prvé.
  ```html
  ✅ <p>Text s <strong>dôležitým</strong> slovom</p>
  ❌ <p>Text s <strong>dôležitým</p></strong>
  ```
- Obsah vnútri iného tagu **odsadzuj** (Tab). Kód bude prehľadnejší.
- Medzery a Entery v kóde nemenia vzhľad stránky.

📖 MDN:
- [`<html>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/html) (atribút `lang`)
- [`<head>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/head)
- [`<meta>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta)
- [`<title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/title)
- [`<body>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/body)
- [`<!DOCTYPE>`](https://developer.mozilla.org/en-US/docs/Glossary/Doctype)

---

## 2. Nadpisy: `<h1>` až `<h6>`

**Typ:** párový

```html
<h1>Hlavný nadpis stránky</h1>
<h2>Podnadpis</h2>
<h3>Menší podnadpis</h3>
```

- `<h1>` je najdôležitejší (najväčší), `<h6>` najmenej dôležitý.
- Na stránke by mal byť **iba jeden `<h1>`**: hlavný názov stránky.
- Nadpisy nepoužívaj len na zväčšenie písma. Slúžia na **členenie obsahu**.
- Nepreskakuj úrovne: za `<h1>` nasleduje `<h2>`, nie rovno `<h4>`.

📖 MDN: [`<h1>`–`<h6>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/Heading_Elements)

---

## 3. Odsek: `<p>`

**Typ:** párový

```html
<p>Toto je prvý odsek.</p>
<p>Toto je druhý odsek.</p>
```

- Slúži na súvislý text. Každý odsek je samostatný `<p>`.
- Enter v kóde **nevytvorí** nový odsek. Prehliadač ho ignoruje, nový odsek vytvoríš len novým `<p>`.

📖 MDN: [`<p>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/p)

---

## 4. Zoznamy: `<ul>`, `<ol>`, `<li>`

**Typ:** všetky tri sú párové

| Prvok | Názov | Výsledok |
|---|---|---|
| `<ul>` | **u**nordered **l**ist, neusporiadaný zoznam | odrážky (bodky) |
| `<ol>` | **o**rdered **l**ist, usporiadaný zoznam | čísla 1., 2., 3. |
| `<li>` | **l**ist **i**tem, položka zoznamu | jedna položka |

```html
<ul>
    <li>Korčule</li>
    <li>Hokejka</li>
    <li>Prilba</li>
</ul>

<ol>
    <li>Prvý polčas</li>
    <li>Prestávka</li>
    <li>Druhý polčas</li>
</ol>
```

- **`<ul>`** použi, keď **na poradí nezáleží** (výstroj, nákupný zoznam).
- **`<ol>`** použi, keď **na poradí záleží** (postup, rebríček).
- `<li>` musí byť **vždy vnútri** `<ul>` alebo `<ol>`, nikdy osamote.

📖 MDN:
- [`<ul>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/ul)
- [`<ol>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/ol)
- [`<li>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/li)

---

## 5. Obrázok: `<img>`

**Typ:** nepárový (nemá zatvárací tag)

```html
<img src="images/lopta.svg" alt="Futbalová lopta" width="150">
```

| Atribút | Význam |
|---|---|
| **`src`** | *source*, zdroj. **Cesta k obrázku** (kde sa súbor nachádza). |
| **`alt`** | *alternative text*, **alternatívny text**. Zobrazí sa, ak sa obrázok nenačíta, a číta ho čítačka obrazovky nevidiacim. Opíš v ňom, čo je na obrázku. |
| `width` | šírka obrázka v pixeloch (voliteľné) |
| `height` | výška obrázka v pixeloch (voliteľné) |

> ⚠️ Atribút `alt` píš **vždy**. Je dôležitý pre prístupnosť aj pre vyhľadávače.

📖 MDN: [`<img>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img)

---

## 6. Zvýraznenie textu: `<strong>` a `<em>`

**Typ:** oba párové

```html
<p>Futbal je <strong>najpopulárnejší šport</strong> na svete.</p>
<p>Hokej je <em>rýchly tímový šport</em>.</p>
```

| Prvok | Význam | Vzhľad |
|---|---|---|
| `<strong>` | **dôležitý** text | hrubé písmo |
| `<em>` | *zdôraznený* text (emphasis) | kurzíva |

Používajú sa **v texte**, napríklad vnútri `<p>` alebo `<li>`.

📖 MDN:
- [`<strong>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/strong)
- [`<em>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/em)

---

## 7. Odkaz: `<a>`

**Typ:** párový (medzi tagmi je text, na ktorý sa dá kliknúť)

```html
<a href="https://sk.wikipedia.org/wiki/Futbal" target="_blank">Futbal na Wikipédii</a>
```

| Atribút | Význam |
|---|---|
| **`href`** | *hypertext reference*, **kam odkaz vedie** (adresa alebo cesta k súboru). |
| `target="_blank"` | otvorí odkaz **v novej karte** prehliadača |

### Aké adresy môže mať `href`

| Typ | Príklad | Kedy |
|---|---|---|
| **Externá (absolútna)** adresa | `href="https://sk.wikipedia.org"` | odkaz na inú webovú stránku |
| **Relatívna** cesta, súbor v tom istom priečinku | `href="hokej.html"` | odkaz na stránku vedľa |
| Relatívna cesta do **podpriečinka** | `href="podstranky/hokej.html"` | stránka je v priečinku nižšie |
| Relatívna cesta **o úroveň vyššie** | `href="../futbal.html"` | stránka je v nadradenom priečinku |

### Relatívne cesty (platí aj pre `src` pri obrázkoch)

Máme napríklad takúto štruktúru:

```
sport/
├── futbal.html
├── images/
│   └── lopta.svg
└── podstranky/
    └── hokej.html
```

- Z `futbal.html` na obrázok: `images/lopta.svg`
- Z `futbal.html` na hokej: `podstranky/hokej.html`
- Z `hokej.html` na futbal: `../futbal.html` (`../` znamená „vyskoč o priečinok vyššie")
- Z `hokej.html` na obrázok: `../images/lopta.svg`

📖 MDN: [`<a>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a)

---

## 8. Ďalšie prvky z cvičení

### Zalomenie riadku `<br>` (nepárový)
```html
<p>Prvý riadok<br>Druhý riadok</p>
```
Zalomí riadok bez vytvorenia nového odseku.
📖 MDN: [`<br>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/br)

### Vodorovná čiara `<hr>` (nepárový)
```html
<hr>
```
Oddelí jednu tematickú časť od druhej.
📖 MDN: [`<hr>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/hr)

### Vloženie YouTube / Spotify: `<iframe>` (párový)
```html
<iframe width="560" height="315" src="https://www.youtube.com/embed/ID_VIDEA"
        title="Video o hokeji" allowfullscreen></iframe>
```
`<iframe>` je „okno" do inej stránky. Kód (**embed code**) získaš na YouTube cez **Zdieľať → Vložiť**, na Spotify cez **tri bodky → Zdieľať → Vložiť**. Skopíruješ celý `<iframe …></iframe>` a vložíš do `<body>`.

| Atribút | Význam |
|---|---|
| `src` | adresa vkladaného obsahu |
| `width`, `height` | šírka a výška „okna" |
| `title` | popis obsahu (pre čítačky obrazovky) |
| `allowfullscreen` | povolí zobrazenie na celú obrazovku |

📖 MDN: [`<iframe>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe)

---

## ⭐ Bonus 1: Obrázok ako odkaz

Obrázok sa dá zmeniť na odkaz tak, že `<img>` vložíš **dovnútra** `<a>`:

```html
<a href="https://sk.wikipedia.org/wiki/Futbal" target="_blank">
    <img src="images/lopta.svg" alt="Futbal na Wikipédii" width="150">
</a>
```

- Kliknutím na obrázok sa otvorí odkaz.
- Atribút `alt` je tu ešte dôležitejší: mal by opisovať, **kam odkaz vedie** ("Futbal na Wikipédii"), nie len čo je na obrázku.
- Pozor na vnorenie: `<a>` je vonkajší, `<img>` je vnútri.

📖 MDN: sekcia „Link" v [`<img>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img) (hľadaj príklad s odkazom na MDN logo) a [`<a>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a)

---

## ⭐ Bonus 2: Navigácia pomocou zoznamu odkazov

Menu webu sa tradične robí ako **zoznam odkazov** v prvku `<nav>`:

```html
<nav>
    <ul>
        <li><a href="futbal.html">Futbal</a></li>
        <li><a href="podstranky/hokej.html">Hokej</a></li>
        <li><a href="podstranky/beh.html">Atletika</a></li>
    </ul>
</nav>
```

| Prvok | Úloha | Typ |
|---|---|---|
| `<nav>` | označuje, že vnútri je **navigácia** (menu) | párový |
| `<ul>` | neusporiadaný zoznam, poradie odkazov nie je dôležité | párový |
| `<li>` | jedna položka menu | párový |
| `<a href="…">` | samotný odkaz na stránku | párový |

**Postup:**
1. Otvor `<nav>` a vnútri `<ul>`.
2. Pre každú stránku vytvor jeden `<li>`.
3. Do `<li>` vlož odkaz `<a href="…">Názov</a>`.
4. **Skopíruj menu na každú podstránku.** Pozor, cesty v `href` sa môžu líšiť podľa toho, v ktorom priečinku stránka je (pozri relatívne cesty vyššie).

📖 MDN: [`<nav>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/nav)

---

## Najčastejšie chyby

| Chyba | Ako ju opraviť |
|---|---|
| Zabudnutý zatvárací tag (`</p>`) | Pri každom otvorenom tagu skontroluj, či má zatvárací |
| Zle vnorené tagy | Čo otvoríš posledné, zatvor prvé |
| Obrázok sa nezobrazí | Skontroluj `src`: názov súboru, priečinok, `../` |
| Odkaz nefunguje | Skontroluj `href`: preklep v názve súboru, chýbajúce `../` |
| Diakritika vyzerá divne (`Ä›`) | Chýba `<meta charset="UTF-8">` v `<head>` |
| `<li>` bez `<ul>` alebo `<ol>` | `<li>` patrí vždy do zoznamu |
| Chýba `alt` pri obrázku | Doplň popis obrázka |
| Viac `<h1>` na stránke | Použi jeden `<h1>`, ďalšie nadpisy daj ako `<h2>` |

---

## Kde hľadať ďalej

- 📚 [MDN: Zoznam všetkých HTML prvkov](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- 📚 [MDN: Úvod do HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
