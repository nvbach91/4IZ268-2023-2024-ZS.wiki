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

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="keywords" content="school, web development, programming">
    <meta name="author" content="Nguyen Viet Bach">
    <meta name="description" content="This page is about something awesome!">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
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
- `class` - název třídy elementu - pro výběr elementů v CSS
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

## CSS - kaskádové styly
- jazyk pro definování vzhledu webové stránky, tj. jak se které elementy na jakém zařízení mají zobrazovat (nebo tisknout)
- cílem CSS je efektivní design vzhledu stránky
- možnost animace prvků

## CSS Syntaxe
- v CSS souboru píšeme tzv. **pravidla**
- **Pravidlo** se skládá z
  - selektoru
  - deklarace stylů (název CSS vlastnosti a její hodnota)
  - oddělovač mezi deklaracemi
- syntaxe:
```css
selektor { 
  vlastnost-1: hodnota-1;
  vlastnost-2: hodnota-2;
  ...
}
```
- anatomie CSS pravidel
![image](https://user-images.githubusercontent.com/20724910/66580346-8c136a00-eb7e-11e9-86b7-b4cb90568403.png)

## Jak aplikovat CSS styly do HTML dokumentu
![image](https://user-images.githubusercontent.com/20724910/66579671-75b8de80-eb7d-11e9-8780-f4ef2e06a6d5.png)
- **inline** - přímo v atributu `style` nějakého elementu - **!! nepoužívat !!**
- **internal** - v `<head>` pomocí tagu  `<style>` - **!! nepoužívat !!**
- **external** - pomocí odkazu na styly v samostatném `.css` souboru pomocí `<link>` 
- je potřeba oddělit veškeré styly od HTML obsahu, tzn. nepíšeme styly do HTML tagů

## CSS Selektory
- typy selektorů https://www.w3schools.com/cssref/css_selectors.asp
  - **tag** selektor - např. `div`
  - **class** selektor - např. `.post`
  - **id** selektor - např. `#menu`
  - **attribute** selektor - např. `[type="button"]`
  - **pseudo** selektor - např. `button:hover`
  - selektor **potomka** - např. `div p`
  - selektor **dítěte** - např. `div > p`
  - selektor **sourozence** - např. `div + p` a `div ~ p`
  - **kombinace selektorů** - např. `div.post > p`
  - **skupina selektorů** - např. `div, p > a, img:hover, .post + #menu`

## CSS Vlastnosti pro aplikování barev
- barva textu - vlastnost `color` např. `p { color: red; }`
- barva pozadí 	- vlastnost `background-color` např. `div { background-color: green; }`
- barva ohraničení - vlastnost `border-color` např. `div { border-color: blue; }`

## CSS Barvy
- pojmenované - `black`, `white`, `red`, `green`, `blue`, `violet`, `orange`, ...
- hexadecimální: 
  - `#000000`, 
  - `#ffffff`, 
  - `#ff0000`, 
  - `#00ff00`, 
  - `#0000ff`, 
  - `#abcdef`, ...
- RGB: 
  - `rgb(0, 0, 0)`, 
  - `rgb(255, 255, 255)`, 
  - `rgb(255, 0, 0)`, 
  - `rgb(0, 255 ,0)`, ...
- RGBa: 
  - `rgba(0, 0, 0, 0.5)`, 
  - `rgba(255, 255, 255, 0.6)`, 
  - `rgba(255, 0, 0, 0.7)`, ...
- HSL: 
  - `hsl(0, 0, 0)`, 
  - `hsl(100%, 100%, 100%)`, 
  - `hsl(100%, 0, 0)`, ...
- HSLa: 
  - `hsla(0, 0, 0, 0.5)`, 
  - `hsla(100%, 100%, 100%, 0.6)`, ...

## CSS Jednotky měření
![image](https://user-images.githubusercontent.com/20724910/66583600-f24ebb80-eb83-11e9-86aa-0122f82b2de6.png)
- je jich ještě víc

## CSS vlastnosti - písmo, text, pozadí
![image](https://user-images.githubusercontent.com/20724910/66583529-cfbca280-eb83-11e9-87b0-1572c8d7ccc9.png)


## CSS reference
- Přehled všech vlastností - https://www.w3schools.com/cssref/default.asp
- Přehled browser-default vlastností a jejich hodnot - https://www.w3schools.com/cssref/css_default_values.asp

## Práce s více stránkami
- Vytvořte domovskou stránku `index.html` s záhlavím a zápatím a nastylujte je
- Tuto stránku zkopírujte 2x a pojmenujte je `about.html` a `contact.html`
- Všechny 3 stránky otevřete v prohlížeči pomocí Live Server
- Změňte styl CSS pro zápatí a záhlaví a sledujte změnu na všech stránkách
- Nyní přidávejte obsah do jednotlivých stránek a nastylujte je zvlášť pomocí nových CSS pravidel

## Kaskádovost a priorita CSS stylů
- styly se přepisují u shodných vlastností - viz **Developer Tools**
- `inline` > `internal` > `external` > `browser-default`
- podle pořadí zápisu
- podle specifičnosti

## CSS vnitřní okraj, ohraničení a vnější okraj
![image](https://user-images.githubusercontent.com/20724910/66583489-ba477880-eb83-11e9-93bf-fb84d7030dcd.png)

## CSS Box model
![image](https://user-images.githubusercontent.com/20724910/66583708-1f02d300-eb84-11e9-923d-fc31667ab564.png)

## Zobrazení, pozicování
![image](https://user-images.githubusercontent.com/20724910/66612957-0a462f80-ebc4-11e9-9632-a985df5f5070.png)

## Pseudo třídy a pseudo elementy
- https://www.w3schools.com/css/css_pseudo_classes.asp
- Pseudo třídy definují speciální stavy elementů, např. když je myš nad elementem
- Pseudo elementy se používají ke stylování specifických částí elementu
![image](https://user-images.githubusercontent.com/20724910/66613359-81c88e80-ebc5-11e9-8e19-19a5398962db.png)
 
## Cvičení
- Vyzkoušejte uvedené CSS vlastnosti na následujícím HTML dokumentu
  - https://github.com/nvbach91/4IZ268-2023-2024-ZS/blob/master/www/nguv03/cv03x/pokemons/index.html
  - Barva textu (color)
  - Typ a velikost písma (font-family, font-weight, font-style, font-size, ...)
  - Odřádkování (line-height)
  - Zarovnání (text-align)
  - Pozadí (background-color, background-image, background-size, background-repeat, background-position)
  - Vnitřní okraje (padding, ...)
  - Ohraničení (border, ...)
  - Vnější okraje (margin, ...)
  - Pozicování (position: absolute, relative, fixed, ...)
  - Stavy elementů: visited, hover, focus, ...

## Domácí úkol
- používejte pouze **HTML5** a **externí CSS**, bez JS!
- nastylujte následující HTML dokument tak, aby byly splněny všechny dílčí požadavky, které jsou v něm uvedené, používejte `class` selektory a kombinujte je, kde to dává smysl.
  - HTML dokument: https://github.com/nvbach91/4IZ268-2023-2024-ZS/blob/master/www/nguv03/cv04x/task/index.html
  - náhled řešení: https://github.com/nvbach91/4IZ268-2023-2024-ZS/blob/master/www/nguv03/cv04x/task/solution.png
- nahrát úkol na server eso.vse.cz tak, aby byl dostupný jako https://eso.vse.cz/~xname/cv04/
- odkaz na tuto stránku napište do k tomu vyhrazehéno vlákna v Issues https://github.com/nvbach91/4IZ268-2023-2024-ZS/issues

### Termín odevzdání
- Příští Čt 23:59:59

<!--
## Domácí úkol
- Vytvořte web obsahující 3 stránky, které představují jednotlivé kapitoly knihy.
  - Textový obsah stránky musí dávat smysl (nepoužívejte lorem ipsum, můžete hledat text na internetu)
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
  - Nesnažte se měnit vzhled stránky ani vzhled textu (kromě pomocí k tomu určených tagů jako `strong`, `em`)
  - Průběžně si kontrolujte validitu kódu a formátujte kód
  - Na konci každé stránky přidejte footer s odkazem na HTML validátor pro validaci dané stránky
- Vytvořte CSS soubor `style.css` a nalinkujte ho ve vytvořených HTML stránek pro změnu stylu
  - Změňte font stránek z patkový na bezpatkový pomocí CSS vlastnosti `font-family` v selektoru `body`
  - Elementům jako nadpis, sekce, paragraf, odkaz, atd. přidejte vhodný atribut `class` s vhodnou hodnotou
  - U nadpisů změňte velikost písma a barvu písma pomocí CSS vlastností `font-size` a `color`
  - Text v paragrafu zarovnejte do bloku pomocí CSS vlastnosti `text-align`
  - U odkazů odstraňte podtržení pomocí CSS vlastnosti `text-decoration` a přidejte barvu pozadí pomocí CSS vlastnosti `background-color`

### Termín odevzdání
- Příští Čt 23:59:59

### Způsob odevzdání
- Stránky zveřejňujte na serveru eso pod odkazy
  - https://eso.vse.cz/~xname/cv03/book/chapter1/
  - https://eso.vse.cz/~xname/cv03/book/chapter2/
  - https://eso.vse.cz/~xname/cv03/book/chapter3/
- Odkazy vypište do https://github.com/nvbach91/4IZ268-2023-2024-ZS/issues/
-->