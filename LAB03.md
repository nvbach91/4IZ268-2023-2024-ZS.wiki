# Tvorba webových stránek
- https://4iz268.github.io/cviceni/

## Nastavení lokálního serveru pro usnadnění vývoje
- Instalace pluginů ve VS Code:

![image](https://user-images.githubusercontent.com/20724910/65823070-9e70d800-e24f-11e9-9f8d-8c1c0f39788e.png)

- **Live Server** - VS Code Plugin, automatické znovunačtení stránky po jakékoliv změně ve zdrojovém souboru - **už nemusíte mačkat Refresh**
  - Ve VS Code si nainstalujte tento plugin
  - Použití:
    - pravý klik na editor a vybrat `Open with Live Server`
    - tím se spustí lokální server a otevře se vám prohlížeč na adrese http://localhost:5500/...
    - první část URL cesty představuje kořenový adresář ve VS Code
    - pro zastavení serveru vyberte `Stop Live Server`

## Automatické formátování zdrojového kódu HTML ve VS Code
- `Alt + Shift + F` nebo pravý klik + vybrat `Format Document`

## Automatická kontrola chyb při psaní HTML on-the-fly
- [Návod](https://github.com/nvbach91/4IZ268-2023-2024-ZS/wiki/P-Automatick%C3%A1-kontrola-chyb-p%C5%99i-psan%C3%AD-HTML-ve-VS-Code)

## Metadata
- data o datech, data popisující o čem je stránka
- nebudou nijak zobrazeny na stránce
- typy metadat: autor, klíčová slova, popis, verze, ...
- do tagu `<head>` napíšeme tag `<meta>` 
- atributy: 
  - `name` - "description", "keywords"
  - `content` - hodnota 

```html
<meta name="keywords" content="school, web development, programming">
<meta name="author" content="Nguyen Viet Bach">
<meta name="description" content="This page is about something awesome!">
```

## Optimalizace obrázků
- zmenšování rozměru - např. je nesmyslné používat obrázek 4000x5000 na obrazovce 1366x786
- pokud má obrázek velké rozměry, v image editoru (Malování) ho zmenšete na max. 1920x1080 a poté ho optimalizujte v kompresoru (bezeztrátová komprese):
  - https://compressjpeg.com
  - https://compresspng.com

## HTML entity
- pro psaní speciálních znaků (a rezervovaných znaků) v HTML dokumentu
```
&nbsp;    no-break-space  mezera
&gt;      greater than    >
&lt;      less than       <
&quot;    quote           "
&apos;    apostrof        '
&amp;     ampersand       &
&cent;    cent            ¢
&pound;   libra           £
&yen;     japonský Yen    ¥
&copy;    copyright       ©
&reg;     registered      ®
...
```

## Atributy `id` a `class`
- `id` - unikátní identifikátor elementu
- `class` - název třídy elementu - pro hromadný výběr elementů v CSS
- používejte smysluplné anglické pojmy, tj. ne `id="x-1"`, `id="x-2"`
- oddělit slova pomocí pomlčky, např. `id="remote-control"`, `class="sale-item"`
- hodnota atributu `id` je unikátní v rámci dokumentu - nesmí se opakovat na více místech
- hodnota atributu `class` se může opakovat
```html
<article class="article" id="article-01">
  <h2 class="article-heading">Lorem ipsum...</p>
  <p class="article-paragraph">Lorem ipsum...</p>
  <p class="article-paragraph">emmet lori...</p>
  <p class="article-paragraph">dolor sit amet...</p>
</article>
```

## Navigační odkaz v rámci stránky
```html
<h2 id="chapter-01">Chapter 01</h2>

...

<a href="#chapter-01">Jump to Chapter 01</a>
```

## E-mailový odkaz
```html
<!-- otevře defaultní mailbox ve Vašem OS a založí nový e-mail určený uvedenému přijemcovi -->
<a href="mailto:nguv03@vse.cz">Email me!</a>

<!-- přihodíme ještě předmět e-mailu -->
<a href="mailto:nguv03@vse.cz?subject=Hello%20Jim">Email me!</a>

<!-- přihodíme i tělo zprávy -->
<a href="mailto:nguv03@vse.cz?subject=Hello%20Jim&body=Greetings">Email me!</a>
```

## Typy stránek podle obsahu
- každý web by měl mít domovskou stránku, který leží v kořenu webu
- typy stránek v případě firemního webu jsou např.:
  - o nás
  - produkty/služby
  - kontakty
  - kariéra
  - ochrana osobních údajů
  - obchodní podmínky
  - sponzoři

## Domácí úkol
- Vytvořte 3 stránky, které představují obsah knihy, která má 3 kapitoly.
  - Textový obsah stránky musí dávat smysl (nepoužívejte lorem ipsum)
  - Na každé stránce (kapitole) umístěte navigační odkazy do kapitol 1, 2 a 3
  - Každá kapitola musí mít alespoň 3 podkapitoly
  - Každá stránka bude tedy obsahovat 3 úrovně nadpisů: 1 (název knihy), 1.1 (kapitola), 1.1.1 (podkapitola)
  - Používejte vhodné tagy pro název knihy, kapitol a podkapitol
  - Každá kapitola musí mít vlastní Obsah (Table of content) s klikatelnými odkazy na jednotlivé podkapitoly
  - Přidejte Odkaz "zpět na obsah" v každém nadpisu podkapitoly a na konci každé podkapitoly
  - Každá stránka musí obsahovat minimálně 1 tabulku s min. 5 sl. a 10 ř., každá tabulka musí mít vlastní popisek
  - Každá stránka musí obsahovat minimálně 1 obrázek s popiskem
  - Každá stránka musí obsahovat minimálně 1 seznam (kromě ToC)
  - Každá stránka musí obsahovat nějaké HTML entity pro zobrazení speciálních znaků
  - Podkapitoly ukončete horizontální čárou
  - V kódu používejte vhodné sémantické tagy
  - Stránky nesmí obsahovat žádný CSS
  - Nesnažte se měnit vzhled stránky ani vzhled textu (kromě pomocí k tomu určených tagů jako `strong`, `em`)
  - Průběžně si kontrolujte validitu kódu a formátujte kód
  - Na konci každé stránky přidejte odkaz na HTML validátor pro validaci dané stránky

### Termín odevzdání
- Příští Čt 23:59:59

### Způsob odevzdání
- Stránky zveřejňujte na serveru eso pod odkazy
  - https://eso.vse.cz/~xname/cv03/book/chapter1/
  - https://eso.vse.cz/~xname/cv03/book/chapter2/
  - https://eso.vse.cz/~xname/cv03/book/chapter3/
- Odkazy vypište do https://github.com/nvbach91/4IZ268-2023-2024-ZS/issues/
