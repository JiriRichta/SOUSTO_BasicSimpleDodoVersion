# Vzorová struktura full-stack webové aplikace

Níže uvedená struktura navazuje na způsob organizace projektů používaný v kurzu: Node.js, Express, EJS, statické soubory ve složce `public` a šablony ve složce `views`.

```text
nazev-aplikace/
│
├── node_modules/
│
├── public/
│   ├── css/
│   │   ├── style.css
│   │   ├── index.css
│   │   ├── login.css
│   │   └── registration.css
│   │
│   ├── img/
│   │   ├── logo.png
│   │   └── background.jpg
│   │
│   └── js/
│       └── script.js
│
├── views/
│   ├── partials/
│   │   ├── header.ejs
│   │   └── footer.ejs
│   │
│   ├── index.ejs
│   ├── login.ejs
│   ├── registration.ejs
│   ├── dashboard.ejs
│   └── error.ejs
│
├── .env
├── .env.example
├── .gitignore
├── index.js
├── package.json
├── package-lock.json
└── database.sql
```

## Význam hlavních částí

- `public/` – veřejně dostupné statické soubory.
- `public/css/` – hlavní a případné stránkové CSS soubory.
- `public/img/` – obrázky, loga a další grafické podklady.
- `public/js/` – JavaScript spouštěný v prohlížeči.
- `views/` – EJS šablony jednotlivých stránek.
- `views/partials/` – opakovaně používané části stránek, například hlavička a patička.
- `.env` – citlivé proměnné prostředí, například přístupové údaje k databázi.
- `.env.example` – vzor proměnných prostředí bez skutečných hesel.
- `.gitignore` – určuje soubory a složky, které se nemají ukládat do Gitu.
- `index.js` – hlavní vstupní soubor aplikace a Express serveru.
- `database.sql` – SQL skript pro vytvoření databáze a tabulek.
- `package.json` – informace o projektu, příkazy a závislosti.
- `package-lock.json` – přesné verze nainstalovaných balíčků.

## Doporučený obsah `.gitignore`

```gitignore
node_modules/
.env
```
