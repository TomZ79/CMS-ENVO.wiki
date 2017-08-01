## O Pluginu
Plugin umožňuje vkládat vysílače, kanály vysílačů a programy kanálů do databáze a následně vytvořit frontend výstup do webové sítě. Plugin má jak administrační rozhraní tak i frontend výstup.

## INSTALACE PLUGINU
Po instalaci pluginu není plugin dostupný ve frontend rozhraní pro žádnou uživatelskou skupinu ani pro superadministrátora. Přístup k pluginu musíme nastavit pro každou uživatelskou skupinu.

Instalaci pluginu zajišťuje soubor [_tv_tower/install.php_](https://github.com/BluesatKV/CMS-ENVO/blob/master/plugins/tv_tower/install.php).

V rámci instalace pluginu se nejdříve zapíší základní data o pluginu do tabulky `DB_PREFIX . plugins` , `DB_PREFIX . pluginhooks` , `DB_PREFIX . setting` , `DB_PREFIX . usergroup` a pokud vytváříme kategorii v pluginu tak i do tabulky  `DB_PREFIX . categories`

***

**Popis zadávaných dat o pluginu do tabulek**

**1. `DB_PREFIX . plugins`**

Zdrojový kód:

```
// EN: Insert data to table 'plugins' about this plugin
// CZ: Zápis dat do tabulky 'plugins' o tomto pluginu
$jakdb->query('INSERT INTO ' . DB_PREFIX . 'plugins (`id`, `name`, `description`, `active`, `access`, `pluginorder`, `pluginpath`, `phpcode`, `phpcodeadmin`, `sidenavhtml`, `usergroup`, `uninstallfile`, `pluginversion`, `time`) VALUES (NULL, "Tv_tower", "TV Tower", 1, ' . JAK_USERID . ', 1, "tv_tower", "require_once APP_PATH.\'plugins/tv_tower/tvtower.php\';", "if ($page == \'tv-tower\') {
require_once APP_PATH.\'plugins/tv_tower/admin/tvtower.php\';
$JAK_PROVED = 1;
$checkp = 1;
}", "../plugins/tv_tower/admin/template/tt_nav.php", "tvtower", "uninstall.php", "1.0", NOW())');
```

Rozbor zdrojového kódu:

`id   = automaticky generováno databází` - ID pluginu

`name = Tv_tower` - Jméno pluginu

`description = TV Tower` - Popis pluginu

`active`

`access`

`pluginorder`

`pluginpath = tv_tower` - složka pluginu ve složce '_plugins_'

`phpcode = require_once APP_PATH.'plugins/tv_tower/tvtower.php';` - php soubor, který zpracovává data pro frontend

`phpcodeadmin = if ($page == 'tv-tower') {require_once APP_PATH.'plugins/tv_tower/admin/tvtower.php'; $JAK_PROVED = 1; $checkp = 1;}"` - php soubor, který zpracovává data pro administrační rozhraní

`sidenavhtml = ../plugins/tv_tower/admin/template/tt_nav.php` - php soubor s navigačním menu pro administrační rozhraní

`usergroup = tvtower`

`uninstallfile = uninstall.php` - odinstalační soubor

`pluginversion = 1.0` - verze pluginu

`time = NOW()` - čas instalace pluginu

**2. `DB_PREFIX . pluginhooks`**

Do této tabulky zapisujeme data o tzv. hooky pro tento plugin

**3. `DB_PREFIX . setting`**

Do této tabulky zapisujeme data o nastavení pluginu

**4. `DB_PREFIX . usergroup`**

V této tabulce vytvoříme sloupec `tvtower`. Do tohoto sloupce zapisujeme hodnotu `0 OR 1` , která nám určuje která uživatelská skupina má přístup k tomuto pluginu.

**5. `DB_PREFIX . categories`**

Do této tabulky zapisujeme data o vytvoření kategorie k pluginu. Kategorie má sloupec `pluginid`. Pokud má kategorie svoje ID pluginu tak pokud je `id > 0` tak indexová stránka toto ID načte a na základě tohoto ID přečte `phpcode` pluginu v tabulce `DB_PREFIX . plugins` a spustí php soubor pro zpracování frontend dat.

***

Po základním zápisu dat do tabulek se spouští vytvoření tabulek a zápisů dat do tabulek, které potřebujeme pro práci s tímto pluginem.

**Popis vytvořených tabulek při instalaci pluginu**

* `DB_PREFIX . tvtowertvtower`  - tabulka pro zápis vysílačů
* `DB_PREFIX . tvtowertvchannel`  - tabulka pro zápis kanálů
* `DB_PREFIX . tvtowertvprogram`  - tabulka pro zápis programů
* `DB_PREFIX . tvtowersidtv`  - tabulka pro zápis SID televizních programů
* `DB_PREFIX . tvtowersidr`  - tabulka pro zápis SID rozhlasových programů
* `DB_PREFIX . tvtowersids`  - tabulka pro zápis SID ostatních služeb
* `DB_PREFIX . tvtoweronid`  - tabulka pro zápis ONID original network id
* `DB_PREFIX . tvtowernid`  - tabulka pro zápis NID network id

## ODINSTALACE PLUGINU
Odinstalaci pluginu zajišťuje soubor [_tv_tower/uninstall.php_](https://github.com/BluesatKV/CMS-ENVO/blob/master/plugins/tv_tower/uninstall.php).

## SLOŽKY A SOUBORY PLUGINU
Hlavní složka pluginu se nachází v [**/plugins/tv_tower**](https://github.com/BluesatKV/CMS-ENVO/tree/master/plugins/tv_tower). V této složce se nachází soubory jak pro administraci pluginu tak i pro 'frontend' výstup.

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

## FUNKCE PLUGINU - ADMINISTRACE 

Zpracování je na základě parsování URL adresy a následného zpracování přes `case`

1. CMS parsuje url adresu a jednotlivé hodnoty uloží do proměných `$page, $page1, $page2, $page3, $page4, $page5, $page6`
2. Na základě hodnoty v proměných dochází ke zpracování. Hlavní soubor pro zpracování je [_tv_tower/admin/tvtower.php_](https://github.com/BluesatKV/CMS-ENVO/blob/master/plugins/tv_tower/admin/tvtower.php)

**Příklad**

URL: index.php?p=tv-tower&amp;sp=tvprogram

Parsování: `$page = tv-tower` , `$page1 = tvprogram`

Soubor pro zpracování: [_tv_tower/admin/tvtower.php_](https://github.com/BluesatKV/CMS-ENVO/blob/master/plugins/tv_tower/admin/tvtower.php)

Case 'tvprogram':

```
// EN: Getting all the data about programs of the TV Channel
// CZ: Získání všech dat o programech televizního kanálu vysílače
$JAK_TVPROGRAM_ALL = envo_get_tvprogram('', $envotable2);

// EN: Getting the data about the TV Tower
// CZ: Získání dat o televizním vysílači
$JAK_TVTOWER_ALL = envo_get_tvtower_info($envotable1);

// EN: Getting the data about the channels of TV Tower
// CZ: Získání dat o kanálech televizního vysílače
$JAK_TVCHANNEL_ALL = envo_get_tvchannel_info($envotable);

// EN: Title and Description
// CZ: Titulek a Popis
$SECTION_TITLE = $tltt["tt_sec_title"]["ttt7"];
$SECTION_DESC  = $tltt["tt_sec_desc"]["ttd7"];

// EN: Load the php template
// CZ: Načtení php template (šablony)
$plugin_template = 'plugins/tv_tower/admin/template/tt_program.php';
```

## FUNKCE PLUGINU - FRONTEND

Zpracování je na základě parsování URL adresy a následného zpracování přes `case`

1. CMS parsuje url adresu a jednotlivé hodnoty uloží do proměných `$page, $page1, $page2, $page3, $page4, $page5, $page6`
2. Na základě hodnoty v proměných dochází ke zpracování. Hlavní soubor pro zpracování je [_tv_tower/tvtower.php_](https://github.com/BluesatKV/CMS-ENVO/blob/master/plugins/tv_tower/tvtower.php)

**Příklad**

URL: index.php?p=tv-tower&amp;sp=wizard NEBO /tv-tower/wizard

Parsování: `$page = tv-tower` , `$page1 = wizard`

Soubor pro zpracování: [_tv_tower/tvtower.php_](https://github.com/BluesatKV/CMS-ENVO/blob/master/plugins/tv_tower/tvtower.php)

Case 'wizard':

```
// WIZARD

// EN: Set data for the frontend page - Title and other ...
// CZ: Nastavení dat pro frontend stránku - Titulek a další ...
$PAGE_TITLE = $JAK_SETTING_VAL["tvtowerwizardtitle"];

// EN: Load the php template
// CZ: Načtení php template (šablony)
$pluginbasic_template = 'plugins/tv_tower/template/tvtower_wizard.php';
$pluginsite_template  = 'template/' . ENVO_TEMPLATE . '/plugintemplate/tv_tower/tvtower_wizard.php';

if (file_exists($pluginsite_template)) {
$plugin_template = $pluginsite_template;
} else {
$plugin_template = $pluginbasic_template;
}
```

Fronted výstup používá i načtení hodnot do proměných pro všechny stránky. Sekce je označena 

```
// -------- DATA FOR ALL FRONTEND PAGES --------
// -------- DATA PRO VŠECHNY FRONTEND STRÁNKY --------
```

Takže stránka 'wizard' získává data jak pro všechny stránky tak i z `case`

## TISKOVÉ VÝSTUPY Z PLUGINU
Tiskové výstupy z pluginu zajišťuje php plugin **mPDF** . Hlavní složka pro případné ukládání exportovaných souborů je [**/_files/export**](https://github.com/BluesatKV/CMS-ENVO/tree/master/_files/export). 

PDF využívá následující výstupy:

* 
