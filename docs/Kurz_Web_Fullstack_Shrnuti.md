**Kurz_Web_Fullstack_Shrnuti**

Tento dokument slouží jako konsolidovaná technická reference kurzu Web Fullstack. Obsah je uspořádán podle logických technologických vrstev s důrazem na architekturu a osvědčené postupy.

1\. Frontend: Struktura a prezentace (HTML5 & CSS3)

Základní principy

- **Sémantika nad prezentací:** HTML5 značky (např. \<header\>, \<main\>, \<footer\>) definují význam a strukturu, nikoliv vzhled.

- **Separation of Concerns:** Důsledné oddělení obsahu (HTML), vzhledu (CSS) a logiky (JS).

- **Box Model:** Základní koncept výpočtu rozměrů elementu zahrnující obsah, padding, border a margin.

Klíčové technologie a dovednosti

- **HTML5:** Tvorba sémantických struktur, formulářů pro sběr dat, tabulek a integrace multimédií.

- **CSS3:** Adresování prvků pomocí selektorů, správa specificity (váhy pravidel) a dědičnosti.

- **Layout:** Pozicování prvků, práce s blokovými a řádkovými elementy a využívání relativních i absolutních jednotek.

- **Projektová architektura:** Organizace souborů v rámci vícestránkového webu, používání relativních cest a iterativní vývoj od kostry po finální design.

2\. Programování a klientská logika (JavaScript)

Jádro jazyka a data

- **Základy:** Proměnné (let, const), datové typy, typová konverze a moderní Template strings.

- **Kolekce a iterace:** Práce s poli (Arrays), cykly (for, while, forEach) a matematický objekt Math pro precizní výpočty.

- **Objekty:** Modelování komplexních datových struktur pro lepší udržitelnost kódu.

Interaktivita a DOM

- **DOM (Document Object Model):** Programové načítání, vytváření a úprava HTML elementů a jejich stylů.

- **Event Handling:** Reakce na uživatelské podněty (kliknutí, scrollování, dropdowny) pomocí event listenerů.

- **Modularita:** Zapouzdření logiky do funkcí s jasnou sémantikou názvů.

3\. Asynchronní operace a komunikace (API)

- **Asynchronní JS:** Využití syntaxe async/await pro neblokující komunikaci se servery.

- **API integrace:** Konzumace dat z externích služeb a tvorba vlastních koncových bodů (endpoints).

- **Robustnost:** Povinné ošetření chyb pomocí bloků try/catch/finally a vizuální zpětná vazba uživateli (loading states).

4\. Backend a datová perzistence

Serverová vrstva (Node.js & EJS)

- **Runtime:** Node.js jako motor pro serverovou logiku a práce v terminálu.

- **Server-Side Rendering (SSR):** Šablonovací systém EJS pro dynamické generování HTML a modularizaci stránek pomocí tzv. partials.

- **Middleware:** Systémové funkce pro řízení toku aplikace, autorizaci a centralizované ošetření chyb.

Databáze (PostgreSQL & SQL)

- **Relační model:** Návrh schémat, normalizace dat a propojování tabulek pomocí JOINs.

- **CRUD operace:** Implementace kompletního toku dat (Create, Read, Update, Delete) mezi UI a DB.

- **Bezpečnost:** Používání proměnných prostředí (.env) pro ochranu citlivých údajů a hashování hesel před uložením (princip Plaintext-Zero).

5\. Bezpečnost a správa uživatelů

- **Autentizace a Autorizace:** Registrace, přihlašování a ochrana přístupu k chráněným zdrojům.

- **Session Management:** Udržování stavu přihlášení mezi HTTP požadavky.

- **Externí Autentizace:** Implementace OAuth 2.0 (Google Login).

6\. Tooling a Deployment

- **Git & GitHub:** Správa verzí, atomické commity, větvení (branching) a řešení konfliktů.

- **AI asistence:** Využití editoru Cursor a AI modelů pro zefektivnění psaní kódu.

- **Produkce:** Nasazení (deployment) aplikací na cloudové platformy (např. Vercel) a správa AI modelů pomocí unikátních ID.

Mapa kurzu

Logická návaznost a pořadí studia

1.  **Základy (HTML/CSS):** Absolutní základ. Bez pochopení struktury a Box modelu nelze pokračovat dále.

2.  **Klientská logika (JS):** Dodává webu život. Nutné pro pochopení asynchronity a DOM manipulace.

3.  **Verzování (Git):** Doporučeno zavést co nejdříve pro správu postupu v dalších projektech.

4.  **Backend & SSR (Node.js/EJS):** Přechod od statických souborů k dynamickému generování obsahu na serveru.

5.  **Data & Bezpečnost (SQL/Auth):** Pokročilá fáze, kde se aplikace stává robustním systémem schopným pamatovat si uživatele.

6.  **Fullstack integrace & Deployment:** Finální fáze propojující vše do veřejně dostupného produktu.

Rozdělení náročnosti

- **Základní vrstva:** HTML5, CSS3, JS (proměnné, funkce, DOM), Git.

- **Pokročilá vrstva:** Asynchronní JS, SQL (JOINs), Middleware, Autentizace, tvorba vlastních API a integrace AI.

Nejpoužívanější znalosti v praxi

Při běžném vývoji jsou nejkritičtějšími dovednostmi **manipulace s DOMem**, realizace **CRUD operací** skrze API, práce s **verzovacím systémem Git** a důsledné **ošetřování chybových stavů** pro zajištění stability aplikace.

Základy webových technologií a HTML

Stručná charakteristika

Tato část kurzu se věnuje úvodu do světa webového vývoje, vysvětlení rolí front-endu a back-endu a praktickému osvojení jazyka HTML. Student se učí vytvářet strukturovaný obsah webu, od základní typografie a odkazů až po komplexní prvky, jako jsou formuláře, tabulky a multimédia, s důrazem na moderní vývojové nástroje a AI asistenci.

Hlavní znalosti

- **Architektura webu:** Rozlišení mezi front-endem a back-endem a pochopení základních technologií.

- **HTML5 Sémantika:** Použití sémantických značek pro definici layoutu a struktury stránky.

- **Typografie a text:** Formátování textu, práce se seznamy a typografickými pravidly.

- **Multimédia:** Integrace obrázků a dalších médií do webového dokumentu.

- **Interaktivní prvky:** Tvorba odkazů, vícestránkových struktur a komplexních formulářů.

- **Data:** Organizace informací pomocí tabulek.

- **Tooling:** Práce v editoru Cursor, využití AI při kódování a diagnostika pomocí developerské konzole.

Co bych měl po této části umět

- Nastavit první HTML projekt a pracovat s editorem kódu.

- Vytvořit logicky strukturovaný vícestránkový web s funkční navigací.

- Správně aplikovat sémantické značky pro lepší přístupnost a SEO.

- Sestavit formuláře pro sběr uživatelských dat.

- Používat vývojářské nástroje prohlížeče k ladění a inspekci kódu.

- Efektivně využívat AI nástroje pro urychlení tvorby webu.

Jak toto téma souvisí s ostatními

- **Navazuje na:** Základní pochopení fungování internetu a práce s počítačem.

- **Co využívá:** IDE (Cursor) a webové prohlížeče jako runtime prostředí.

- **Kde se používá dále:** HTML tvoří nezbytnou kostru pro stylování pomocí **CSS** a interaktivitu zajišťovanou **JavaScriptem**. Na sémantiku a formuláře později navazuje back-end při zpracování odeslaných dat.

Typické použití v projektu

- Definice informační architektury webu.

- Tvorba navigačních menu a vícestránkových systémů.

- Sestavování kontaktních, registračních nebo přihlašovacích formulářů.

- Prezentace strukturovaných dat v tabulkách nebo seznamech.

Důležité konvence a doporučení

- **Sémantika nad prezentací:** Upřednostňování sémantických značek (např. \<header\>, \<main\>, \<footer\>) před obecnými kontejnery pro definici layoutu.

- **Oddělení odpovědnosti:** HTML slouží výhradně pro definici obsahu a struktury.

- **Dokumentace a čitelnost:** Používání komentářů v kódu pro lepší orientaci v projektu.

- **Struktura projektu:** Správné organizování souborů v rámci vícestránkového webu.

Nejdůležitější myšlenky

HTML není jen o zobrazení textu, ale o definici významu a struktury informací (sémantice). Správně navržený HTML dokument tvoří stabilní základ pro veškeré další technologie (CSS, JS, Back-end) a moderní workflow vývojáře se dnes neobejde bez aktivního využívání AI asistence a diagnostických nástrojů v prohlížeči.

Základy CSS (Kaskádové styly)

Stručná charakteristika

Tato část kurzu se zaměřuje na vizuální prezentaci webových stránek a oddělení obsahu od vzhledu. Student se naučí, jak pomocí CSS definovat barvy, typografii a rozvržení prvků (layout), a pochopí klíčové mechanismy, které určují, jak se styly na elementy aplikují a jak se dědí.

Hlavní znalosti

- **Propojování:** Způsoby integrace CSS do HTML dokumentu.

- **Adresování prvků:** Práce se selektory pro cílení na konkrétní elementy a využití komentářů pro organizaci kódu.

- **Hierarchie a pravidla:** Pochopení specificity (váhy) selektorů a principu dědičnosti vlastností v DOM stromu.

- **Vizuální parametry:** Práce s barvami a komplexní nastavení typografie a textu.

- **Box Model:** Základní koncept okrajů (margin), výplní (padding), rámečků (border) a rozměrů obsahu.

- **Layout a proud dokumentu:** Rozlišení mezi blokovými a řádkovými elementy a techniky pozicování.

- **Metrika:** Používání různých typů jednotek v CSS (absolutní i relativní).

Co bych měl po této části umět

- Efektivně propojit externí styly s HTML strukturou.

- Psát přehledné a dobře komentované CSS s využitím správných selektorů.

- Řešit konflikty v pravidlech díky znalosti specificity a dědičnosti.

- Navrhovat vzhled textu a pracovat s barevnými schématy.

- Vytvářet rozvržení stránky pomocí Box modelu a správného zobrazení elementů (block vs. inline).

- Přesně umísťovat prvky na stránce pomocí různých technik pozicování a vhodně zvolených jednotek.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Přímo navazuje na **HTML**, kterému dodává vizuální podobu.

- **Co využívá:** Využívá strukturu DOM vytvořenou v HTML jako adresář pro své selektory.

- **Kde se používá dále:** Je nezbytným předpokladem pro pokročilý **responsive design**, moderní layouty (Flexbox, Grid) a jakýkoliv front-endový framework.

Typické použití v projektu

- Tvorba vizuální identity webu (barvy, fonty).

- Definice prostorového uspořádání prvků (layoutu) a navigace.

- Styling interaktivních prvků, jako jsou tlačítka a formulářová pole.

Důležité konvence a doporučení

- **Struktura kódu:** Důraz na používání komentářů pro udržení přehlednosti v CSS souborech.

- **Správa priorit:** Pochopení specificity je klíčové pro předvídatelné chování stylů a předcházení chybám v přepisování pravidel.

- **Box Model:** Správné počítání rozměrů elementu zahrnující margin, border a padding.

- **Typy elementů:** Respektování přirozeného chování blokových a řádkových prvků při návrhu designu.

Nejdůležitější myšlenky

CSS transformuje sémantický HTML kód do uživatelsky přívětivého rozhraní. Základem úspěšného stylování je pochopení toho, jak prohlížeč interpretuje váhu selektorů (specificita), jak se vlastnosti šíří strukturou (dědičnost) a jak každý prvek zabírá místo v prostoru (Box model). Správná volba jednotek a technik pozicování je pak klíčem k preciznímu a funkčnímu layoutu.

Praktický projekt: Realizace webové prezentace

Stručná charakteristika

Tato část kurzu je zaměřena na **praktickou aplikaci a syntézu** dříve nabytých znalostí HTML a CSS. Student prochází procesem tvorby uceleného projektu, který je rozdělen do šesti logických a na sebe navazujících částí, směřujících k vytvoření kompletního vícestránkového webu.

Hlavní znalosti

- **Projektová architektura:** Organizace souborů a složek v rámci komplexnějšího webu.

- **Iterativní vývoj:** Postupné budování stránek od základní struktury po finální vizuální podobu v několika etapách.

- **Integrované kódování:** Současné využití sémantického HTML a pokročilého stylování CSS v reálném scénáři.

- **Workflow:** Práce na samostatných částech projektu, které tvoří jeden funkční celek.

Co bych měl po této části umět

- Samostatně naplánovat a **realizovat vícestránkový web** od nuly.

- Efektivně organizovat kód a související assety (obrázky, styly) tak, aby byl projekt udržitelný.

- Prakticky aplikovat teoretické koncepty (layout, typografie, box model) na konkrétní zadání.

- Udržet konzistentní design a strukturu napříč celým projektem.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Přímo aplikuje poznatky z modulů **HTML** (struktura) a **CSS** (vzhled).

- **Co využívá:** Editory kódu, AI asistenci a vývojářské nástroje prohlížeče pro ladění projektu.

- **Kde se používá dále:** Hotový projekt slouží jako základ pro budoucí nasazení na hosting nebo jako podklad pro přidávání interaktivity pomocí **JavaScriptu**.

Typické použití v projektu

- Vytvoření produkční verze webové stránky (např. portfolio, firemní prezentace).

- Sestavení funkčního prototypu pro klienta.

Důležité konvence a doporučení

- **Modulární přístup:** Rozdělení práce do menších, ohraničených celků (fází projektu).

- **Struktura:** Důsledné oddělování HTML obsahu a CSS stylů do dedikovaných souborů.

- **Navigace:** Správné používání relativních cest při propojování jednotlivých stránek projektu.

- **Čistota kódu:** Dodržování jednotného formátování a sémantiky pro snadnější úpravy v dalších fázích vývoje.

Nejdůležitější myšlenky

Samostatný projekt je klíčovým mostem mezi teoretickým pochopením syntaxe a schopností skutečně **vytvořit funkční produkt**. Úspěch spočívá v dodržování správné struktury projektu a v postupném, iterativním vylepšování webu od základní kostry až po detailní stylování.

Základní struktura a propojení webových technologií

Stručná charakteristika

Tato část kurzu se zaměřuje na fundamentální architekturu webového projektu a princip **oddělení zodpovědností** (Separation of Concerns). Student se seznamuje s tím, jak spolu koexistují a jak jsou propojeny tři základní pilíře webu: HTML pro strukturu, CSS pro vzhled a JavaScript pro logiku.

Hlavní znalosti

- **Svatá trojice webu:** Role souborů .html (struktura), .css (prezentace) a .js (interaktivita).

- **Organizace projektu:** Standardní pojmenování výchozích souborů (index.html, style.css, script.js) a jejich správa v rámci jednoho adresáře.

- **Propojování zdrojů:** Mechanismus, jakým HTML dokument referencuje externí styly a skripty.

- **Souborový systém:** Práce s velikostmi souborů a jejich typy v rámci vývojového prostředí.

Co bych měl po této části umět

- Vytvořit a správně strukturovat **základní adresář webového projektu**.

- Propojit HTML dokument s externím CSS souborem pro stylování a JavaScriptovým souborem pro logiku.

- Rozlišit, do kterého souboru patří konkrétní část kódu na základě jeho účelu.

- Základní orientaci v projektových souborech a jejich metadatech (velikost, název).

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Úvod do webových technologií a práce s editorem.

- **Co využívá:** Souborový systém a prohlížeč pro interpretaci propojených souborů.

- **Kde se používá dále:** Je nezbytným základem pro jakýkoliv další rozvoj v HTML, CSS i JavaScriptu. Tato struktura zůstává v základu stejná i u pokročilých frameworků.

Typické použití v projektu

- **Initialization (inicializace):** První krok při zakládání jakékoliv webové stránky nebo aplikace.

- **Frontend architektura:** Definice základního skeletonu aplikace, na který se nabalují další funkce.

Důležité konvence a doporučení

- **Standardní názvosloví:** Hlavní vstupní bod webu se vždy jmenuje index.html.

- **Oddělení kódu:** Striktní umisťování CSS do souborů .css a JS do souborů .js; vyvarování se psaní stylů a skriptů přímo do HTML dokumentu pro lepší udržitelnost.

- **Relativní cesty:** Používání správných odkazů mezi soubory v rámci jedné složky projektu.

Nejdůležitější myšlenky

Základem profesionálního webového vývoje je **přehledná organizace souborů** a striktní oddělení obsahu, vzhledu a chování. Funkční celek vzniká až správným propojením index.html, style.css a script.js v rámci jednoho projektového adresáře.

Úvod do JavaScriptu a manipulace s DOMem

Stručná charakteristika

Tento tematický celek uvádí studenty do programovacího jazyka JavaScript jakožto nástroje pro přidávání interaktivity a dynamiky do webových stránek. Zaměřuje se na základní syntaktické konstrukce, práci s daty a první kroky v ovládání HTML struktury a CSS stylů přímo z kódu.

Hlavní znalosti

- **Základy jazyka:** Definice proměnných a konstant, práce s komentáři a výpis do vývojářské konzole.

- **Datová vrstva:** Přehled základních datových typů, jejich zjišťování a techniky převodu (typová konverze).

- **Práce s textem:** Moderní formátování řetězců pomocí Template strings.

- **Interakce:** Získávání jednoduchých vstupů od uživatele pomocí funkce prompt.

- **DOM (Document Object Model):** Metody pro načítání HTML elementů, dynamické vytváření nových tagů a jejich vkládání do stránky.

- **Dynamický styling:** Programová změna CSS vlastností elementů.

Co bych měl po této části umět

- Správně integrovat JavaScript do HTML dokumentu.

- Deklarovat data pomocí let a const a pracovat s různými datovými typy.

- Efektivně využívat konzoli prohlížeče pro ladění a výpis informací.

- Vyhledat konkrétní prvky na stránce a změnit jejich obsah nebo vzhled.

- Programově generovat nové části webového rozhraní.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Přímo staví na znalosti **HTML** (pro adresování tagů) a **CSS** (pro jejich ovlivňování).

- **Co využívá:** Využívá prohlížeč jako runtime prostředí a jeho vývojářské nástroje pro diagnostiku.

- **Kde se používá dále:** Tvoří nezbytný základ pro studium **podmínek, cyklů, funkcí** a později pro pokročilé koncepty jako asynchronní programování nebo moderní JS frameworky.

Typické použití v projektu

- Reakce na uživatelské vstupy a jednoduchá validace dat.

- Dynamické úpravy layoutu (např. přepínání tmavého režimu, skrývání menu).

- Generování výpisů a seznamů z proměnných přímo do HTML struktury.

Důležité konvence a doporučení

- **Externí skripty:** Upřednostňování napojení JS skrze externí soubory před psaním kódu přímo do HTML.

- **Typová kontrola:** Důsledné ověřování a převádění datových typů při práci se vstupy.

- **Moderní syntaxe:** Využívání Template strings pro lepší čitelnost kódu při spojování textu a proměnných.

- **Organizace:** Jasné oddělení deklarace dat, logiky a manipulace s UI.

Nejdůležitější myšlenky

JavaScript mění statický dokument na interaktivní aplikaci. Klíčem k úspěchu je pochopení, že kód neexistuje izolovaně, ale skrze DOM neustále manipuluje s již existující strukturou (HTML) a vzhledem (CSS). Správná práce s proměnnými, datovými typy a čistý zápis pomocí moderních prvků jazyka tvoří základ pro veškerý další vývoj.

Logika, funkce a události v JavaScriptu

Stručná charakteristika

Tato část kurzu se zaměřuje na **řízení toku programu** pomocí podmínek a logických operátorů. Student se učí, jak psát znovupoužitelný kód pomocí **funkcí** a jak zajistit interaktivitu webu skrze **události v prohlížeči**.

Hlavní znalosti

- **Řízení toku:** Práce s podmínkami if, else if, else a používání **ternárního operátoru** pro stručný zápis.

- **Booleovská logika:** Rozlišení mezi absolutní pravdou/nepravdou a konceptem **truthy a falsy** hodnot.

- **Logické operátory:** Nástroje pro skládání a negování podmínek.

- **Modularita:** Definice a volání **funkcí** pro zapouzdření logiky.

- **Interaktivita:** Mechanismus **událostí (events)**, které umožňují skriptům reagovat na akce uživatele v prostředí prohlížeče.

Co bych měl po této části umět

- Vytvářet větvený kód, který se rozhoduje na základě vstupních dat.

- Efektivně využívat logické operátory a zkrácené zápisy podmínek.

- Identifikovat, jak se různé datové typy chovají v logickém kontextu (truthy/falsy).

- Psát **funkce**, které izolují specifické úlohy a zvyšují čitelnost kódu.

- Propojit JavaScript s uživatelským rozhraním pomocí **event listenerů**.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Přímo využívá předchozí znalosti proměnných, datových typů a základní manipulace s DOM.

- **Co využívá:** Využívá **API prohlížeče** pro detekci interakcí (kliknutí, psaní).

- **Kde se používá dále:** Je to nezbytný stavební kámen pro práci s poli, cykly, asynchronním programováním a vývoj v moderních komponentových frameworcích.

Typické použití v projektu

- **Validace formulářů:** Kontrola, zda jsou pole vyplněna správně před odesláním.

- **Interaktivní komponenty:** Rozbalovací menu, modální okna nebo přepínače filtrů, které reagují na kliknutí.

- **Aplikační logika:** Výpočty a transformace dat uvnitř funkcí na základě stavu aplikace.

Důležité konvence a doporučení

- **Sémantika funkcí:** Funkce by měly mít jasné názvy odpovídající jejich činnosti.

- **Zjednodušování logiky:** Využívání **ternárního operátoru** a logických operátorů pro čistší a čitelnější kód.

- **Znalost implicitních převodů:** Pochopení, které hodnoty (jako 0, prázdný řetězec nebo null) jsou považovány za **falsy**, je kritické pro předcházení logickým chybám.

- **Event handling:** Správné navázání logiky na události probíhající v DOM stromu.

Nejdůležitější myšlenky

Programování webu se v této fázi mění z prostého vypisování dat na **tvorbu inteligentních systémů**, které dokážou vyhodnocovat situace (podmínky), opakovat procesy (funkce) a okamžitě reagovat na podněty zvenčí (události). Pochopení **truthy/falsy** logiky a efektivní strukturování kódu do funkcí je základem pro psaní profesionálních a udržitelných aplikací.

Pole, cykly a práce s daty v JavaScriptu

Stručná charakteristika

Tato část kurzu se věnuje efektivnímu zpracování kolekcí dat a automatizaci opakujících se úloh. Zaměřuje se na datovou strukturu pole, různé mechanismy iterace (cykly) a matematické operace, které jsou nezbytné pro dynamickou manipulaci s obsahem webové stránky a hromadné zpracování informací.

Hlavní znalosti

- **Datová struktura Pole (Arrays):** Definice, práce s indexy a základní manipulace s datovými sadami.

- **Metody polí:** Použití vestavěných funkcí pro transformaci dat a využití vysokoúrovňových funkcí.

- **Mechanismy opakování (Cykly):** Praktické nasazení cyklů for, while a specifického iteračního protokolu forEach.

- **Hromadný přístup k DOMu:** Techniky výběru více HTML elementů najednou pro jejich společné ovlivňování.

- **Objekt Math:** Využití vestavěných matematických funkcí a metod pro zaokrouhlování číselných hodnot.

Co bych měl po této části umět

- Ukládat související data do polí a přistupovat k jejich jednotlivým prvkům.

- Aplikovat metody polí pro efektivní úpravu a filtrování kolekcí dat.

- Zvolit a implementovat správný typ cyklu pro konkrétní programátorskou úlohu.

- Hromadně manipulovat s větším množstvím HTML tagů v rámci jedné operace.

- Provádět komplexnější výpočty a ošetřovat přesnost čísel pomocí objektu Math.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Přímo využívá základní syntaxi JavaScriptu, proměnné a znalost DOM stromu.

- **Co využívá:** Funkce (jako parametry u vysokoúrovňových metod polí) a selektory z HTML/CSS pro výběr prvků.

- **Kde se používá dále:** Je kritickým předpokladem pro zpracování odpovědí z API (pole objektů), práci s databázovými výsledky a generování komplexních UI komponent v moderních frameworcích.

Typické použití v projektu

- **Dynamické výpisy:** Generování seznamů produktů, článků nebo komentářů z datových struktur.

- **Hromadné operace:** Přidávání event listenerů nebo CSS tříd celé skupině prvků (např. všem tlačítkům v menu).

- **Statistické výpočty:** Zpracování číselných řad, výpočty průměrů nebo cenových hladin v nákupním košíku.

Důležité konvence a doporučení

- **Výběr cyklu:** Upřednostňování moderního a deklarativního přístupu pomocí forEach před klasickým for cyklem tam, kde je prioritou čitelnost.

- **Modularita dat:** Organizace souvisejících informací do polí místo vytváření mnoha samostatných proměnných.

- **Přesnost dat:** Důsledné používání metod zaokrouhlování při prezentaci číselných výsledků uživateli.

- **Hromadná manipulace:** Efektivní práce s více HTML tagy najednou pro minimalizaci opakujícího se kódu při práci s UI.

Nejdůležitější myšlenky

Zpracování dat v moderním vývoji stojí na schopnosti ovládat **kolekce (pole)** a efektivně je procházet pomocí **cyklů**. Přechod od manipulace s jednotlivými prvky k hromadnému zpracování dat a elementů, podpořený silnými nástroji objektu **Math**, umožňuje vytvářet aplikace, které jsou škálovatelné a dokáží dynamicky reagovat na libovolné množství informací

Objekty, asynchronní JavaScript a práce s API

Stručná charakteristika

Tato část kurzu se zaměřuje na pokročilejší práci s datovými strukturami v JavaScriptu a na komunikaci webové aplikace s vnějším světem. Vysvětluje principy objektově orientovaného přístupu v JS a přechod od synchronního kódu k asynchronnímu zpracování dat pomocí moderních API.

Hlavní znalosti

- **Objekty a komplexní data:** Práce s JS objekty a kombinování různých datových typů (např. pole objektů).

- **Asynchronní programování:** Rozdíl mezi synchronním a asynchronním vykonáváním kódu v JavaScriptu.

- **API (Application Programming Interface):** Teoretický úvod do toho, co je API a jak slouží k výměně dat mezi systémy.

- **Moderní asynchronní syntaxe:** Použití klíčových slov async a await pro přehledný zápis asynchronních operací.

- **Robustnost a chybovost:** Ošetření stavů pomocí bloků try, catch a finally při práci se síťovými požadavky.

Co bych měl po této části umět

- Definovat a manipulovat s komplexními datovými strukturami (objekty).

- Samostatně napojit webovou aplikaci na externí zdroj dat (např. údaje o zemích).

- Psát neblokující kód, který nezpůsobuje "zamrznutí" uživatelského rozhraní při čekání na server.

- Profesionálně ošetřit chyby vznikající při komunikaci s API (např. výpadek sítě nebo neexistující data).

- Zpracovat a vykreslit data získaná z API do struktury webové stránky.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Staví na základech **JavaScriptu**, funkcích a manipulaci s **DOMem**, které jsou nezbytné pro zobrazení stažených dat.

- **Co využívá:** Využívá dříve probranou logiku (podmínky, proměnné) pro zpracování odpovědí ze serveru.

- **Kde se používá dále:** Je kritickým předpokladem pro vývoj jakékoliv moderní aplikace napojené na databázi nebo backend a pro práci v jakémkoliv frontendovém frameworku (React, Vue).

Typické použití v projektu

- Načítání dynamického obsahu (seznamy produktů, uživatelské profily, aktuální počasí) bez nutnosti obnovovat celou stránku.

- Odesílání dat z formulářů na server ke zpracování.

- Práce s daty třetích stran (mapy, platební brány, sociální sítě).

Důležité konvence a doporučení

- **Async/Await:** Preferování srozumitelnější syntaxe async/await před složitým řetězením promissů.

- **Povinné ošetření chyb:** Každý asynchronní požadavek (např. fetch) by měl být uzavřen v bloku try/catch, aby aplikace nespadla při chybě na straně serveru.

- **Struktura dat:** Modelování dat do objektů pro lepší čitelnost a udržitelnost kódu.

- **Zpětná vazba:** Využívání bloku finally pro ukončení indikátorů načítání (loading state) bez ohledu na výsledek operace.

Nejdůležitější myšlenky

Moderní webová aplikace nežije izolovaně, ale neustále komunikuje s okolím. Schopnost pracovat s **asynchronním JavaScriptem** a **API** umožňuje vytvářet živé aplikace, které dynamicky reagují na data z reálného světa, zatímco správné používání **objektů** a **ošetření chyb** zajišťuje, že kód bude strukturovaný a spolehlivý i v nepředvídatelném prostředí sítě.

Praktické projekty: Interaktivita a UI prvky

Stručná charakteristika

Tato část kurzu je zaměřena na praktickou aplikaci JavaScriptu při tvorbě konkrétních interaktivních prvků uživatelského rozhraní. Studenti si skrze samostatné projekty osvojují schopnost reagovat na různé typy uživatelských vstupů a událostí, čímž statický web mění v dynamickou aplikaci.

Hlavní znalosti

- **Event Handling (Události):** Detailní práce s událostmi prohlížeče, zejména se sledováním **scrollování** stránky.

- **Interaktivní komponenty:** Logika tvorby a ovládání prvků typu **roletka (dropdown)** a mechanismy pro výběr prvků.

- **UI State Management:** Implementace a správa barevných schémat, konkrétně přepínání mezi **Light mode a Dark mode**.

- **Dynamické stylování:** Propojení logiky JavaScriptu s CSS třídami pro okamžitou vizuální odezvu v rozhraní.

Co bych měl po této části umět

- Implementovat funkce, které mění chování nebo vzhled prvků v závislosti na pozici **scrollu**.

- Vytvářet plně funkční a interaktivní **výběrové komponenty** a menu.

- Sestavit systém pro globální **změnu barevného režimu** webu (Dark mode).

- Samostatně vyřešit ucelenou programátorskou úlohu od zadání po funkční UI prvek.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Přímo aplikuje znalosti **JavaScriptových událostí**, funkcí a manipulace s **DOMem**.

- **Co využívá:** Využívá **CSS** pro definici vizuálních stavů (např. tmavý režim) a **HTML** jako strukturu, na kterou se interaktivita navazuje.

- **Kde se používá dále:** Tyto principy jsou základem pro tvorbu jakýchkoliv komplexních komponent v moderních front-endových frameworcích.

Typické použití v projektu

- **Navigace:** Menu, která se objevují nebo mění barvu při scrollování.

- **Uživatelské rozhraní:** Vlastní formulářové prvky a interaktivní menu.

- **Personalizace:** Nastavení vzhledu aplikace podle preferencí uživatele.

Důležité konvence a doporučení

- **Projektově orientovaný přístup:** Rozdělení vývoje do jasně definovaných mini-projektů pro lepší pochopení konkrétních technologií.

- **Čisté přepínání stavů:** Doporučuje se využívat JavaScript k manipulaci s CSS třídami (např. pro Dark mode), spíše než k přímému vkládání inline stylů do HTML.

- **Reaktivita:** Důraz na to, aby UI prvky (jako roletky) okamžitě a srozumitelně reagovaly na interakci uživatele.

Nejdůležitější myšlenky

Skutečná interaktivita vzniká tam, kde kód naslouchá uživateli. Projekty zaměřené na **scrollování, dropdowny a barevné režimy** učí studenty, jak propojit události prohlížeče s logikou aplikace a vytvořit tak moderní a uživatelsky přívětivé rozhraní, které dynamicky reaguje na okolní podněty.

Databáze a SQL (PostgreSQL)

Stručná charakteristika

Tato část kurzu uvádí studenty do světa **perzistentního ukládání dat** pomocí relačních databází. Zaměřuje se na instalaci, konfiguraci a praktické ovládání databázového systému **PostgreSQL** a výuku jazyka **SQL**, který je standardem pro komunikaci s databázemi.

Hlavní znalosti

- **Teorie databází:** Úvod do principů SQL a fungování relačních systémů.

- **Prostředí:** Instalace PostgreSQL a správa databázových instancí.

- **Datová definice (DDL):** Zakládání databází a definice struktury pomocí tvorby tabulek.

- **Manipulace s daty (DML):** Provádění základních **CRUD operací** (Create, Read, Update, Delete).

- **Pokročilé dotazování:** Používání komplexních SQL příkazů pro filtraci a řazení dat.

- **Relační vazby:** Spojování tabulek (**JOINs**) pro získávání souvisejících informací z více zdrojů.

Co bych měl po této části umět

- Nainstalovat a zprovoznit databázový server PostgreSQL na lokálním stroji.

- Navrhnout a vytvořit databázové schéma včetně tabulek s vhodnými datovými typy.

- Samostatně psát SQL dotazy pro vkládání, modifikaci a mazání záznamů.

- Vytahovat z databáze specifické sady dat pomocí filtrů a spojování tabulek.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Na logiku práce s daty a objekty z JavaScriptu, které se nyní budou ukládat trvale.

- **Co využívá:** Terminál a systémové nástroje pro správu běžících služeb (DB server).

- **Kde se používá dále:** Je to klíčový předpoklad pro vývoj **Backendu**, kde bude aplikace komunikovat s databází místo práce s dočasnými proměnnými v paměti.

Typické použití v projektu

- **Uživatelská data:** Registrace, přihlašování a profily uživatelů.

- **Obsahové systémy:** Ukládání článků, produktů v e-shopu nebo příspěvků na sociálních sítích.

- **Stav aplikace:** Perzistentní ukládání nastavení a historie akcí uživatele.

Důležité konvence a doporučení

- **Normalizace:** Rozdělování dat do logických celků (tabulek) a jejich propojování pomocí klíčů, místo duplikování informací.

- **Syntaxe:** Dodržování standardních SQL konvencí pro čitelnost a údržbu dotazů.

- **Iterativní tvorba:** Postup od založení databáze přes definici tabulek až po naplnění daty.

- **Bezpečnost:** Základní povědomí o tom, že data musí být v databázi validní a konzistentní.

Nejdůležitější myšlenky

Bez databáze je webová aplikace pouze dočasným rozhraním; s **PostgreSQL** získává schopnost si data pamatovat. Klíčem k úspěchu je pochopení **SQL syntaxe** pro manipulaci se záznamy a schopnost efektivně propojovat související data pomocí **JOINů**, což tvoří neotřesitelný základ pro jakýkoliv moderní backend vývoj.

Server-side rendering a šablonovací systém EJS

Stručná charakteristika

Tato část kurzu se věnuje přechodu od statických stránek k dynamickému webu běžícímu na straně serveru pomocí prostředí **Node.js**. Hlavním pilířem je využití šablonovacího systému **EJS**, který umožňuje vkládat logiku přímo do HTML a efektivně spravovat strukturu aplikace rozdělením do znovupoužitelných částí.

Hlavní znalosti

- **Runtime prostředí:** Instalace a základní práce s **Node.js**.

- **Vývojářské nástroje:** Ovládání základů **terminálu** pro správu a spouštění projektu.

- **Šablonování (EJS):** Syntaxe Embedded JavaScriptu pro dynamické generování HTML obsahu.

- **Modularizace:** Technika rozdělování stránek na menší části (partials) pro lepší udržitelnost.

- **Data Flow:** Mechanismus předávání dat ze serverové části do EJS šablon.

- **Static Assets:** Správné napojení a obsluha statických souborů, jako jsou oddělená CSS a klientský JavaScript.

Co bych měl po této části umět

- Nainstalovat Node.js a iniciovat nový webový projekt.

- Vytvořit dynamickou vícestránkovou aplikaci využívající šablony EJS.

- Efektivně dekomponovat HTML kód na znovupoužitelné komponenty (např. header, footer).

- Dynamicky vypisovat proměnné a data v rámci HTML struktury.

- Správně strukturovat projekt s ohledem na oddělení logiky, stylů a skriptů.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Staví na znalostech **HTML**, **CSS** a základního **JavaScriptu**, které nyní dává do širšího serverového kontextu.

- **Co využívá:** Využívá Node.js jako motor pro běh aplikace a terminál pro její řízení.

- **Kde se používá dále:** Tvoří základ pro pokročilý backend vývoj, práci s routováním a později i pro napojení databází.

Typické použití v projektu

- **Šablonování:** Generování obsahu stránek na základě dat (např. výpis produktů nebo uživatelských profilů).

- **Struktura webu:** Správa opakujících se prvků rozhraní napříč celým webem z jednoho místa.

- **Backend základ:** Prvotní vrstva webového serveru obsluhující požadavky uživatele.

Důležité konvence a doporučení

- **Principy modularity:** Důsledné rozdělování stránek na logické části pro eliminaci duplicitního kódu.

- **Organizace assetů:** Striktní oddělování klientského JavaScriptu a CSS do samostatných složek a souborů místo jejich vkládání přímo do šablon.

- **Standardizace:** Používání zavedených postupů pro zakládání projektu a konfiguraci prostředí.

Nejdůležitější myšlenky

Přechod na **Node.js** a **EJS** mění způsob uvažování o webu – stránka už není statický soubor, ale dynamicky generovaný výsledek kombinující šablony a data. Klíčem k efektivitě je **rozdělení kódu do menších částí** a důsledné **oddělení statických souborů** od serverové logiky, což vede k čistému a udržitelnému projektu.

Integrace backendu s databází a CRUD operace

Stručná charakteristika

Tato část kurzu se zaměřuje na praktické **propojení serverové aplikace s relační databází**. Student se učí, jak nastavit projekt pro komunikaci s databází, zpracovávat různé typy HTTP požadavků a realizovat kompletní tok dat od uživatelského rozhraní až po trvalé úložiště, včetně zabezpečení a ošetření chyb.

Hlavní znalosti

- **Správa DB:** Vytváření databází a uživatelských oprávnění.

- **Konfigurace:** Založení projektu, úvodní nastavení a práce s **proměnnými prostředí (.env)** pro bezpečné uložení citlivých údajů.

- **HTTP Protokol:** Práce s různými **typy requestů** (požadavků) pro různé operace.

- **Databázové operace:** Napojení aplikace na DB, zápis dat, jejich čtení (vypsání do stránky) a mazání.

- **Middleware a Error Handling:** Systémové zachytávání chyb a využití middleware pro řízení toku aplikace.

- **Frontend integrace:** Stylování výsledného rozhraní pro práci s daty.

Co bych měl po této části umět

- Vytvořit databázi, uživatele a nakonfigurovat přístupová práva.

- Propojit backendovou aplikaci s databázovým serverem.

- Implementovat funkce pro **vkládání, zobrazování a mazání dat** skrze webové rozhraní.

- Zabezpečit aplikaci pomocí proměnných prostředí, aby citlivé údaje nebyly v kódu.

- Efektivně ošetřovat chyby v komunikaci mezi serverem a databází pomocí middleware.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Využívá znalosti **SQL a PostgreSQL** pro práci s daty a **Node.js/EJS** pro běh serveru a šablonování.

- **Co využívá:** HTTP metody, SQL dotazy a asynchronní JavaScript.

- **Kde se používá dále:** Je základem pro pokročilé funkce, jako je autentizace uživatelů, nahrávání souborů nebo komplexní API pro frontendové frameworky.

Typické použití v projektu

- **Dynamické seznamy:** Načítání a zobrazování dat (např. úkoly, produkty, uživatelé) přímo z databáze.

- **Správa obsahu:** Formuláře pro přidávání nových záznamů a tlačítka pro jejich odstraňování.

- **Produkční konfigurace:** Správa spojení k různým databázím (vývojová vs. produkční) pomocí .env souborů.

Důležité konvence a doporučení

- **Bezpečnost na prvním místě:** Citlivé údaje (hesla k DB) nikdy nepatří do kódu, ale do **proměnných prostředí**.

- **Centrální ošetření chyb:** Využívání **middleware** pro zachytávání chyb zajišťuje, že aplikace při problému s DB nespadne, ale uživateli poskytne zpětnou vazbu.

- **Sémantika požadavků:** Používání správných typů requestů pro odpovídající akce (např. POST pro vytvoření, DELETE pro smazání).

- **Struktura:** Důsledné oddělení logiky připojení k databázi od aplikační logiky a šablon.

Nejdůležitější myšlenky

Plnohodnotná fullstack aplikace stojí na schopnosti bezpečně a spolehlivě **přenášet data mezi uživatelem a databází**. Klíčem k profesionálnímu řešení je správná volba HTTP metod, robustní ošetření chyb skrze middleware a striktní oddělení konfigurace od zdrojového kódu pomocí proměnných prostředí.

Autentizace, autorizace a správa uživatelů

Stručná charakteristika

Tato část kurzu se zaměřuje na implementaci kompletní **bezpečnostní vrstvy** webové aplikace. Student se učí, jak spravovat identity uživatelů, bezpečně ukládat citlivé údaje, udržovat stav přihlášení a chránit konkrétní části aplikace před neoprávněným přístupem, včetně integrace externích služeb.

Hlavní znalosti

- **Identita uživatele:** Procesy registrace, přihlašování a odhlašování.

- **Bezpečnost hesel:** Princip **hashování**, který zabraňuje ukládání hesel v čitelné podobě.

- **Session Management:** Udržování kontextu přihlášeného uživatele mezi jednotlivými HTTP požadavky.

- **Middleware:** Využití funkcí pro automatické ověřování přístupových práv k chráněným zdrojům.

- **OAuth 2.0:** Implementace přihlašování přes externí poskytovatele, konkrétně přes Google.

Co bych měl po této části umět

- Vytvořit funkční registrační a přihlašovací systém napojený na databázi.

- Zajistit **bezpečné uložení hesel** pomocí moderních hašovacích algoritmů.

- Implementovat mechanismus **Sessions** pro trvalé přihlášení uživatele.

- Vytvořit a aplikovat **autorizační middleware** pro ochranu vybraných stránek a funkcí.

- Integrovat do aplikace tlačítko pro přihlášení pomocí Google účtu.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Přímo využívá znalosti **serverové logiky (Node.js)**, **práce s databází (PostgreSQL)** pro ukládání uživatelů a **HTTP metod** (POST/GET).

- **Co využívá:** Databázová schémata pro ukládání uživatelských profilů a proměnné prostředí pro uložení API klíčů.

- **Kde se používá dále:** Je nezbytným prvkem pro jakoukoli aplikaci pracující se soukromými daty uživatele (např. systém poznámek, profily, nákupní košíky).

Typické použití v projektu

- **Chráněné zóny:** Stránky dostupné pouze po přihlášení (např. uživatelská nástěnka, soukromé poznámky).

- **Uživatelský management:** Registrační formuláře a profily.

- **Moderní autentizace:** Alternativní metody vstupu do aplikace (Google Login) pro zvýšení komfortu uživatele.

Důležité konvence a doporučení

- **Princip Plaintext-Zero:** Do databáze se nikdy neukládají hesla v původní podobě, vždy pouze jejich hashe.

- **Centralizovaná kontrola:** Ověřování přihlášení se provádí pomocí middlewaru, což zabraňuje duplicitě kódu a zvyšuje bezpečnost.

- **Korektní ukončení:** Odhlášení musí vždy zahrnovat destrukci nebo vymazání relace (session), aby se předešlo zneužití.

Nejdůležitější myšlenky

Bezpečnost webu stojí na schopnosti spolehlivě rozlišit anonymního návštěvníka od registrovaného uživatele. Klíčem k profesionální aplikaci je kombinace **hašování** pro ochranu dat v klidu, **sessions** pro udržení stavu a **autorizačního middlewaru** jako kontrolního bodu pro každou chráněnou operaci. Moderním trendem je pak delegování důvěry na velké poskytovatele skrze **OAuth/Google Login**.

Správa verzí a spolupráce (Git a GitHub)

Stručná charakteristika

Tato část kurzu se věnuje distribuovanému systému správy verzí **Git** a cloudové platformě **GitHub**. Student se učí, jak efektivně sledovat změny v kódu, spravovat historii projektu, pracovat v týmu pomocí větví a publikovat své projekty na internetu.

Hlavní znalosti

- **VCS (Version Control System):** Rozdíl mezi lokálním Gitem a cloudovou službou GitHub.

- **Životní cyklus změn:** Inicializace repozitáře, přidávání změn do staging area a vytváření commitů.

- **Navigace v historii:** Prohlížení informací o commitech a přepínání (checkout) mezi různými verzemi projektu.

- **Konfigurace:** Nastavení uživatelských údajů a správa ignorovaných souborů pomocí .gitignore.

- **Paralelní vývoj:** Tvorba, správa větví (branches) a jejich následné slučování (merging).

- **Vzdálené úložiště:** Propojení lokálního projektu s GitHubem a nahrávání (pushing) dat.

Co bych měl po této části umět

- Nainstalovat a správně nakonfigurovat Git na vývojářském stroji.

- Vytvořit lokální repozitář a spravovat verzi projektu od prvního commitu.

- Efektivně využívat větve pro izolovaný vývoj nových funkcí.

- Řešit slučování větví a spravovat historii změn.

- Nahrát projekt na GitHub a využít jej pro sdílení kódu nebo hostování webu.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Na veškerou předchozí tvorbu (HTML, CSS, JS), kterou nyní student dokáže profesionálně spravovat.

- **Co využívá:** Příkazovou řádku (terminál) pro provádění Git operací.

- **Kde se používá dále:** Je to nezbytný standard pro týmovou spolupráci v jakémkoliv dalším modulu (Backend, React atd.) a pro profesionální nasazování (deployment) aplikací.

Typické použití v projektu

- **Verzování:** Ukládání historických milníků vývoje a možnost návratu k funkčnímu kódu.

- **Spolupráce:** Práce více vývojářů na stejném projektu bez rizika přepsání cizí práce.

- **CI/CD:** Základ pro automatizované testování a nasazování kódu na server.

- **Deployment:** Hostování statických stránek přímo z GitHubu na internet.

Důležité konvence a doporučení

- **Atomické commity:** Vytváření menších, logicky ucelených změn s jasným popisem.

- **Clean repository:** Důsledné používání .gitignore pro vyloučení nepotřebných nebo citlivých souborů z verzování.

- **Branching model:** Používání větví pro vývoj funkcí (feature branches) místo přímé práce v hlavní větvi.

- **Pravidelná synchronizace:** Časté odesílání změn na GitHub pro prevenci ztráty dat.

Nejdůležitější myšlenky

Git není pouze nástroj na zálohování, ale **stroj času pro kód**, který umožňuje bezpečně experimentovat a spolupracovat. Zvládnutí základních příkazů, práce s větvemi a propojení s GitHubem je dělícím prvkem mezi amatérským psaním kódu a profesionálním softwarovým inženýrstvím.

Pokročilá práce s API a nasazení aplikace

Stručná charakteristika

Tento tematický okruh se zaměřuje na **vývoj a integraci vlastních aplikačních rozhraní (API)** se specifickým zaměřením na AI služby. Studenti se učí nejen jak API vytvářet a konzumovat, ale také jak celou aplikaci publikovat do produkčního prostředí pomocí moderních cloudových platforem.

Hlavní znalosti

- **Custom API:** Architektura a tvorba vlastních koncových bodů (endpoints).

- **AI Integrace:** Práce s AI modely a jejich programová volba pomocí unikátních identifikátorů (ID).

- **Deployment:** Proces nasazení webové aplikace na platformu **Vercel**.

- **Konzumace dat:** Techniky a postupy pro efektivní volání a zpracování dat z API rozhraní.

Co bych měl po této části umět

- Navrhnout a implementovat **vlastní funkční API**.

- Programově vybírat a přepínat mezi různými **AI modely** na základě jejich ID.

- Samostatně publikovat vyvinutou aplikaci do cloudu přes **Vercel**.

- Efektivně integrovat externí i interní API služby do frontendové části aplikace.

Jak toto téma souvisí s ostatními

- **Na co navazuje:** Přímo staví na znalostech **JavaScriptu** (asynchronní programování), **Backendu** (Node.js) a práce s datovými objekty.

- **Co využívá:** Cloudovou infrastrukturu pro hostování a externí AI modely jako zdroje inteligence pro aplikaci.

- **Kde se používá dále:** Je to finální krok k vytvoření **produkční fullstack aplikace**, která je přístupná veřejnosti přes internetovou adresu.

Typické použití v projektu

- **Backendová vrstva:** Vytvoření komunikačního mostu mezi databází a uživatelským rozhraním.

- **AI Funkcionalita:** Implementace inteligentních asistentů nebo generátorů obsahu využívajících specifické modely.

- **Release Management:** Přesun projektu z lokálního vývojového prostředí (localhost) do živého produkčního provozu.

Důležité konvence a doporučení

- **Identifikace modelů:** Důsledné používání ID pro přesné cílení na konkrétní AI modely v rámci API požadavků.

- **Cloud-ready architektura:** Příprava aplikace pro bezproblémové nasazení a běh v serverless prostředí (např. Vercel).

- **Standardizace:** Dodržování osvědčených postupů při tvorbě a dokumentaci vlastních API endpointů.

Nejdůležitější myšlenky

Tvorba **vlastních API** v kombinaci s integrací **AI modelů** představuje vrchol moderního webového vývoje, který umožňuje budovat inteligentní a datově orientované systémy. Schopnost nasadit takový projekt na platformu **Vercel** pak uzavírá vývojový cyklus a mění lokální kód ve skutečný, globálně dostupný produkt.
