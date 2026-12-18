# Pràctica: el blog «Quadern»

Esta pràctica és individual i opcional. Està pensada per a unes **10 hores** de treball i repassa tot el que has vist als blocs 1 a 6 de la unitat 5: rutes, vistes Blade, controladors, models de dades, formularis, autenticació i autorització.

Construiràs des de zero un blog xicotet amb **usuaris**, **entrades** i **categories**. No hi ha apunts nous: tot el que necessites ja ho has treballat amb el projecte de les etiquetes. Ara toca aplicar-ho a un projecte diferent.

::: tip Com treballar
Segueix les fases per ordre i **comprova en el navegador** que cada fase funciona abans de passar a la següent. 
:::

## 1. Què has de construir

### Part pública

- **Portada** amb les entrades publicades, de la més nova a la més antiga, **paginades de 6 en 6**.
- **Filtre per categoria** a la portada.
- **Detall d'una entrada**: títol, categoria, autor, data i contingut.
- **Registre** i **accés** d'usuaris, i una opció per a **eixir** de la sessió.

### Part privada (panell)

- Un **panell** on cada usuari veu **només les seues entrades** (publicades i esborranys).
- Formularis per a **crear**, **editar** i **esborrar** entrades pròpies.
- Cap usuari pot editar ni esborrar les entrades d'un altre.

### Regles del negoci

- Una entrada està **publicada** si té `published_at` i eixa data ja ha arribat. Si no té data, és un **esborrany**.
- La portada i el detall públic **només** mostren entrades publicades. Si algú demana una entrada no publicada, ha de rebre un **404**.
- Les categories **no es gestionen** des de l'aplicació: s'inclouen amb un seeder.

## 2. Material de partida

Tens un fitxer `blog-vistes.zip` amb les vistes de l'aplicació en **HTML estàtic**, amb els estils de Tailwind ja aplicats. Obri-les en el navegador per a veure com ha de quedar cada pàgina. Llig el `README.md` del ZIP abans de començar.

| Fitxer | Pàgina |
|---|---|
| `index.html` | Portada, filtre i paginació |
| `post.html` | Detall d'una entrada |
| `login.html` | Accés |
| `register.html` | Registre |
| `panel.html` | Les meues entrades |
| `post-create.html` | Formulari de crear entrada |
| `post-edit.html` | Formulari d'editar entrada |
| `error-403.html` i `error-404.html` | Pàgines d'error |

El teu treball amb les vistes consistix a **convertir-les a Blade**: extraure el que es repetix a un layout i a components, i substituir els textos d'exemple per dades reals.

::: warning Atenció
Els HTML mostren **a la vegada** estats que a l'aplicació real apareixen només de vegades: un missatge d'èxit, errors de validació, un esborrany... Els comentaris `<!-- ... -->` t'indiquen quan s'ha de mostrar cada cosa.
:::

## 3. Model de dades

### Taula `categories`

| Columna | Tipus | Notes |
|---|---|---|
| `id` | clau primària | |
| `name` | text | Únic |
| `created_at`, `updated_at` | | |

### Taula `posts`

| Columna | Tipus | Notes |
|---|---|---|
| `id` | clau primària | |
| `user_id` | clau forana a `users` | Si s'esborra l'usuari, s'esborren les seues entrades |
| `category_id` | clau forana a `categories` | No es pot esborrar una categoria amb entrades |
| `title` | text | |
| `body` | text llarg | |
| `published_at` | data | **Pot ser nul** (esborrany) |
| `created_at`, `updated_at` | | |

### Relacions

- Un usuari **té moltes** entrades; una entrada **pertany a** un usuari.
- Una categoria **té moltes** entrades; una entrada **pertany a** una categoria.

### Dades inicials

- Un seeder amb **4 categories**: Cuina, Cultura, Tecnologia i Viatges.
- Un usuari de prova conegut (per exemple, `prova@example.com`) i uns quants usuaris més, creats amb factories.
- Entre 15 i 20 entrades creades amb una factory, repartides entre els usuaris, i **algunes d'elles esborranys**.

## 4. Rutes

Les URL van en valencià i els noms de ruta, en anglés, igual que al projecte de les etiquetes.

| Mètode | URL | Nom | Accés |
|---|---|---|---|
| GET | `/` | `home` | Públic |
| GET | `/entrades/{post}` | `posts.show` | Públic |
| GET | `/accedeix` | `login` | Només convidats |
| POST | `/accedeix` | `login.store` | Només convidats |
| POST | `/ix` | `logout` | Autenticats |
| GET | `/registre` | `register` | Només convidats |
| POST | `/registre` | `register.store` | Només convidats |
| GET | `/panell/entrades` | `panel.posts.index` | Autenticats |
| GET | `/panell/entrades/crea` | `panel.posts.create` | Autenticats |
| POST | `/panell/entrades` | `panel.posts.store` | Autenticats |
| GET | `/panell/entrades/{post}/edita` | `panel.posts.edit` | Autenticats i autor |
| PUT | `/panell/entrades/{post}` | `panel.posts.update` | Autenticats i autor |
| DELETE | `/panell/entrades/{post}` | `panel.posts.destroy` | Autenticats i autor |

## 5. Validació

Totes les validacions van en **Form Requests** i els missatges, en **valencià** (`APP_LOCALE=ca`), com al projecte de les etiquetes.

| Formulari | Camp | Regles |
|---|---|---|
| Entrada | `title` | Obligatori, entre 5 i 120 caràcters |
| Entrada | `category_id` | Obligatori, ha d'existir a `categories` |
| Entrada | `body` | Obligatori, almenys 50 caràcters |
| Entrada | `published_at` | Opcional, ha de ser una data |
| Registre | `name` | Obligatori, màxim 255 caràcters |
| Registre | `email` | Obligatori, correu vàlid, únic a `users` |
| Registre | `password` | Obligatori, almenys 8 caràcters, amb confirmació |
| Accés | `email` i `password` | Obligatoris |

## 6. Fases

### Fase 0. El projecte (30 min)

Crea el projecte amb Sail, comprova que arranca i prepara Tailwind.

::: details Pistes
- Crea un projecte Laravel nou amb Sail, com vas fer al projecte de les etiquetes, i comprova que la pàgina de benvinguda es veu.
- Copia el bloc `@theme` del fitxer `tema.css` del ZIP al teu `resources/css/app.css`. Sense els colors `brand`, `accent` i `ink`, les vistes es veuran sense estils.
- Posa nom a l'aplicació (`APP_NAME`) i configura l'idioma (`APP_LOCALE=ca`).
- Fes un primer *commit* de Git quan tot funcione.
:::

### Fase 1. Rutes i vistes Blade (1 h 30 min · blocs 1 i 2)

Passa les vistes HTML a Blade amb **dades provisionals**, sense base de dades ni controladors encara.

**Què s'ha de poder fer en acabar:**

- Totes les pàgines de la taula de rutes (les públiques i les del panell) es veuen en el navegador amb el seu disseny.
- El layout, el menú i el peu estan en **un únic lloc**.
- Les targetes d'entrada i els elements dels formularis són **components Blade**.

::: details Pistes
- Comença pel layout: busca allò que es repetix en tots els HTML (capçalera, menú, `<main>`, peu) i fica-ho en un component `x-layout` amb un `$slot`.
- El títol de la pàgina canvia en cada vista: passa'l com a atribut o com a *slot* amb nom.
- Crea components per al que es repetix: la targeta d'entrada, l'etiqueta de categoria (`badge`), el botó, els camps del formulari i el missatge d'èxit (*flash*). Pensa a quins HTML es repetix cada cosa.
- El formulari de crear i el d'editar són **pràcticament el mateix HTML**: més endavant convindrà un únic component compartit.
- De moment, les rutes poden ser simples *closures* amb un array d'exemple. Usa `route('nom')` als enllaços, no URL escrites a mà.
- Els enllaços del menú canvien segons l'usuari estiga o no autenticat. Deixa'ls preparats; els activaràs a la fase 5.
:::

### Fase 2. Controladors (1 h · bloc 3)

Substituïx les *closures* per controladors i organitza'ls per carpetes.

**Què s'ha de poder fer en acabar:**

- La pàgina pública i el detall funcionen amb controladors.
- El panell té el seu propi controlador, en una subcarpeta.
- `routes/web.php` queda net, sense lògica.

::: details Pistes
- Crea els controladors amb artisan: `sail artisan make:controller NomController`. Per a una acció única, mira l'opció `--invokable`.
- La portada és un bon candidat a controlador invocable.
- El controlador del panell va a `app/Http/Controllers/Panel`. Recorda com s'importa la carpeta a `routes/web.php`.
- Mentres no hi ha base de dades, guarda l'array d'exemple en una classe pròpia (per exemple, `App\Support\SamplePosts`) amb un mètode per a obtindre-ho tot i un altre per a buscar per `id`. Quan arribes a la fase 3, esta classe s'esborra.
- Si una entrada no existix, ha de donar un 404, no un error de PHP.
:::

### Fase 3. Models de dades (2 h 30 min · bloc 4)

Substituïx les dades provisionals per la base de dades.

**Què s'ha de poder fer en acabar:**

- Les taules existixen i es creen amb **migracions**.
- Hi ha **models Eloquent** amb les relacions de la secció 3.
- `sail artisan migrate:fresh --seed` deixa la base de dades preparada amb categories, usuaris i entrades.
- La portada mostra només les entrades publicades, paginades de 6 en 6, i el **filtre per categoria** funciona.
- No hi ha el problema de les consultes N+1 a la portada.

::: details Pistes
- Pots crear el model, la migració i la factory d'una vegada: `sail artisan make:model Post -mf`. Mira què més pots afegir amb `--help`.
- Recorda les claus foranes i el seu comportament en esborrar (`cascade` i `restrict`) que ja has usat.
- `published_at` ha de ser nul·lable. Mira com convertir-lo a data amb `casts()` per a poder formatar-lo a la vista.
- Els seeders: un per a les categories (`CategorySeeder`) i el `DatabaseSeeder` crida'l i crea els usuaris i les entrades amb les factories. Fes que la factory de `Post` genere alguns esborranys.
- Per a la portada necessites: filtrar per entrades publicades, ordenar-les, filtrar per categoria **només si ve al formulari**, carregar les relacions que la vista usa i paginar.
- Quan canvies del `array` a objectes, les vistes passen de `$post['title']` a `$post->title`. Revisa-les totes.
- Per a provar coses al Tinker, escriu els noms complets de les classes (`App\Models\Post`).
:::

### Fase 4. Formularis i CRUD d'entrades (2 h 30 min · bloc 5)

Fes que el panell permeta gestionar entrades.

**Què s'ha de poder fer en acabar:**

- El panell llista **totes** les entrades (de moment, de tots els usuaris).
- Es pot **crear**, **editar** i **esborrar** una entrada.
- Els errors de validació apareixen sota cada camp, amb el valor anterior conservat i en valencià.
- Després de cada acció, el panell mostra un **missatge d'èxit**.
- Hi ha un **únic** `PostRequest` per a crear i editar, i un únic component de formulari compartit.

::: details Pistes
- Les rutes del panell són el cas típic de `Route::resource`. Pensa quines accions no necessites i com posar les URL en valencià.
- `sail artisan make:request PostRequest`. Les regles són a la secció 5; els missatges, en `messages()` i `attributes()`.
- Als formularis no t'oblides de `@csrf`, i per a actualitzar i esborrar necessites el mètode HTTP correcte (`@method`).
- Mentres no hi ha autenticació, assigna l'autor a la mà (per exemple, el primer usuari de la base de dades). La fase 5 ho canvia.
- Vigila què poses a `#[Fillable]` al model: `user_id` **no** ha de poder omplir-lo l'usuari des del formulari.
- Redirigix després de guardar, editar i esborrar, i envia un missatge flash a la sessió.
- Quan una entrada s'esborra des del panell, comprova que passa el que vols amb la portada.
:::

### Fase 5. Autenticació i autorització (2 h · bloc 6)

Afig usuaris i protegix el panell.

**Què s'ha de poder fer en acabar:**

- Es pot **registrar** un usuari (inicia sessió automàticament), **accedir** i **eixir**.
- Les rutes del panell exigixen sessió; les d'accés i registre, no tindre-la.
- El menú mostra enllaços diferents segons si l'usuari és convidat o està autenticat.
- L'autor de les entrades és **l'usuari autenticat** i el panell mostra **només les seues entrades**.
- Una **Policy** impedix editar i esborrar entrades d'altres usuaris (**403**).
- Els botons *Edita* i *Esborra* del detall només els veu l'autor.
- Hi ha pàgines d'error **403** i **404** amb el disseny del blog.

::: details Pistes
- Els controladors d'accés i de registre van a l'arrel de `app/Http/Controllers`, amb el seu Form Request.
- Si les credencials no són correctes, tornes al formulari amb l'error en el camp del correu, sense perdre el correu escrit. Redirigix després de l'accés al lloc on volia anar l'usuari.
- Regenerar la sessió en accedir i invalidar-la en eixir són passos que no s'han d'oblidar.
- Per als middlewares, mira `auth` i `guest`. En quin lloc de l'aplicació s'indica on redirigir cada cas?
- `sail artisan make:policy PostPolicy --model=Post`. Defineix `update` i `delete`; aplica-la als controladors amb `Gate::authorize` i a les vistes amb `@can`.
- El panell ha de filtrar per usuari: fes-ho a través de la relació de l'usuari amb les seues entrades, no amb un `where` escrit a mà.
- Per a les pàgines d'error, crea `resources/views/errors/403.blade.php` i `404.blade.php`.
- Revisa que el menú i el botó de la portada («Escriu la teua entrada») reaccionen a si hi ha sessió.
:::

## 7. Llista de comprovació

Abans de donar la pràctica per acabada, comprova que tot això funciona.

**Rutes i vistes**
- [ ] Les nou pàgines HTML s'han convertit a Blade i es veuen igual que l'original.
- [ ] Hi ha un layout únic i components per a la targeta, el *badge*, el botó, els camps del formulari i el missatge flash.
- [ ] Tots els enllaços usen `route()`, no URL escrites a mà.

**Controladors**
- [ ] `routes/web.php` no conté lògica, només rutes.
- [ ] Els controladors del panell estan en una subcarpeta.

**Models de dades**
- [ ] Les migracions, models, factories i seeders estan creats i `migrate:fresh --seed` funciona.
- [ ] Les relacions `user ↔ posts` i `category ↔ posts` estan definides als dos costats.
- [ ] La portada mostra només entrades publicades, paginades de 6 en 6, i filtra per categoria.
- [ ] No hi ha consultes N+1 a la portada.

**Formularis**
- [ ] Es pot crear, editar i esborrar una entrada des del panell.
- [ ] Els errors de validació surten en valencià, sota cada camp, i els valors anteriors es conserven.
- [ ] Hi ha un únic `PostRequest` i un únic component de formulari per a crear i editar.
- [ ] Després de cada acció hi ha un missatge d'èxit.

**Autenticació i autorització**
- [ ] El registre, l'accés i la eixida funcionen.
- [ ] El panell i les accions de crear, editar i esborrar exigixen sessió.
- [ ] L'autor de les entrades és l'usuari autenticat; no es pot alterar des del formulari.
- [ ] El panell només mostra les entrades de l'usuari.
- [ ] La Policy impedix tocar les entrades dels altres, i les pàgines 403 i 404 es veuen amb el disseny del blog.

## 8. Proves manuals

Prova cada cas i comprova que el resultat és l'esperat.

| Cas | Resultat esperat |
|---|---|
| Entrar a `/panell/entrades` sense haver iniciat sessió | Et redirigix a l'accés |
| Entrar a `/accedeix` amb la sessió iniciada | Et redirigix al panell |
| Accedir amb una contrasenya incorrecta | Torna al formulari amb l'error i el correu escrit |
| Registrar-te amb un correu que ja existix | Error de validació en el camp del correu |
| Crear una entrada amb el títol «Hola» | Error: el títol és massa curt; es conserva la resta del formulari |
| Crear una entrada sense data de publicació | Es guarda com a esborrany i **no** apareix a la portada |
| Obrir `/entrades/{id}` d'un esborrany | 404 |
| Obrir `/entrades/9999` | 404 |
| Filtrar la portada per una categoria | Només apareixen les entrades d'eixa categoria |
| Usuari A obri `/panell/entrades/{id}/edita` d'una entrada de l'usuari B | 403 |
| Usuari A envia un DELETE sobre una entrada de l'usuari B | 403 |
| Veure el detall d'una entrada pròpia | Es veuen els botons *Edita* i *Esborra* |
| Veure el detall d'una entrada d'un altre | **No** es veuen eixos botons |
| Ixir de la sessió | Tornes a la portada amb un missatge |

## 9. Reptes opcionals

Si has acabat i et sobra temps, tria'n un.

- Fes que les URL de les entrades usen un **`slug`** (`/entrades/un-cap-de-setmana-a-la-serra-despada`) en lloc de l'`id`.
- Afig a la portada un **comptador d'entrades per categoria** al filtre.
- Mostra al panell **quantes entrades** tens publicades i quantes en esborrany.
- Escriu **un test** que comprove que un usuari no pot esborrar l'entrada d'un altre.
