# ACP - Admin Control Panel
## Obecná nastavení

### Social Media Settigns
* Vytvořit náhled na základě změn v nastavení. ( Nyní náhled ikon funguje až po uložení a po znovunačtení stránky v ACP)

### Údržba
Bylo by vhodné změnit celý systém pro update systému. S použitými php scripty nelze mazat složky a soubory, které nejsou potřebné.

## Pluginy 

### Register Form
Moc nechápu funkcionalitu tohoto pluginu. Nutné prozkoumat

Při předběžném prozkoumání se mi nelíbí:
1. Po aktivaci pluginu, lze zobrazit stránku pro registraci a přihlášení tím, že vytvoříme stránku bez obsahu a v nastavení stránky ' Grid ' aktivujeme zobrazení Registračního Formuláře. 

### Social Buttons
* Změnit grafickou podobu ikon
* Vytvořit aktivaci ikon pomocí `radio button`
  - nyní se aktivuje zobrazení ikon v nastavení pomocí zadání URL k jednotlivé ikoně.

### Register Form
**Přidat nové funkce**
* Nyní lze odesílat maily pouze pro vybrané skupiny. Vytvořit odesílání mailu pro jednotlivé uživatele.
* Bylo by zajímavé vytvořit Drag & drop email builder pro tvorbu mailových šablon
* Vytvořit editaci jednotlivých mailových šablon
* Přidat aumatické odesílání mailů podle dne a času

**Vylepšení**
* Zlepšit statistiku odesílání mailů. Nyní je statistika velmi obecná.
* Rozšířit zkrácené kódy

### XML SEO Sitemap
Propracovat generování odkazů do sitemap.xml. V současné době se do souboru generují i následující odkazy:
* 404 - pokud vytvoříme vlastní stránku 404 a použijeme ji v nastavení sítě, tak tato stránka je viditelná v sitemap.xml. V sitemap.xml není viditelný základní soubor pro 404 tj. 404.php v dané šabloně. 
* v sitemap.xml jsou odkazy na stránky jednotlivých pluginů i přesto, že je plugin aktivní pouze například pro skupinu administrátor. V podstatě by měly být odkazy dostupné v sitemap.xml jen pro skupinu guest

Vzhledem k tomu, že zatím nevím univerzální systém jak označit vytvořené stránky, aby se nezobrazovali v sitemap.xml, napadá mě že by šlo přidat nové nastavní ke stránce pro zobrazení v sitemap.xml


# Tamplate ( Šablony )
### Tisk
Doplnit css style pro tisk. 
