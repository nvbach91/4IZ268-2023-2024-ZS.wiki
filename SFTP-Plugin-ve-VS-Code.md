- **SFTP** (dobrovolně) - VSCode Plugin, automatická sychronizace souborů mezi lokální složkou a vzdálenou složkou - **už nemusíte používat WinSCP/Filezilla**
  - Ve VSCode si nainstalujte tento plugin
  - Nastavení:
    - `Ctrl + Shift + P`, napsat `SFTP: Config` a vybrat
    - vložit konfigurace uvedené dole: (nezapomeňte doplnit své přihlašovací údaje - xname, heslo do insisu) - tím se vám vytvoří složka  `.vscode` - **tuto složku nemazat ani nikam nenahrávat**, protože obsahuje citlivé informace jako je vaše heslo!!!
    - pro jednorázovou synchronizaci stávajících složek: `Ctrl + Shift + P`, napsat `SFTP: Synch Local -> Remote` a vybrat
    - veškeré nové soubory se od teď budou automaticky nahrávat na server eso do vaší složky - **zkontrolujte**
    - a veškeré budoucí změny v souborech se automaticky propagují na server eso ve vaší složce - **zkontrolujte**
```json
{
    "name": "eso.vse.cz server",
    "host": "eso.vse.cz",
    "protocol": "sftp",
    "port": 22,
    "username": "xname",
    "password": "heslo_do_insisu",
    "remotePath": "/home/httpd/html/users/xname/",
    "uploadOnSave": true,
    "ignore": [".vscode", ".git", ".DS_Store", "node_modules"]
}
```