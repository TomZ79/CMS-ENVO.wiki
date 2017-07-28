## O Pluginu

## INSTALACE PLUGINU

## SLOŽKY A SOUBORY PLUGINU
Hlavní složka pluginu se nachází v **/plugins/tv_tower** . V této složce se nachází soubory jak pro administraci pluginu tak i pro 'frontend' výstup.

- **tv_tower** _(hlavní složka pluginu)_
   - **admin** _(administrace pluginu)_
      - **ajax**  _(admin - soubory při volání ajax)_
      - **include** _(admin - vložené soubory přes php funkci `include` , `include_once` , `require` , `require_once`)_
      - **js** _(admin - jquery a javascripty)_
      - **lang**  _(admin - jazykové soubory)_
      - **template**  _(admin - šablony)_

      tvtower.php _(admin - hlavní php soubor)_

   - **ajax**  _(frontend - soubory při volání ajax)_

       selectchannel.php _(načtení dat pro `select` při výběru vysílačů v průvodci 'wizard')_

       selectchannel2.php _(načtení vybraných kanálů ze `select` a výstup do tabulky)_

   - **assets**  _(frontend složka)_
      - **css** _(css styly)_ 

          style.css _(css použité ve frontend výstupu)_

      - **img** _(obecné obrázky)_ 
      - **js** _(jquery a javascripty)_

          script.js _(scripty použité ve frontend výstupu)_

   - **help**  _(administrace - nápověda pluginu)_

       help_cs.ini _(admin - čeština)_

       help_en.ini _(admin - angličtina)_

   - **lang**  _(frontend - jazykové soubory)_

       cs.ini _(čeština)_

       en.ini _(angličtina)_

   - **template**  _(frontend - šablony pro plugin)_

   function.php _(frontend - php funkce)_

   install.php _(admin - instalace pluginu)_

   tvtower.php _(frontend - hlavní php soubor)_

   uninstall.php _(admin - odinstalace pluginu)_

   update.php _(admin - update pluginu)_

## BLOKOVÉ SCHÉMA FUNKCE PLUGINU

![TEXT](https://www.bluesat.cz/_files/bluesat/logo-bluesat.png)