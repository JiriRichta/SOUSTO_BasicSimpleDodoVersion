**CODE STYLE REFERENCE**

Web Fullstack – metodika odvozená z kódů jednotlivých lekcí

*Verze 1.0 \| srpen 2026*

Zdroj: „Sdíleno s klienty – kódy z lekcí.pdf“ (lekce 1–14)

# Jak dokument používat

Tento dokument převádí opakující se postupy z lekcí kurzu do jednotného referenčního standardu. Je určen pro tvorbu menších výukových a portfoliových projektů ve stylu kurzu, nikoli jako obecně platná enterprise metodika.

| **Označení** | **Význam**                                                                          |
|--------------|-------------------------------------------------------------------------------------|
| MUSÍ         | Pravidlo přímo a opakovaně doložené ukázkami v kurzu.                               |
| MĚLO BY      | Silně podporovaný vzorec, ale ne vždy použitý ve všech lekcích.                     |
| DOPORUČENÍ   | Praktické sjednocení odvozené z materiálu; kurz je výslovně neformuluje jako normu. |
| NEDOLOŽENO   | Materiál neposkytuje dost podkladů pro závazné pravidlo.                            |

## Rozsah a omezení zdroje

- Zdroj obsahuje postupně budované ukázky kódu z HTML, CSS, JavaScriptu, SQL, Node.js, Expressu, EJS, PostgreSQL, Git/GitHub a jednoduchého API.

- Část ukázek zachycuje mezikroky výuky, nikoli vždy finální produkční řešení. Proto dokument odděluje stabilní konvence od dočasných demonstračních kroků.

- Samostatná vrstva controllerů, rozsáhlá modulární architektura, automatické testy, TypeScript, frameworky frontendu a CI/CD nejsou ve zdroji dostatečně doložené.

# 1. Filozofie psaní kódu

- MUSÍ: řešení vzniká po malých, ověřitelných krocích. Materiál opakovaně začíná minimální funkční verzí a postupně přidává chování, validaci, databázi nebo ošetření chyb.

- MUSÍ: kód má být čitelný začátečníkovi. Používají se popisné názvy jako fetchData, addToWebsite, allMovies, hashedPassword, userNotes nebo currentTheme.

- MUSÍ: jednotlivé odpovědnosti se oddělují alespoň na úrovni HTML, CSS a JavaScriptu; u serveru na routy, view šablony, databázové dotazy a middleware konfiguraci.

- MĚLO BY: opakovaná logika má být převedena do funkce. Typickým příkladem je funkce pro načtení API nebo vytvoření a vložení HTML elementu.

- MĚLO BY: preferovat jednoduché konstrukce, které byly v kurzu probrány, před pokročilejšími abstrakcemi.

- DOPORUČENÍ: zachovat postup „nejprve funkčnost, potom zlepšení struktury a robustnosti“, ale před odevzdáním odstranit výukové console.log, zakomentované mezikroky a dočasné styly.

# 2. Struktura projektu

## 2.1 Statický web

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th>projekt/<br />
├─ index.html<br />
├─ style.css<br />
├─ script.js<br />
└─ img/<br />
└─ obrazky...</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

- MUSÍ: hlavní HTML soubor se jmenuje index.html.

- MUSÍ: externí styly se načítají ze souboru style.css.

- MUSÍ: JavaScript se ukládá do script.js a připojuje se přes \<script src="script.js" defer\>\</script\>, případně na konci body.

- MĚLO BY: obrázky se ukládají do složky img a odkazují relativní cestou.

## 2.2 Express + EJS + PostgreSQL

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th>projekt/<br />
├─ index.js<br />
├─ package.json<br />
├─ .env<br />
├─ .gitignore<br />
├─ views/<br />
│ ├─ index.ejs<br />
│ ├─ movies.ejs<br />
│ ├─ registration.ejs<br />
│ ├─ login.ejs<br />
│ ├─ notes.ejs<br />
│ ├─ error.ejs<br />
│ └─ partials nebo opakovaně vkládané šablony<br />
└─ public/<br />
├─ style.css<br />
├─ script.js<br />
└─ img/</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

- MUSÍ: vstupním serverovým souborem je index.js a projekt používá ES moduly prostřednictvím "type": "module".

- MUSÍ: EJS šablony jsou ve složce views a vykreslují se pomocí res.render(...).

- MUSÍ: statické soubory jsou zpřístupněny přes express.static(...) a ukládají se do vyhrazené veřejné složky.

- MĚLO BY: opakované části šablon, například hlavička a navigace, se oddělují do EJS partialů.

- NEDOLOŽENO: zdroj neustanovuje závaznou strukturu routes/controllers/services. Pro projekty podle kurzu proto není vhodné ji automaticky zavádět bez požadavku.

# 3. HTML konvence

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th>&lt;!DOCTYPE html&gt;<br />
&lt;html lang="cs"&gt;<br />
&lt;head&gt;<br />
&lt;meta charset="UTF-8"&gt;<br />
&lt;meta name="viewport" content="width=device-width, initial-scale=1.0"&gt;<br />
&lt;title&gt;Název stránky&lt;/title&gt;<br />
&lt;link rel="stylesheet" href="style.css"&gt;<br />
&lt;/head&gt;<br />
&lt;body&gt;<br />
&lt;header&gt;...&lt;/header&gt;<br />
&lt;main&gt;<br />
&lt;section&gt;...&lt;/section&gt;<br />
&lt;/main&gt;<br />
&lt;footer&gt;...&lt;/footer&gt;<br />
&lt;script src="script.js" defer&gt;&lt;/script&gt;<br />
&lt;/body&gt;<br />
&lt;/html&gt;</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

- MUSÍ: používat HTML5 doctype, UTF-8 a viewport pro responzivní zobrazení.

- MUSÍ: jazyk dokumentu odpovídá obsahu. Pro český projekt používat lang="cs"; angličtina ve výukových šablonách není pravidlem pro český obsah.

- MUSÍ: používat sémantické prvky header, nav, main, section, article a footer tam, kde odpovídají významu obsahu.

- MUSÍ: label propojit s formulářovým prvkem shodou atributů for a id.

- MUSÍ: serverové formuláře mají action, method a každý odesílaný input také name.

- MĚLO BY: používat vhodné typy inputů, například email, password, date, number, checkbox a file, namísto univerzálního textového pole.

- MĚLO BY: obrázky mají smysluplný alt. Prázdný alt je vhodný pouze pro čistě dekorativní obrázek.

- MĚLO BY: navigace je tvořena seznamem odkazů uvnitř nav.

- DOPORUČENÍ: jeden hlavní nadpis h1 na stránku; další úrovně řadit logicky bez přeskakování.

- NESMÍ: používat \<br\> pro běžné rozvržení. Ve zdroji se objevuje v počátečních ukázkách formulářů, ale pro finální layout má být použit CSS.

# 4. CSS konvence

## 4.1 Organizace souboru

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th>/* CSS reset */<br />
* {<br />
margin: 0;<br />
padding: 0;<br />
box-sizing: border-box;<br />
}<br />
<br />
/* Proměnné */<br />
:root {<br />
--bg: #020617;<br />
--text-main: #f8fafc;<br />
--primary: #3b82f6;<br />
--transition: .3s;<br />
}<br />
<br />
/* Základ dokumentu */<br />
body { ... }<br />
<br />
/**************<br />
Header<br />
***************/<br />
header { ... }<br />
<br />
/**************<br />
Hero section<br />
***************/<br />
.hero { ... }<br />
<br />
/* Responzivita */<br />
@media (max-width: 768px) { ... }</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

- MUSÍ: globálně používat box-sizing: border-box; reset margin a padding je v projektových ukázkách standardní výchozí krok.

- MUSÍ: opakované barvy a hodnoty ukládat do CSS custom properties v :root a používat přes var(...).

- MUSÍ: stylovat především pomocí tříd. ID slouží hlavně k jedinečné identifikaci nebo výběru z JavaScriptu, ne jako hlavní systém stylování.

- MĚLO BY: soubor dělit komentovanými sekcemi podle částí stránky.

- MĚLO BY: používat malé znovupoužitelné třídy a varianty, například .btn, .btn-primary a .btn-outline.

- MĚLO BY: stavy řešit pseudotřídami nebo stavovými třídami, například :hover, .active, .dark-mode nebo .show.

## 4.2 Layout a responzivita

- MUSÍ: Flexbox používat pro jednorozměrné rozložení, zarovnání a navigaci; Grid pro vícesloupcové galerie a karty.

- MUSÍ: responzivitu řešit media queries a přizpůsobením rozložení, velikostí a případně navigace.

- MĚLO BY: používat relativní jednotky rem, %, vh/vw a max-width, nikoli stavět celý layout na pevných pixelech.

- MĚLO BY: obrázky a pozadí řídit pomocí background-size: cover, background-position: center nebo max-width: 100 % podle účelu.

- DOPORUČENÍ: držet pořadí vlastností konzistentně: pozice a layout → box model → typografie → barvy/pozadí → efekty/transformace/transition.

- NESMÍ: ve finální verzi ponechat diagnostické rámečky jako border: 2px solid red, pokud nejsou součástí návrhu.

# 5. JavaScript konvence

## 5.1 Pojmenování a deklarace

- MUSÍ: používat camelCase pro proměnné a funkce: firstName, currentTheme, fetchData, addToWebsite.

- MUSÍ: používat const jako výchozí deklaraci. let použít pouze tam, kde se hodnota mění. var se ve stylu kurzu nepoužívá.

- MUSÍ: názvy funkcí vyjadřují činnost a názvy proměnných obsah: calcSquarePower, getApiData, addImage, allMovies.

- MĚLO BY: používat arrow functions pro callbacky a jednoduché pomocné funkce.

- MĚLO BY: využívat destrukturalizaci objektů tam, kde zpřehlední přístup k datům, například const { email, password } = req.body.

## 5.2 DOM a události

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th>const button = document.getElementById('theme-button');<br />
const output = document.querySelector('.output');<br />
<br />
button.addEventListener('click', () =&gt; {<br />
document.body.classList.toggle('dark-mode');<br />
output.textContent = 'Režim změněn';<br />
});</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

- MUSÍ: DOM prvky nejprve uložit do pojmenované proměnné a následně s nimi pracovat.

- MUSÍ: události připojovat přes addEventListener, nikoli přes inline HTML atributy onclick.

- MUSÍ: text vkládat primárně přes textContent. Elementy vytvářet přes document.createElement a připojovat přes append/appendChild.

- MĚLO BY: vizuální stav měnit přidáním, odebráním nebo přepnutím CSS třídy přes classList.

- MĚLO BY: používat event.preventDefault() tam, kde formulář nemá provést výchozí odeslání.

- MĚLO BY: u vstupů reagovat na vhodnou událost, například input pro průběžnou změnu a submit pro formulář.

## 5.3 Funkce, pole a objekty

- MUSÍ: funkce mají jednu jasnou odpovědnost a vracejí výsledek, pokud má být dále použit.

- MUSÍ: pole zpracovávat pomocí forEach, map, filter nebo find podle požadovaného výsledku.

- MĚLO BY: objektové metody používají this, pokud pracují s vlastnostmi daného objektu.

- DOPORUČENÍ: nepoužívat map jen kvůli vedlejšímu efektu; pro vykonání akce nad každou položkou používat forEach.

## 5.4 Asynchronní operace a Fetch API

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th>const getApiData = async (url) =&gt; {<br />
try {<br />
const response = await fetch(url);<br />
<br />
if (response.status !== 200) {<br />
throw new Error(`HTTP chyba: ${response.status}`);<br />
}<br />
<br />
const data = await response.json();<br />
return data;<br />
} catch (err) {<br />
console.error(`Došlo k chybě: ${err.message}`);<br />
return null;<br />
}<br />
};</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

- MUSÍ: asynchronní funkce označit async a Promise zpracovat pomocí await nebo konzistentního řetězce .then(). Ve finálním souboru tyto styly bezdůvodně nemíchat.

- MUSÍ: po fetch ověřit stav odpovědi před převodem na JSON.

- MĚLO BY: síťové operace obalit try/catch a chybu zpracovat čitelně.

- MĚLO BY: URL API a důležité DOM reference deklarovat jednou mimo opakující se logiku.

- MĚLO BY: data a vykreslení oddělit alespoň pomocnými funkcemi, například fetchData a addToWebsite.

## 5.5 Local Storage

- MUSÍ: ukládat pouze řetězce; složitější data převádět pomocí JSON.stringify a načítat přes JSON.parse.

- MĚLO BY: při načtení stránky obnovit uložený stav, například zvolený motiv.

- MĚLO BY: používat stabilní, popisné klíče jako theme nebo mode.

# 6. Backend konvence

## 6.1 Základ Express aplikace

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th>import express from 'express';<br />
import 'dotenv/config';<br />
<br />
const app = express();<br />
const port = process.env.PORT || 3000;<br />
<br />
app.set('view engine', 'ejs');<br />
app.use(express.urlencoded({ extended: true }));<br />
app.use(express.json());<br />
app.use(express.static('public'));<br />
<br />
if (process.env.NODE_ENV !== 'production') {<br />
app.listen(port, () =&gt; {<br />
console.log(`Server běží na adrese http://localhost:${port}`);<br />
});<br />
}<br />
<br />
export default app;</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

- MUSÍ: používat ES module import/export a v package.json nastavit "type": "module".

- MUSÍ: port získat z process.env.PORT s lokální záložní hodnotou 3000.

- MUSÍ: middleware nakonfigurovat před routami, které jej potřebují.

- MUSÍ: pro HTML formuláře použít express.urlencoded(...); pro JSON API express.json().

- MĚLO BY: pro nasazení oddělit export aplikace od lokálního app.listen, jak ukazuje API lekce.

- MĚLO BY: CORS aktivovat jen tam, kde frontend volá API z jiné origin adresy.

## 6.2 Routing a odpovědi

- MUSÍ: route path je malými písmeny a popisuje zdroj nebo stránku: /movies, /registration, /login, /notes, /api/models.

- MUSÍ: GET slouží k načtení stránky nebo dat; POST ke zpracování formuláře či vytvoření záznamu.

- MUSÍ: po úspěšném formulářovém POST používat res.redirect(...) tam, kde následuje jiná stránka.

- MUSÍ: API vrací JSON přes res.json(...), ne HTML text.

- MUSÍ: chybějící API zdroj vrátí status 404 a JSON zprávu.

- MĚLO BY: při předčasném ukončení handleru použít return res.send(...), return res.status(...).json(...) nebo return res.redirect(...).

- MĚLO BY: dynamický parametr převést na správný datový typ před porovnáním, například Number(req.params.id).

## 6.3 EJS

- MUSÍ: data předávat do šablony jako pojmenovaný objekt: res.render("movies", { allMovies: result.rows }).

- MUSÍ: výstupní hodnoty vykreslovat přes \<%= ... %\>; řídicí JavaScript v šabloně přes \<% ... %\>.

- MĚLO BY: opakovaný obsah rozdělit do partialů a vkládat do více stránek.

- DOPORUČENÍ: názvy předávaných kolekcí a jednotlivých položek držet konzistentní, například allMovies / oneMovie, userNotes / oneNote.

## 6.4 Chyby, autentizace a session

- MUSÍ: heslo před uložením hashovat pomocí bcrypt; nikdy neukládat čisté heslo.

- MUSÍ: tajné hodnoty ukládat do proměnných prostředí, například SESSION_SECRET, nikoli do repozitáře.

- MUSÍ: chráněná data vázat na identitu uživatele ze session, nikoli na ID dodané klientem.

- MĚLO BY: asynchronní route s databází obalit try/catch a chybu předat next(err).

- MĚLO BY: používat centrální error middleware a samostatnou error EJS stránku.

- MĚLO BY: při neplatném přihlášení vracet jednotnou obecnou zprávu, aby se neprozrazovalo, zda účet existuje.

# 7. Databázová vrstva

## 7.1 Schéma

- MUSÍ: každá tabulka má primární klíč typu SERIAL PRIMARY KEY, pokud projekt nevyžaduje jinou strategii.

- MUSÍ: povinná pole označit NOT NULL, jedinečné hodnoty UNIQUE a datová pravidla CHECK.

- MUSÍ: vztahy mezi tabulkami definovat cizím klíčem REFERENCES, například notes.user_id → users.id.

- MĚLO BY: zvolit datový typ podle obsahu: VARCHAR pro omezený text, TEXT pro delší popis, DECIMAL pro cenu, BOOLEAN pro stav, TIMESTAMP pro datum a čas.

- MĚLO BY: výchozí hodnoty nastavit na úrovni databáze tam, kde dávají smysl.

## 7.2 SQL a CRUD

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th>const sql = 'SELECT * FROM users WHERE email = $1';<br />
const result = await pool.query(sql, [email]);<br />
<br />
await pool.query(<br />
'INSERT INTO users (email, password) VALUES ($1, $2)',<br />
[email, hashedPassword]<br />
);</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

- MUSÍ: uživatelské hodnoty předávat přes parametrizované dotazy \$1, \$2... a pole parametrů.

- MUSÍ: pro čtení výsledků knihovny pg používat result.rows; pro ověření existence result.rows.length.

- MUSÍ: SQL klíčová slova zapisovat velkými písmeny; názvy tabulek a sloupců držet konzistentně.

- MĚLO BY: dotaz nejprve uložit do proměnné sql, zejména je-li delší nebo se s ním dále pracuje.

- MĚLO BY: při výpisu záznamů explicitně použít ORDER BY, pokud je pořadí pro uživatele důležité.

- NESMÍ: skládat SQL pomocí interpolace nebo spojování textu s uživatelským vstupem.

- NESMÍ: používat dvojité uvozovky pro textové literály v PostgreSQL; řetězce patří do jednoduchých uvozovek.

# 8. Git workflow

1.  Jednorázově nastavit jméno a e-mail pomocí git config --global.

2.  V kořeni projektu spustit git init.

3.  Vytvořit .gitignore před prvním zveřejněním projektu. Zahrnout minimálně node_modules a .env.

4.  Průběžně kontrolovat změny příkazem git status.

5.  Přidat konkrétní soubory nebo vše přes git add .

6.  Vytvořit popisný commit pomocí git commit -m "...".

7.  Historii kontrolovat přes git log --oneline.

8.  Samostatnou funkci vyvíjet ve větvi vytvořené přes git switch -c nazev-vetve.

- MUSÍ: commit message stručně popisuje dokončenou změnu, například „vytvořen style.css a napojen do index.html“ nebo „přidán registrační formulář“.

- MUSÍ: .env, hesla, session secret a další tajné hodnoty necommitovat.

- MĚLO BY: commity dělat po logických funkčních krocích, nikoli pouze jednou na konci projektu.

- MĚLO BY: git commit -am používat jen pro již sledované soubory; nové soubory je nutné nejprve přidat pomocí git add.

- DOPORUČENÍ: názvy větví používat malými písmeny a se spojovníky, například registracni-formular.

# 9. Nejčastější návrhové vzory

**Postupné rozšiřování:** Prázdná kostra → funkční minimální řešení → data → validace → ošetření chyb → nasazení.

**Selektor → událost → změna DOM:** Vybrat prvek, připojit addEventListener, změnit text, atribut nebo CSS třídu.

**Data → iterace → vykreslení:** Získat pole dat, projít ho forEach a pro každou položku vytvořit nebo vykreslit výstup.

**Fetch → kontrola statusu → JSON → render:** Síťová odpověď se ověří, převede na JSON a předá vykreslovací funkci.

**GET formulář → POST zpracování → redirect:** GET vykreslí formulář, POST validuje a uloží data, poté přesměruje.

**Route → SQL → result.rows → EJS:** Serverová route načte data parametrizovaným SQL a předá je šabloně.

**Autentizace → hash/compare → session:** Registrace hashování, login porovnání, úspěšný uživatel se uloží do session.

**CSS základní třída + varianta:** Společná třída obsahuje základ, modifikátor mění barvu nebo vzhled.

**Stav přes třídu:** JavaScript neřídí jednotlivé CSS vlastnosti, ale přepíná stavovou třídu.

**Konfigurace přes environment:** Port, session secret a další prostředí závislé hodnoty se čtou z process.env.

# 10. Nejčastější anti-patterny

- Ponechání tajných údajů, hesel nebo databázových přístupů přímo ve zdrojovém kódu.

- Skládání SQL dotazu z uživatelského vstupu místo parametrizovaných dotazů.

- Uložení hesla v čitelné podobě.

- Použití console.log jako finálního uživatelského výstupu nebo ponechání nadbytečného debug logování.

- Míchání datové logiky, DOM manipulace a síťového volání do jedné dlouhé funkce.

- Použití ID jako hlavního CSS systému a přehnaná specificita nebo !important.

- Inline JavaScriptové eventy a inline CSS místo externích souborů a addEventListener.

- Ignorování stavu HTTP odpovědi a chybové větve.

- Odeslání více odpovědí z jednoho Express handleru kvůli chybějícímu return.

- Používání br tagů jako náhrady layoutu.

- Ponechání prázdného alt u významových obrázků.

- Zavádění frameworku, ORM, složité vrstvené architektury nebo jiné technologie, kterou kurz nepoužívá, bez výslovného zadání.

- Považování mezikroku z lekce za finální standard, například nevalidovaný formulář, prázdný catch nebo dočasný border.

# 11. Coding Checklist

## Projekt a soubory

> ☐ Struktura odpovídá typu projektu a neobsahuje zbytečné vrstvy.
>
> ☐ Hlavní soubory se jmenují index.html, style.css, script.js nebo index.js podle typu projektu.
>
> ☐ package.json obsahuje "type": "module", pokud jde o Node.js projekt.
>
> ☐ .gitignore obsahuje node_modules, .env a další neveřejné soubory.

## HTML

> ☐ Dokument obsahuje doctype, správný lang, UTF-8, viewport a smysluplný title.
>
> ☐ Používají se sémantické elementy.
>
> ☐ Formulářové labely jsou propojeny přes for/id.
>
> ☐ Odesílané inputy mají name a vhodný type.
>
> ☐ Obrázky mají odpovídající alt.

## CSS

> ☐ Použit box-sizing: border-box a konzistentní reset.
>
> ☐ Opakované hodnoty jsou v :root proměnných.
>
> ☐ Styly jsou rozděleny do logických sekcí.
>
> ☐ Layout používá Flexbox nebo Grid podle potřeby.
>
> ☐ Stránka je ověřena na menší šířce a obsahuje potřebné media queries.
>
> ☐ Ve finálním CSS nejsou diagnostické styly ani zbytečné !important.

## JavaScript

> ☐ Použity const/let, nikoli var.
>
> ☐ Názvy jsou popisné a používají camelCase.
>
> ☐ Události jsou připojeny přes addEventListener.
>
> ☐ DOM se mění bezpečně přes textContent/createElement/classList.
>
> ☐ Opakovaná logika je ve funkcích s jednou odpovědností.
>
> ☐ Fetch kontroluje stav odpovědi a řeší chyby.
>
> ☐ V konzoli nezůstalo zbytečné debugování.

## Backend a API

> ☐ Middleware je registrován před routami.
>
> ☐ GET/POST a URL odpovídají významu operace.
>
> ☐ Po res.send/res.json/res.redirect je v předčasné větvi return.
>
> ☐ API vrací JSON a vhodné HTTP statusy.
>
> ☐ Asynchronní databázové routy řeší chyby přes try/catch a next(err).
>
> ☐ Tajné hodnoty se načítají z process.env.

## Databáze a bezpečnost

> ☐ Databázové schéma používá PRIMARY KEY, NOT NULL, UNIQUE, CHECK a REFERENCES podle potřeby.
>
> ☐ Všechny hodnoty z klienta vstupují do SQL parametrizovaně.
>
> ☐ Hesla jsou hashována bcryptem.
>
> ☐ Chráněná data se filtrují podle přihlášeného uživatele ze session.
>
> ☐ Chybové zprávy neprozrazují citlivé informace.

## Git

> ☐ Změny jsou rozděleny do smysluplných commitů.
>
> ☐ Commit messages popisují konkrétní dokončenou změnu.
>
> ☐ Nová funkce může být oddělena ve vlastní větvi.
>
> ☐ Repozitář neobsahuje .env, hesla, session secrets ani node_modules.

# 12. Stručný závazný standard pro AI a code review

- Používej pouze HTML, CSS, vanilla JavaScript, Node.js, Express, EJS, PostgreSQL/pg, bcrypt, express-session, dotenv, cors, npm a Git, pokud zadání výslovně neurčí jinak.

- Preferuj jednoduchou strukturu projektu a postupy přímo používané v kurzu. Nepřidávej framework, ORM, TypeScript ani složitou architekturu bez výslovného požadavku.

- Piš ES moduly, camelCase, const jako výchozí deklaraci, popisné názvy a malé funkce s jednou odpovědností.

- HTML tvoř sémanticky; CSS drž v externím souboru, používej třídy, proměnné, Flexbox/Grid a responzivní media queries.

- DOM obsluhuj přes addEventListener, textContent, createElement, append a classList.

- Fetch a databázové operace jsou asynchronní, kontrolují chyby a mají čitelné chování při neúspěchu.

- Express routy vracejí právě jednu odpověď; API používá JSON a odpovídající statusy; formulářový POST po úspěchu zpravidla přesměruje.

- Všechny SQL dotazy s externími daty jsou parametrizované. Hesla jsou hashovaná a tajné hodnoty jsou v .env.

- Kód před dokončením očisti od debug výpisů, dočasných stylů, zakomentovaných mezikroků a citlivých údajů.

- Každou větší změnu ukládej jako samostatný, popisný Git commit.
