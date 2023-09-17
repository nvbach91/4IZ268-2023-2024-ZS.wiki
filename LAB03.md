# Tvorba webových stránek
- https://4iz268.github.io/cviceni/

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
  - HTML dokument: https://github.com/nvbach91/4IZ268-2023-2024-ZS/blob/master/www/nguv03/cv03x/task/index.html
  - náhled řešení: https://github.com/nvbach91/4IZ268-2023-2024-ZS/blob/master/www/nguv03/cv03x/task/solution.png
- nahrát úkol na server eso.vse.cz tak, aby byl dostupný jako https://eso.vse.cz/~xname/cv03/
- odkaz na tuto stránku napište do k tomu vyhrazehéno vlákna v Issues https://github.com/nvbach91/4IZ268-2023-2024-ZS/issues

### Termín odevzdání
- 23:59:59 před dalším cvičením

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
