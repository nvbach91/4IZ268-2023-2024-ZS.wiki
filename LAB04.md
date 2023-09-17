# Tvorba webových stránek
- https://4iz268.github.io/cviceni/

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
- podle specificity

## CSS vnitřní okraj, ohraničení a vnější okraj
![image](https://user-images.githubusercontent.com/20724910/66583489-ba477880-eb83-11e9-93bf-fb84d7030dcd.png)

## CSS Box model
![image](https://user-images.githubusercontent.com/20724910/66583708-1f02d300-eb84-11e9-923d-fc31667ab564.png)

## CSS flexbox layout
- Tutoriál https://css-tricks.com/snippets/css/a-guide-to-flexbox/

![image](https://user-images.githubusercontent.com/20724910/67407504-e1f10480-f5b7-11e9-91dd-1d6acdaede3a.png)

<!--
## CSS vícesloupcový layout pomocí float
- table se nepoužívá na layout
- v kontejneru jsou položky, např. 
```html
<div>
  <div></div>
  <div></div>
  <div></div>
</div>
```
- u položek nastavíme `float: left` a procentuání šířku
- na konci kontejneru přidáme element s `clear: both`
- šířku jednotlivých sloupců nastavíme pomocí `width`, `min-width`, `max-width`, etc.
-->

## CSS vícesloupcový layout pomocí flexbox

![img](https://jakeydocs.readthedocs.io/en/latest/_images/page-layout.png)
```html
<header></header>
<div class="container">
  <aside></aside>
  <main><main>
<div>
<footer></footer>
```

```css
.container {
  display: flex;
}
aside {
  width: 30%;
}
main {
  width: 70%;
}
```

## Cvičení - Firemní stránka
- Nastylujte následující úvodní stránku firmy
- Náhled: https://github.com/nvbach91/4IZ268-2023-2024-ZS/blob/master/www/nguv03/cv04x/company/index.png
- Výchozí HTML: https://github.com/nvbach91/4IZ268-2023-2024-ZS/blob/master/www/nguv03/cv04x/company/raw.html
- Obrázky:
  - https://linkedinbackground.com/download/Business-HQ.jpg
  - https://www.raconteur.net/wp-content/uploads/2016/11/increase-productivity.jpg
  - https://cdn3.iconfinder.com/data/icons/eightyshades/512/11_Search-512.png
  - https://upload.wikimedia.org/wikipedia/commons/c/cf/Bitcoin.com_logo.png
  - https://image.flaticon.com/icons/svg/54/54997.svg
  - https://www.iconsdb.com/icons/preview/black/twitter-4-xxl.png
  - https://iconsplace.com/wp-content/uploads/_icons/000000/256/png/instagram-icon-256.png

## @media (media queries)
- Určuje podmínku platnosti CSS pravidel - responzivní design
- https://www.w3schools.com/css/css3_mediaqueries.asp
- https://www.w3schools.com/cssref/css3_pr_mediaquery.asp
```css
@media screen and (min-width: 1024px) {
      /* style declarations here */
}

@media print {
     /* style declarations here */
}
```

## Tisk
- požadavek v semestrálce
- stránka musí být rozumnou tisknutelnou podobu
- nebudeme plýtvat inkoust ani papír zbytečnými prázdnými mezerami, velkými obrázky, tlustými čárami, stínem, apod...
- postup
  - na konci CSS souboru nadefinujeme `@media print` nebo si vytvoříme samostatný soubor a připojíme ho přes `<link rel="stylesheet" media="print" href="print.css">`
  - tam postupně nadeklarujeme styly tak, aby se schovaly některé nepotřebné elementy
  - případně zmenšíme font, marginy, paddingy, bordery, zrušíme barevné pozadí!
  - nastylujeme dokument tak, aby byl dobře čitelný, podobně tak jak byste to naformátovaly ve Wordu

## Responzivní design
- Stránky reagují na různé velikosti okna
- Desktop, tablet, mobil
- Běžná rozlišení obrazovek v px:
  - width: 1920, 1440, 1366, 1280, 1024, 800, 720, 640, 480, 320
- Přístup Desktop-first
  - začít se styly pro větší obrazovky a postupně zmenšovat pomocí media query
```css
.box { width: 20% }
@media screen and (max-width: 1366px) {
   .box { width: 25% }                
}
@media screen and (max-width: 1024px) {
   .box { width: calc(100% / 3) }     
}
@media screen and (max-width: 800px)  {
   .box { width: 50% }                
}
@media screen and (max-width: 480px)  {
   .box { width: 100% }               
}
...
```
- Přístup Mobile-first (doporučeno)
  - začít se styly pro menší obrazovky a postupně je zvětšovat pomocí media query
```css
.box { width: 100% }
@media screen and (min-width: 480px)  {
   .box { width: 50% }                
}
@media screen and (min-width: 800px)  {
   .box { width: calc(100% / 3) }     
}
@media screen and (min-width: 1024px) {
   .box { width: 25% }                
}
@media screen and (min-width: 1366px) {
   .box { width: 20% }                
}
...
```
- media query se skládá z klíčového slova `@media` a podmínek, za které má platit CSS pravidla, které se v něm nachází. Např. podmínky jsou `screen` - na obrazovce, a `(min-width: 1024px)` - minimální šířka okna je 1024px, tak všechny pravidla, která se v tomto media query nachází, platí pouze když je uživatel na obrazovce s šírkou okna 1024px a více.
- pomocí pravidel v media query a kaskádovosti CSS lze postupně přepisovat styly pro určité rozměry okna.
- často použité CSS vlastnosti
  - float + clear | flexbox | grid
  - media query
  - %
  - calc()
  - min-, max-
  - contain, cover (background)


## Domácí úkol
- Vytvořte následující layouty:
  - [Grid layout](https://github.com/nvbach91/4IZ268-2023-2024-ZS/blob/main/www/nguv03/cv04x/layouts/screenshots/grid.png?raw=true)
  - [Page layout mobile](https://github.com/nvbach91/4IZ268-2023-2024-ZS/blob/main/www/nguv03/cv04x/layouts/screenshots/page-layout-small.png?raw=true)
  - [Page layout desktop](https://github.com/nvbach91/4IZ268-2023-2024-ZS/blob/main/www/nguv03/cv04x/layouts/screenshots/page-layout.png?raw=true) (page-layout na nižším rozlišení)
- Blog layout wide a narrow je jedna stránka, rozložení se mění podle změny velikosti okna.
- Můžete vycházet od výchozího HTML + CSS kódu, který je připravený k nastylování, najdete je zde:
  - https://github.com/nvbach91/4IZ268-2023-2024-ZS/tree/master/www/nguv03/cv04x/layouts

### Termín odevzdání
- 23:59:59 před dalším cvičením

### Způsob odevzdání
- Vypracovaný úkol nahrajte na server eso tak, aby stránky byly dostupné přes následující odkazy (doplňte tam svůj xname) + zapište je do k tomu vyhrazeného vlákna v [Issues](https://github.com/nvbach91/4IZ268-2023-2024-ZS/issues):
  - https://eso.vse.cz/~xname/cv04/task-grid/
  - https://eso.vse.cz/~xname/cv04/task-page-layout/

## Zadání SP1
- Pokyny viz: https://github.com/nvbach91/4IZ268-2023-2024-ZS/wiki/P-Pokyny-SP1


