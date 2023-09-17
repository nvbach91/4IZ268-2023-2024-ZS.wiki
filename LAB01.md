# Základy tvorby webových stránek
Jak psát webové stránky pomocí HTML5

## Úvod do HTML
- HyperText Markup Language
- značkovací jazyk pro tvorbu webových stránek, tj. HTML dokumentů
- obsah stránky anotujeme pomocí HTML značek (HTML tagů), tím mu dáváme význam a vytváříme jeho strukturu.

## Editor + Prohlížeč + Konzole
- otevřete si editor a prohlížeč vedle sebe, abyste viděli náhled vaší stránky

## První HTML soubor
- v editoru si vytvořte prázdný adresář a pojmenujte jej vaším `xname` a v něm si vytvořte složku `cv01`
- ve složce `cv01` si vytvořte soubor `index.html` (HTML soubor má příponu `.html`, zobrazení přípony souboru ve Windows si nastavte v nastavení složek)
- `index.html` je naše domovská stránka
- tento soubor otevřete v prohlížeči

## Doporučená struktura složek na cvičeních i na serveru eso
```
\-- xname
    \-- cv01   # LAB01
    |-- cv02   # LAB02
    |-- cv03   # LAB03
    |-- cv04   # LAB04
    ...
```

## Jak na hezčí odkazy (clean URL, tj. bez přípony .html)
- Vytvoříme složku (s požadovaným názvem stránky - bez diakritiky) a do ní dáme soubor `index.html` - toto platí pro všechny stránky
- odkaz na tuto stránku bude ceska k této složce

## DOCTYPE
- deklarace typu dokumentu a říká, jaký [Document Type Declaration/Definition - DTD](https://www.w3schools.com/html/html_basic.asp) se má používat v dané stránce
- DTD obsahuje popis syntaxe a výčet validních tagů
- říká user-agentovi (prohlížeč, roboti, ...), jak si stránku má interpretovat
- HTML5, HTML 4.01 Strict, XHTML 1.0 Strict - **dnes už pouze HTML5**
- https://www.w3schools.com/tags/tag_doctype.asp

## Tagy vs elementy vs text
- element je každý jednotlivý prvek na stránce, webová stránka se skládá z elementů
- elementy se vytvářejí pomocí tagů
- elementy mohou obsahovat text
- elementy mohou obsahovat vnořené elementy - pokud jde o párový tag

## Párový vs nepárový tag
- párový tag má vždy dvě části (vyskytují se ve dvojicích): začínající (opening) tag a ukončovací (closing) tag
```html
<tag>        </tag>
  ^             ^
  |             |
opening tag     |
              closing tag
```
- nepárový tag má pouze první část - do nich nelze vnořit další tagy nebo text
```html
<tag>
```

## Komentáře
- prohlížeče je ignorují a nijak neinterpretují
```html
<!-- toto je komentář -->
```

## Atribut
- do tagu lze psát další informace, které se nezobrazí v prohlížeči
- skládá se z názvu atributu a jeho hodnoty (klíč - hodnota)
- každý tag má nějaké povolené atributy, které se nějakým způsobem interpretují v prohlížeči
- https://www.w3schools.com/html/html_attributes.asp
- https://www.w3schools.com/tags/ref_attributes.asp
```html
<tag atribut="hodnota"></tag>
```

## Vnoření elementů
- pro každou hlubší úroveň přidáme indentaci v počtu 2 mezer nebo 4 mezer 
- dodržet stejnou velikost indentace všude v dokumentu a pokud možno i v rámci celého vašeho webu!
```html
<tag1>
  <tag2></tag2>
  <tag3>
    <tag4>
      <tag5>
    </tag4>
  </tag3>
</tag1>
```

## HTML5 tagy
- viz https://www.w3schools.com/tags/
- často používané tagy:
```html
<html>       -- kořenový tag 
<head>       -- hlavička 
<body>       -- tělo 
<p>          -- paragraf 
<a>          -- odkaz
<div>        -- generický kontejner 
<strong>     -- zvýraznění 
<em>         -- zvýraznění 
<h1>         -- nadpis úrovně 1 
<h2>         -- nadpis úrovně 2 
<img>        -- obrázek 
<span>       -- kus textu 
<header>     -- záhlaví 
<footer>     -- zápatí 
<article>    -- článek
<ul>         -- neuspořádaný seznam
<ol>         -- uspořádaný seznam
<li>         -- položka v seznamu
<table>      -- tabulka
<thead>      -- hlavička tabulky
<th>         -- řádek v hlavičce tabulky
<tbody>      -- tělo tabulky
<tr>         -- řádek v tabulce
<td>         -- buňka v tabulce
<br>         -- prázdný řádek
<hr>         -- horizontální čára
<blockquote> -- blok citace
<cite>       -- inline citace
<abbr>       -- vysvětlivka
<form>       -- formulář
<input>      -- textové pole
<label>      -- název
<button>     -- tlačítko
<select>     -- výběr
<option>     -- možnost ve výběru

...
```

## Základní struktura HTML5
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Page Title</title>
  </head>
  <body>
    Page Content
  </body>
</html>
```

## HTML struktura je stromová
![image](https://user-images.githubusercontent.com/20724910/94988485-cb944c80-056d-11eb-82fc-56d87ffb2d2d.png)
```html
<html>
  <head>
    <title>Hello world</title>
    <link>
  </head>
  <body>
    <p></p>
    <div>
      <p>lorem ipsum</p>
    </div>
  </body>
</html>
```

## Blokový vs inline tag - defaultní chování
- Blokový tag zabírá celou šířku stránky nebo řádku
- začíná na novém řádku, např.
```html
<h1>, <h2>, <div>, <p>
```
- Inline tag zabírá jen potřebnou šířku, používá se pro značkování obsahu v rámci řádku
- pokračuje na stejném řádku
```html
<strong>, <em>, <a>, <img>, <button>
```
- Ověřte si v konzoli (Chrome) F12

![image](https://user-images.githubusercontent.com/20724910/95195233-8e7ec300-07d6-11eb-9219-e3d1a839c7a8.png)


## Zobrazení zdrojového kódu stránky v prohlížeči
- (Chrome) F12, záložka Source

## Zobrazení objektového modelu stránky v prohlížeči
- (Chrome) F12, záložka Elements

## Sémantické tagy
- názvy těchto tagů nesou význam a tím dává obsahu význam
- https://www.w3schools.com/html/html5_semantic_elements.asp
```html
<header>, <section>, <nav>, <article>, <footer>, atd...
```
![image](https://github.com/nvbach91/4IZ268-2023-2024-ZS/assets/20724910/719ef22c-6486-48bd-9170-90ccada1888e)

## Sémantická struktura stránky
- použití sémantických tagů
![image](https://github.com/nvbach91/4IZ268-2023-2024-ZS/assets/20724910/5d43ef7c-527f-4051-9dee-0d0ac1d2042a)

## Validace stránek a oprava chyb
- HTML validator - https://validator.w3.org/
- https://github.com/nvbach91/4IZ268-2023-2024-ZS/wiki/P-Automatick%C3%A1-kontrola-chyb-p%C5%99i-psan%C3%AD-HTML-ve-VSCode

## Odkazy a přesměrování
- použití tagu `<a>` (anchor - kotva) a atributu `href` a `target`
- pomocí tohoto tagu vytváříme navigaci pro náš web nebo odkazy na jiný web
```html
<a href="https://www.google.com">Odkaz na google.com</a>
<a href="https://www.google.com" target="_blank">Odkaz na google.com - otevřít v novém okně</a>
<a href="//www.google.com" target="_blank">Odkaz na google.com bez specifikace protokolu</a>

<a href="/~xname/">Odkaz domovskou stránku</a>
<a href="/~xname/">Odkaz domovskou stránku</a>
<a href="/~xname/contact/">Odkaz stránku contact v domovském adresáři</a>
<a href="/~xname/products/">Odkaz stránku products v domovském adresáři</a>
<a href="/~xname/posts/2020-09-27/">Odkaz stránku 2020-09-27 v adresáři post, který je pod domovským adresářem</a>
<a href="2020-09-26">Odkaz stránku 2020-09-26 ve stejném adresáři, ve kterém se nachází současná stránka</a>
<a href="./2020-09-26">Odkaz stránku 2020-09-26 ve stejném adresáři, ve kterém se nachází současná stránka</a>
<a href="../2020-09-26">Odkaz stránku 2020-09-26 v nadřazeném adresáři</a>
<a href="../../2020-09-26">Odkaz stránku 2020-09-26 v adresáři, který se nachází o dva stupně výše</a>
```

## Absolutní odkazy vs relativní odkazy
- absolutní odkazy obsahuje celou adresu protokol + doména + cesta
- relativní odkazy obsahuje pouze cestu v rámci webu

## Navigace
- Použijeme sémantický tag `<nav>`
```html
<nav>
  <a href=""></a>
</nav>
```

## Domácí úkol
- Termín odevzdání **Příští Čt 23:59:59**
- nahrát stránky na server eso.vse.cz tak, aby byly dostupné pod odkazy
  - https://eso.vse.cz/~xname/cv01/
  - https://eso.vse.cz/~xname/cv01/test/
  - https://eso.vse.cz/~xname/cv01/blog/
  - https://eso.vse.cz/~xname/cv01/resume/
- vypsat odkazy na tyto stránky do https://github.com/nvbach91/4IZ268-2023-2024-ZS/issues/2
- používejte pouze HTML5, bez CSS, bez JS!

### Napište HTML5 testovací stránku **/test/index.html**
- stránka, kde jsou použity různé tagy a atributy: nadpisy různých úrovní, paragrafy, odkazy, zvýraznění, apod...
- jako plnící text lze použít lorem ipsum

### Napište stránku obsahující články blogu v souboru **/blog/index.html**
- používejte sémantické tagy pro k tomu určené obsahy
- jako plnící text lze použít lorem ipsum

### Napište životopis nějaké známé osobnosti v souboru **/resume/index.html**

### Vytvořte domovskou stránku v souboru **index.html** včetně navigačních odkazů
- zde bude navigace s odkazy na všechny 4 vytvořené stránky 
- tuto stejnou navigaci vložte i do ostatních stránek
- vyzkoušejte navigaci proklikem
