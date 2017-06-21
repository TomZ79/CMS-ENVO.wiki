## O CMS
Administrační rozhraní využívá šablonu Pages Template.
Je psáno v PHP s využitím MySQL a Jquery.
Spojení do DB není přes PDO.

## INSTALACE CMS
Nahrát na FTP a instalačního průvodce spustit na adrese www.domena.cz/install/install.php

V souboru 'include/db.php' můžeme nastavit:

* Databases password hash key `define('DB_PASS_HASH', 'your_key_goes_here');`
* Cookie time `define('JAK_COOKIE_TIME', 60*60*24*30);`
* Seo url `define('JAK_USE_APACHE', 1);`


## SLOŽKY A SOUBORY CMS

- **_files** _(složka pro ukládání vlastních souborů, které potřebujeme pro práci se šablonou - obrázky, dokumenty, další soubory. Jednotlivé podsložky nemá smysl dál probírat.)_
- **admin** _(administrace CMS dostupná na adrese www.domena.cz/admin)_
   - **ajax** _(soubory při volání ajax)_
   - **assets** _()_ 
      - **css** _(složka s doplňujícími styly. Do hlavních stylů administrační šablony Pages jsem nezasahoval)_ 
      - **doc** _(složka pro nápovědy do `iframe`)_ 
      - **img** _(obrázky administrace)_
      - **js** _(javascript soubory, které používámé v administraci)_
      - **less** _()_
      - **plugins** _(Jquery pluginy pro administrační šablonu Pages)_
   - **chart** _(složka pro práci s grafy)_ 
   - **dbackup** _()_ 
   - **include** _(php funkce)_ 
   - **lang** _(jazykové soubory pro administrační prostředí)_ 
   - **pages** _(základní složka administračního rozhraní Pages)_ 
   - **template** _(jednotlivé stránky administrace)_ 
      - **help** _(složka s nápovědou pro CMS)_ 
      - **template_email** _(šablony pro emailové zprávy z CMS)_ 
- **assets** _(složka pro frontend)_ 
   - **css** _(css styly)_ 
   - **doc** _(složka pro nápovědy do `iframe`)_ 
   - **img** _(obecné obrázky)_ 
   - **js** _(javascripty)_ 
   - **plugins** _(Jquery pluginy)_ 
- **class** _(Třídy pro frontend i backend)_ 
- **include** _(vložené funkce pro frontend)_ 
- **install** _(instalační složka CMS)_
- **lang** _(jazykové soubory pro frontend)_ 
- **plugins** _(pluginy, které můžeme doinstalovat po instalace CMS)_
- **template** _(šablony pro frontend)_

Soubory v rootu jsou pro práci ve frontend.


