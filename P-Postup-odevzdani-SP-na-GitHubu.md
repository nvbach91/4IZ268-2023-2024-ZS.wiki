- V návodu se vyskytují placeholdery:
  - `XNAME` nahraďte svým školním `xname`

## Postup
- Vytvořte si strukturu složek `./www/XNAME/sp2` a zdrojové kódy projektu mějte ve složce `sp2`
  - složku `sp2` budete nahrávat na server `eso.vse.cz`, tak aby Vaše práce byla dostupná jako http://eso.vse.cz/~xname/sp2, 
  - složku `www` budete nahrávat do Pull Requestu
  - v projektu nesmí být nevektorové okrázky - používejte odkazy na externí obrázky nebo z API
  - v projektu nepoužívejte stažené knihovny, ale knihovny přes odkaz z CDN, např. z https://cdnjs.com nebo https://www.jsdelivr.com/
  - pokud budete používat frameworky jako React, Vue nebo Angular, tak odevzdáte pouze zdrojové kódy, ne build
- Zajděte na domovskou stránku tohoto repozitáře https://github.com/nvbach91/4IZ268-2023-2024-ZS
- Klikněte na `Add files`, `Upload files`

![image](https://user-images.githubusercontent.com/20724910/102024383-01d22180-3d92-11eb-9719-bd2dcb5e687f.png)

- Přetáhněte celou složku `www` na nahrávací plochu
- Ověřte si, že všechy potřebné soubory se nahrály ve struktuře: 
  - `./www/XNAME/sp2/file1.html`
  - `./www/XNAME/sp2/file2.html` 
  - **Nesmíte nahrávat soubory mimo složky `./www/XNAME/sp2/`!!! Jinak bude Pull Request automaticky zamítnut a SP2 nebude odevzdán**
- Do `Commit change message` doplňte `XNAME-sp2`
- Do description doplňte odkaz na Vaši aplikaci (na serveru eso)
- Vyberte možnost `Create a new branch for this commit and start a pull request`
- Do názvu branch napište `XNAME-sp2`

![image](https://user-images.githubusercontent.com/20724910/107120272-f9c3c900-688c-11eb-8081-668e7680206e.png)

- Klikněte na `Propose changes`
- Na další stránce si prohlídněte nahrané soubory a ujistěte si, že všechny potřebné soubory se nahrály
- V pravém panelu přidejte do `Reviewers` vyučujícího (nvbach91)
- Dále klikněte na `Create pull request`
- Zkontrolujte ještě jednou svůj Pull Request `XNAME-sp2`
- Poté bude vaše aktuální verze SP2 řádně odevzdána
- Veškeré offline komunikace týkající se SP2 mezi vyučujícím a studentem budou probíhat v rámci tohoto Pull Requestu - žádné emaily nepište

## Průběh opravy 
- Vyučující bude psát komentáře přímo do zdrojového kódu v rámci Pull Requestu, až bude práce v pokročilejším stavu
- Sledujte průběh opravy a případně zareagujte na podněty vyučujícího

## Pokračování ve vývoji a odevzdání dalších verzí nebo oprav
- Další změny ve Vašem projektu je potřeba odevzdat podobným způsobem, ale už si nebudete vytvářet novou branch jako na začátku, ale budete nahrávat nové verze práce přímo do Vámi již vytvořené branch. 
- **Postup**: Na domovské stránce repozitáře si vyberete svou branch a nahrajete si novou verzi práce kliknutím na `Upload files`
- Ověřte si, že všechy potřebné soubory se nahrály ve struktuře `./www/XNAME/sp2/**/*.*`, tj. opět všechny soubory projektu se musí nacházet v rámci složky `./www/XNAME/sp2/sp2/` anebo v jejích podsložkách.

![image](https://user-images.githubusercontent.com/20724910/101986758-32ca2d80-3c90-11eb-8bde-b175b51ee49f.png)

![image](https://user-images.githubusercontent.com/20724910/101986796-7755c900-3c90-11eb-8bc2-09c1c7a2c673.png)

## Výmaz existujících souborů v branchi
V případě, že potřebujete smazat nějaký soubor v Pull Requestu, postupujte následovně:
1. vyberte svou branch
1. otevřete soubor nebo složku, který chcete odstranit
1. klikněte na ikonu koše
1. vyplňte důvod mazání
1. vyberte možnost `commit directly to the student-xname branch`
1. klikněte na `Commit changes`

![image](https://user-images.githubusercontent.com/20724910/101986845-c7cd2680-3c90-11eb-8f3c-d9e34db59c90.png)

