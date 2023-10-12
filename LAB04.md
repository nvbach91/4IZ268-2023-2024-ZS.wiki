# Tvorba webových stránek
- https://4iz268.github.io/cviceni/

## Kaskádovost a priorita CSS stylů
- styly se přepisují u shodných vlastností - viz **Developer Tools**
- `inline` > `internal` > `external` > `browser-default`
- podle pořadí zápisu
- podle specifičnost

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
- Náhled: https://github.com/nvbach91/4IZ268-2023-2024-ZS/blob/main/www/nguv03/cv04x/company/index.png
- Výchozí HTML: https://github.com/nvbach91/4IZ268-2023-2024-ZS/blob/main/www/nguv03/cv04x/company/raw.html
- Obrázky:
  - https://github.com/nvbach91/4IZ268-2023-2024-ZS/assets/20724910/32ea7885-133d-44c2-a087-b27751c8850d
  - https://github.com/nvbach91/4IZ268-2023-2024-ZS/assets/20724910/938ab874-1734-4666-b498-5b58043c0116
  - https://github.com/nvbach91/4IZ268-2023-2024-ZS/assets/20724910/712e158e-bd74-424d-951d-c5975148fb19
  - https://github.com/nvbach91/4IZ268-2023-2024-ZS/assets/20724910/af84b50c-e916-4650-a33e-0dd065f62f34
  - https://github.com/nvbach91/4IZ268-2023-2024-ZS/assets/20724910/f50aa628-83a2-4f5d-b211-cd4a87fe5fff
  - https://github.com/nvbach91/4IZ268-2023-2024-ZS/assets/20724910/45acd0a0-f19e-4191-a61d-444b90fd6a11
  - https://github.com/nvbach91/4IZ268-2023-2024-ZS/assets/20724910/95ee3078-6256-4447-8378-d2b7998e3df7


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


