# Základy tvorby webových stránek
Jak psát webové stránky pomocí HTML5

## Nastavení lokálního serveru pro usnadnění vývoje
- Instalace pluginů ve VSCode:

![image](https://user-images.githubusercontent.com/20724910/65823070-9e70d800-e24f-11e9-9f8d-8c1c0f39788e.png)

- **Live Server** - VSCode Plugin, automatické znovunačtení stránky po jakékoliv změně ve zdrojovém souboru - **už nemusíte mačkat Refresh**
  - Ve VSCode si nainstalujte tento plugin
  - Použití:
    - pravý klik na editor a vybrat `Open with Live Server`
    - tím se spustí lokální server a otevře se vám prohlížeč na adrese http://localhost:5500/...
    - první část URL cesty představuje kořenový adresář ve VSCode
    - pro zastavení serveru vyberte `Stop Live Server`

## Automatické formátování zdrojáku HTML ve VSCode
- `Alt + Shift + F` nebo pravý klik + vybrat `Format Document`

## Automatická kontrola chyb při psaní HTML on-the-fly
- https://github.com/nvbach91/4IZ268-2023-2024-ZS/wiki/Automatick%C3%A1-kontrola-chyb-p%C5%99i-psan%C3%AD-HTML-ve-VSCode


## Struktura webu
- stromová struktura

![img](https://www.exordo.com/blog/wp-content/uploads/2015/03/Structure.png)

- https://eso.vse.cz/~xname/
- https://eso.vse.cz/~xname/submission/
- https://eso.vse.cz/~xname/registration/
- https://eso.vse.cz/~xname/programme/speakers/
- https://eso.vse.cz/~xname/programme/schedule/
- https://eso.vse.cz/~xname/about/why-attend/
- https://eso.vse.cz/~xname/about/committee/
- https://eso.vse.cz/~xname/about/past-events/
- https://eso.vse.cz/~xname/about/sponsors/
- ...

## Typy stránek podle obsahu
- každý web by měl mít domovskou stránku, který leží v kořenu webu
- v případě firemního webu např.:
  - o nás
  - produkty/služby
  - kontakty
  - kariéra
  - ochrana osobních údajů
  - obchodní podmínky
  - sponzoři

## Navigace v souborovém systému vs. navigace ve stromové struktuře webu
- Relativní cesty vs. absolutní cesty
- v obou případech jde o stromovou strukturu 
- je potřeba dbát na kontext, tj. to že vám funguje lokálně neznamená, že bude fungovat i na serveru
- proto je nejbezpečnější používat relativní odkazy - tím zajistíme funkčnost webu na jakémkoliv serveru
- tvorba cest k souborům a složkám
  - `.` znamená aktuální adresář
  - `..` znamená adresář nad aktuálním adresářem
  - např. `'./events/upcoming'`, `'../../about/'`, `'./img/pikachu.jpg'`
- nechť máme následující strukturu složek, napište následující odkazy **bez použití kořenové složky**
  - odkaz ze stránky `contact` na stránku `events`
  - odkaz ze stránky `team` na stránku `past events`
  - odkaz ze stránky `news` na stránku `2020`
  - odkaz ze stránky `news` na stránku `2020/09`
  - odkaz ze stránky `upcoming` na stránku `about`
  - odkaz ze stránky `leadership` na stránku `team`
  - odkaz ze stránky `board` na stránku `upcoming`
  - odkaz ze stránky `about` na soubor `styles.css`
  - odkaz ze stránky `about` na soubor `pikachu.jpg`
  - odkaz ze stránky `past-events` na soubor `styles.css`
  - odkaz ze stránky `past-events` na soubor `bulbasaur.jpg`
  - odkaz ze stránky `leadership` na soubor `styles.css`
  - odkaz ze stránky `leadership` na soubor `squirtle.jpg`
  - odkaz ze stránky `board` na soubor `styles.css`
  - odkaz ze stránky `board` na soubor `charmander.jpg`
- jaká je výhoda a nevýhoda relativních cest?
- jaká je výhoda a nevýhoda absolutních cest?
- kde se aktuálně nacházím, pokud je následující cesta validní?
  - `'./events/upcoming'`
  - `'../../about/'`
  - `'./img/pikachu.jpg'`
  - `'../2020/01.jpg'`
  - `'/about/team/leadership/'`
```
cv03
│   index.html
├───about
│   │   index.html
│   └───team
│       │   index.html
│       └───leadership
│           │   index.html
│           └───board
│                   index.html
├───assets
│   ├───css
│   │       styles.css
│   ├───img
│   │       pikachu.jpg
│   │       squirtle.jpg
│   │       charmander.jpg
│   │       bulbasaur.jpg
│   └───js
│           scripts.js
├───contact
│       index.html
├───events
│   │   index.html
│   ├───past
│   │       index.html
│   └───upcoming
│           index.html
├───news
│   │   index.html
│   └───2020
│       │   index.html
│       ├───01
│       │       index.html
│       ├───02
│       │       index.html
│       ├───03
│       │       index.html
│       ├───04
│       │       index.html
│       ├───05
│       │       index.html
│       ├───06
│       │       index.html
│       ├───07
│       │       index.html
│       ├───08
│       │       index.html
│       └───09
│               index.html
└───team
        index.html
```

## Struktura webu
![image](https://user-images.githubusercontent.com/20724910/66257347-3747ac00-e798-11e9-9860-736390a8f4de.png)


## Další HTML5 tagy
- https://github.com/4iz268/cviceni/tree/master/02-html-pokracovani/

## Metadata
- data o datech, data popisující o čem je stránka
- nebudou nijak zobrazeny na stránce
- typy metadat: autor, klíčová slova, popis, verze
- do tagu `<head>` napíšeme tag `<meta>` 
- atributy: 
  - `name` - "description", "keywords"
  - `content` - hodnota 

```html
<meta name="keywords" content="school, web development, programming">
<meta name="author" content="Nguyen Viet Bach">
<meta name="description" content="This page is about something awesome!">
```

## Obrázky a jejich optimalizace
- zmenšování rozměru - např. je nesmyslné používat obrázek 4000x5000 px na obrazovce 1366x786 px
- pokud má obrázek velké rozměry, v image editoru (Malování) ho zmenšete na max. 1920px x 1080px a poté ho optimalizujte v kompresoru (bezeztrátová komprese):
  - https://compressjpeg.com
  - https://compresspng.com

## HTML entity
- pro psaní speciálních znaků v dokumentu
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

## Atribut `id` a `class`
- konvence
  - používat smysluplné anglické pojmy, tj. ne `id="x-1"`, `id="x-2"`
  - oddělit slova pomocí pomlčky, např. `id="remote-control"`, `class="sale-item"`, pro atribut `name` použít camelCase, např. `name="justAnotherAttribute"`
- hodnota atributu `id` je unikátní v rámci dokumentu - nesmí se opakovat na více místech
- hodnota atributu `class` lze opakovat - určuje název pro referenci v CSS
```html
<article id="article-01">
  <h2 class="article-heading">Lorem ipsum...</p>
  <p class="article-paragraph">Lorem ipsum...</p>
  <p class="article-paragraph">emmet lori...</p>
  <p class="article-paragraph">dolor sit amet...</p>
</article>
```

## Navigační odkaz v rámci stránky
```html
<h2 id="chapter-01">Kapitola 1</h2>

...

<a href="#chapter-01">Go to Chapter 1</a>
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

## Domácí úkol
- Úkoly z předchozího cvičení opravte podle zjištěných chyb (seznam chyb nahoře) a nechte zvalidovat pomocí VSCode Pluginu a validátoru 
  - Návod [zde](https://github.com/nvbach91/4IZ268-2023-2024-ZS/wiki/Automatick%C3%A1-kontrola-chyb-p%C5%99i-psan%C3%AD-HTML-ve-VSCode)
  - validátor https://validator.w3.org
- Úkoly nahrajte na server eso tak, aby byly dostupné pod odkazy:
  - https://eso.vse.cz/~xname/cv03/
  - https://eso.vse.cz/~xname/cv03/cheatsheet/
  - https://eso.vse.cz/~xname/cv03/blog/
  - https://eso.vse.cz/~xname/cv03/resume/
- Všechny stránky nechte zvalidovat a vytvořte odkazy na tyto validace

![image](https://user-images.githubusercontent.com/20724910/135747967-ed850eaf-6415-4566-95ef-e83fe9586d0c.png)

- Vytvořte 3 stránky, které prezentují obsah knihy, která má 3 kapitoly.
  - Textový obsah stránky musí dávat smysl (nepoužívejte lorem ipsum)
  - Na každé stránce (kapitole) umístěte navigační odkazy do kapitol 1, 2 a 3
  - Používejte vhodný nadpis pro názvy kapitol a podkapitol
  - Obsah - table of content (ToC) této kapitoly s klikatelnými odkazy na jednotlivé podkapitoly v rámci stránky
  - Odkaz zpět na obsah (ToC) u každého nadpisu podkapitol a na konci každé podkapitoly
  - Každá stránka musí obsahovat minimálně 3 úrovně nadpisů, tj. např. 1, 1.1, 1.1.1
  - Každá stránka musí obsahovat minimálně 1 tabulku s min. 5 sl. a 10 ř., tabulky musí mít popisek
  - Každá stránka musí obsahovat minimálně 1 obrázek s popiskem
  - Každá stránka musí obsahovat minimálně 1 seznam (kromě ToC)
  - Každá stránka musí obsahovat nějaké HTML entity pro zobrazení speciálních znaků
  - Kapitoly ukončete horizontální čárou
  - V kódu používejte vhodné sémantické značky
  - Stránky nesmí obsahovat žádný CSS
  - Nesnažte se měnit vzhled stránky ani vzhled textu (kromě pomocí k tomu určených tagů jako `strong`, `em`)
  - Průběžně si kontrolujte validitu kódu a formátujte
  - Stránky zveřejnit na serveru eso pod odkazy
    - https://eso.vse.cz/~xname/cv03/book/chapter1/
    - https://eso.vse.cz/~xname/cv03/book/chapter2/
    - https://eso.vse.cz/~xname/cv03/book/chapter3/

- Odkazy napište do vlákna https://github.com/nvbach91/4IZ268-2023-2024-ZS/issues/
- Termín odevzdání Příští Čt 23:59:59