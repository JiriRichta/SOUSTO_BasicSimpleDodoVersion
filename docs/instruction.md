# Projekt: Závěrečný projekt full-stack kurzu
### Závěrečný projekt

Tvým cílem je vytvořit komplexní webovou aplikaci na správu menu v restauraci. Aplikace bude mít veřejnou část a administraci.


### Veřejná část

1. stránka – přehledně zobrazíš kategorie jídel (Předkrmy, Polévky, Hlavní jídla atd.). 
2. stránka – zobrazíš odpovídající jídla, která patří do dané kategorie. Pokud návštěvník stránky klikne na hlavní stránce na Předkrmy, zobrazíš mu všechny předkrmy. Pokud klikne na hlavní stránce na Polévky, zobrazíš mu všechny polévky. U každého jídla zobrazíš název, popis a cenu.
3. stránka – formulář pro přihlášení administrátora (projekt nebude mít registrační formulář, protože by u takového projektu nedával smysl).   

### Administrace

Pokud se administrátor přihlásí, uvidí výpis všech jídel z databáze. Administrátor bude mít možnost:

- přidat nové jídlo,
- smazat jídlo,
- editovat stávající jídlo. To jsme v kurzu sice nedělali, ale společně s AI to jistě zvládneš. 

Uspořádání v administraci necháme na tobě. 


Nezapomeň stránky vhodně prolinkovat (odkazy z jedné stránky na druhou). 


### Technické požadavky

- back-end: Express.js
- databáze: PostgreSQL
- front-end: HTML, CSS, popř. JavaScript
- session management: express-session
- middleware pro výpis chyb.

Dej si záležet na tom, aby byl celý projekt responzivní a nastylovaný pomocí CSS.


### SQL 

Název databáze: menuapp

Při přípravě tabulek v databázi používej prosím jen tyto SQL příkazy. Budeš mít vytvořené 3 tabulky. Níže máš příkazy pro naplnění tabulek vzorovými daty. 

Dále máš k dispozici SQL příkaz pro nastavení administrátora. Rovnou jsme ti dali k dispozici hash hesla, který odpovídá heslu tajneheslo123. Při generování bylo použito 10 solících kol (to budeš potřebovat, až se administrátor bude hlásit do administrace). 

``` 
CREATE TABLE categories (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);


CREATE TABLE menu_items (
    id SERIAL PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    description TEXT,
    price NUMERIC(8, 2) NOT NULL,
    category_id INT REFERENCES categories(id) ON DELETE SET NULL
);


CREATE TABLE admins (
    id SERIAL PRIMARY KEY,
    email VARCHAR(150) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL
);


-- heslo administrátora je tajneheslo123, použito 10 solících kol
INSERT INTO admins (email, password_hash)
VALUES ('admin@restaurace.cz', '$2b$10$mS0Pxg05wLjrxNmPiK3jXefjis32suRB69D/rAMvyu9aWaqw8A.6a');


INSERT INTO categories (name) VALUES
    ('Předkrmy'),
    ('Polévky'),
    ('Hlavní jídla'),
    ('Těstoviny a rizota'),
    ('Dezerty');


INSERT INTO menu_items (name, description, price, category_id) VALUES
    ('Bruschetta',            'Opečený chléb s rajčaty, česnekem a bazalkou',         89.00,  1),
    ('Carpaccio z hovězího',  'Tenké plátky hovězího masa s rukolou a parmazánem',   145.00,  1),
    ('Krevety na česneku',    'Restované krevety s česnekem, chilli a citronem',      175.00,  1),
    ('Sýrový talíř',          'Výběr zrajících sýrů s hrozny a ořechy',              165.00,  1),


    ('Hovězí vývar',          'Domácí vývar s nudlemi a zeleninou',                   75.00,  2),
    ('Francouzská cibulačka', 'Zapečená cibulová polévka s krutony a gruyèrem',       95.00,  2),
    ('Gulášová polévka',      'Hustá gulášová polévka s chlebem',                     85.00,  2),


    ('Svíčková na smetaně',   'Tradiční svíčková s houskovým knedlíkem a brusinkami',245.00,  3),
    ('Kuřecí steak',          'Grilované kuřecí prso s bylinkovým máslem a hranolky', 210.00,  3),
    ('Vepřová panenka',       'Pečená vepřová panenka s bramborovým pyré a omáčkou', 255.00,  3),
    ('Losos na grilu',        'Grilovaný losos s citronovou omáčkou a zeleninou',     285.00,  3),
    ('Hovězí burger',         'Domácí burger s čedarem, salátem a hranolky',          225.00,  3),
    ('Vegetariánský řízek',   'Smažený sýrový řízek s bramborovým salátem',          185.00,  3),


    ('Spaghetti Carbonara',   'Spaghetti se slaninou, vejcem a parmazánem',           195.00,  4),
    ('Penne Arrabbiata',      'Penne v pikantní rajčatové omáčce s česnekem',         175.00,  4),
    ('Tagliatelle s lososem', 'Tagliatelle v smetanové omáčce s uzeným lososem',     225.00,  4),
    ('Houbové rizoto',        'Krémové rizoto s lesními houbami a parmazánem',        210.00,  4),


    ('Tiramisu',              'Italský dezert s mascarpone a espressem',              120.00,  5),
    ('Cheesecake',            'New York cheesecake s lesním ovocem',                  115.00,  5),
    ('Čokoládová panna cotta','Panna cotta s hořkou čokoládou a malinami',           110.00,  5);
```