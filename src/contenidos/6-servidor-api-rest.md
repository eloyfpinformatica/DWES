# Unitat 6. Servidor API REST amb Laravel

Fins ara hem utilitzat Laravel com a **servidor web**: el navegador demanava una pàgina i Laravel responia amb HTML ja pintat. En aquesta unitat canviem el paper del servidor: passarà a ser una **API REST**, és a dir, un servei que no entrega pàgines, sinó **dades en format JSON** perquè les consumisca qualsevol client (una aplicació mòbil, una pàgina feta amb JavaScript, un altre servidor...).

![u6_intro](./media/u6_intro.webp)

Per donar continuïtat al treball, ho farem sobre el projecte **etiquetes** que hem desenvolupat a la unitat 5. Els models, les migracions, les factories, la Policy, els Form Requests i la regla `Ean13` ja existeixen: el que construirem ara és una nova «porta d'entrada» al mateix projecte.

::: info Què queda fora d'aquesta unitat
La **pujada** de la foto de l'etiqueta no forma part de l'API: a l'API crearem i modificarem etiquetes sense foto (la columna `photo_path` és opcional). Sí que **llegirem** la foto: l'API retornarà la seua URL si l'etiqueta en té. També oferirem el PDF de l'etiqueta i el seu enviament per correu.
:::

**Temporalització:** 7 hores



::: details **Resultats d'aprenentatge:** 
**RA7. Desenvolupa serveis web reutilitzables i accessibles mitjançant protocols web, verificant el seu funcionament.**

Criteris d'avaluació:

a) S'han reconegut les característiques pròpies i l'àmbit d'aplicació dels serveis web.

b) S'han reconegut els avantatges d'utilitzar serveis web per a proporcionar accés a funcionalitats incorporades a la lògica de negoci d'una aplicació.

c) S'han identificat les tecnologies i els protocols implicats en el consum de serveis web.

d) S'han utilitzat els estàndards i arquitectures més difosos i implicats en el desenvolupament de serveis web.

e) S'ha programat un servei web.

f) S'ha verificat el funcionament del servei web.

g) S'ha consumit el servei web.

h) S'ha documentat un servei web.

**RA9. Desenvolupa aplicacions web híbrides seleccionant i utilitzant tecnologies, frameworks servidor i repositoris heterogenis d'informació.**

Criterios de evaluación:

a) S'han reconegut els avantatges que proporciona la reutilització de codi i l'aprofitament d'informació ja existent.

b) S'han identificat tecnologies i frameworks aplicables en la creació d'aplicacions web híbrides.

c) S'ha creat una aplicació web que recupere i processe repositoris d'informació ja existents.

d) S'han creat repositoris específics a partir d'informació existent en magatzems d'informació.

e) S'han utilitzat llibreries de codi i frameworks per a incorporar funcionalitats específiques a una aplicació web.

f) S'han programat serveis i aplicacions web utilitzant com a base informació i codi generats per tercers.

g) S'han analitzat i utilitzat llibreries de codi relacionades amb Big data i intel·ligència de negocis, per a incorporar anàlisis i intel·ligència de dades provinent de repositoris.

h) S'han provat, depurat i documentat les aplicacions generades.

:::

## Índex de la unitat

| # | Punt |
|---|---|
| 1 | De la web a l'API REST | 
| 2 | Preparar l'API: Sanctum i `routes/api.php` | 
| 3 | Bruno: el nostre client de proves |
| 4 | Primer endpoint: categories | 
| 5 | Llistat d'etiquetes amb API Resources |
| 6 | Detall d'etiqueta i errors 404 en JSON |
| 7 | Registre amb token | 
| 8 | Login i logout | 
| 9 | Crear una etiqueta | 
| 10 | Actualitzar i esborrar | 
| 11 | Autorització amb la Policy | 
| 12 | Una resposta que no és JSON: el PDF |
| 13 | Enviar el PDF per correu | 
| 14 | Errors amb un format únic | 
| 15 | Límit de peticions i habilitats del token | 
| 16 | Errors comuns i punt de control |

---

## 1. De la web a l'API REST

### 1.1 Què és una API REST

Una **API** (*Application Programming Interface*) és la manera en què un programa ofereix els seus serveis a un altre programa. Una API **REST** fa això sobre HTTP, el mateix protocol que ja coneixem, i segueix tres idees senzilles:

- Tot el que ofereix és un **recurs** (una etiqueta, una categoria, un usuari) identificat per una **URL**.
- L'operació que volem fer sobre el recurs l'indica el **verb HTTP** (`GET`, `POST`, `PUT`...).
- La resposta és un **codi d'estat** més un **cos** en JSON.

::: info Què és JSON?
**JSON** (*JavaScript Object Notation*) és un format de text per representar dades. Els objectes van entre claus `{}`, les llistes entre claudàtors `[]` i cada dada és una parella `"clau": valor`. És el format estàndard de les API perquè qualsevol llenguatge sap llegir-lo i escriure'l.
:::

### 1.2 Què canvia respecte a la web

El projecte és el mateix, però la conversa entre client i servidor canvia en quasi tot:

| | Web (unitats anteriors) | API REST |
|---|---|---|
| Què retorna | HTML (vistes Blade) | JSON |
| Qui és el client | El navegador | Qualsevol programa (Bruno, una app, JavaScript...) |
| Errors | Una pàgina d'error o una redirecció amb missatges | Un codi d'estat i un JSON amb l'error |
| Autenticació | Sessió i cookie | Token en una capçalera |
| Formularis | `@csrf`, `old()`, `@error` | No hi ha: el client envia JSON |
| Fitxer de rutes | `routes/web.php` | `routes/api.php` |
| Controladors | `App\Http\Controllers` | `App\Http\Controllers\Api` |

Fixa't que la **lògica de negoci no canvia**: una etiqueta continua tenint les mateixes regles de validació i la mateixa Policy. Només canvia la forma d'entrar les dades i de tornar la resposta. Per això reaprofitarem tant de codi.

### 1.3 Recursos i verbs HTTP

En una API les URL **identifiquen recursos** i, per això, s'escriuen amb **noms en plural**, no amb verbs. El verb HTTP ja diu l'acció:

| Verb | URL | Acció |
|---|---|---|
| `GET` | `/api/v1/labels` | Llistar etiquetes |
| `GET` | `/api/v1/labels/3` | Veure l'etiqueta 3 |
| `POST` | `/api/v1/labels` | Crear una etiqueta |
| `PUT` / `PATCH` | `/api/v1/labels/3` | Modificar l'etiqueta 3 |
| `DELETE` | `/api/v1/labels/3` | Esborrar l'etiqueta 3 |

::: tip Bona pràctica
Escriu `/labels` i no `/getLabels` ni `/crearEtiqueta`. Si el verb ja va al mètode HTTP, repetir-lo a la URL és redundant i trenca la convenció que tothom espera d'una API.
:::

::: info Per què les URL de l'API van en anglés
A la web hem posat les URL en valencià (`/etiquetes`) perquè les veu l'usuari. Una API la consumeixen programes i programadors, i per convenció s'escriu en anglés, igual que els noms de les columnes i dels camps JSON. Per això en aquesta unitat parlarem de `/api/v1/labels`.
:::

El `v1` és la **versió** de l'API. Si en el futur hi ha canvis incompatibles, es publicaria una `v2` sense trencar els clients que encara utilitzen la `v1`.

### 1.4 Una petició i una resposta

Així és, a baix nivell, la conversa quan un client demana l'etiqueta 3. **Petició:**

```http
GET /api/v1/labels/3 HTTP/1.1
Host: localhost
Accept: application/json
```

**Resposta:**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "id": 3,
    "product": "Tomaca de penjar",
    "variety": "Ramellet",
    "origin": "Alacant"
  }
}
```

Tres coses a observar:

- La capçalera `Accept: application/json` li diu a Laravel que el client **espera JSON**. Més endavant veurem que oblidar-la provoca errors molt confusos.
- La resposta té una línia d'estat (`200 OK`) i un cos en JSON.
- Les dades van dins d'una clau `data`. És l'estructura que farem servir a tota l'API. El format real de l'etiqueta el construirem al punt 5.

### 1.5 Codis d'estat HTTP

El codi d'estat és el primer que mira un client per saber si tot ha anat bé. Els agrupem per la primera xifra:

| Codi | Significat | Quan l'usarem |
|---|---|---|
| `200 OK` | Tot correcte | Llistats, detall, modificació |
| `201 Created` | Recurs creat | Crear etiqueta, registre |
| `204 No Content` | Correcte i sense cos | Esborrar, logout |
| `401 Unauthorized` | No estàs autenticat | Falta el token o no és vàlid |
| `403 Forbidden` | Estàs autenticat però no tens permís | Editar l'etiqueta d'un altre usuari |
| `404 Not Found` | El recurs no existeix | `/labels/9999` |
| `422 Unprocessable Content` | Les dades no passen la validació | Camps incorrectes en crear |
| `429 Too Many Requests` | Massa peticions | Límit de peticions |
| `500 Internal Server Error` | Error del servidor | Un error nostre |

La regla de les xifres: **2xx** és èxit, **4xx** és culpa del client i **5xx** és culpa del servidor.

### 1.6 Sense sessió: el token

A la web, després de fer login Laravel guarda una **sessió** al servidor i li envia al navegador una **cookie** amb l'identificador. El navegador la torna a enviar automàticament en cada petició, i així el servidor sap qui som.

Una API no pot comptar amb això: el client pot ser una aplicació mòbil o un programa que no gestiona cookies. Per això una API és **sense estat** (*stateless*): el servidor no recorda res entre peticions i **cada petició ha de portar tot el que necessita**, també la identitat de qui la fa. Això es fa amb un **token**.

::: info Què és un token?
Un **token** és una cadena llarga i aleatòria que el servidor lliura al client quan fa login correctament. El client la guarda i l'envia en cada petició que requerisca autenticació, a la capçalera `Authorization`:

```http
Authorization: Bearer 1|aB3dE...
```

*Bearer* significa «portador»: qui porta el token és tractat com el seu propietari. Per això el token es tracta com una contrasenya: no es mostra, no es comparteix i es revoca quan ja no fa falta.
:::

Com que no hi ha cookies ni formularis HTML, a l'API **no existeix `@csrf`**: la protecció CSRF només té sentit quan el navegador envia credencials de manera automàtica, i amb un token en una capçalera açò no passa.

### 1.7 Mapa de l'API que construirem

Aquests seran els *endpoints* finals de la unitat. Els anirem construint un a un:

| Verb | URL | Autenticació | Punt |
|---|---|---|---|
| `GET` | `/api/v1/categories` | No | 4 |
| `GET` | `/api/v1/labels` | No | 5 |
| `GET` | `/api/v1/labels/{label}` | No | 6 |
| `POST` | `/api/v1/register` | No | 7 |
| `POST` | `/api/v1/login` | No | 8 |
| `POST` | `/api/v1/logout` | Token | 8 |
| `POST` | `/api/v1/labels` | Token | 9 |
| `PUT` / `PATCH` | `/api/v1/labels/{label}` | Token i propietari | 10 |
| `DELETE` | `/api/v1/labels/{label}` | Token i propietari | 10 |
| `GET` | `/api/v1/me/labels` | Token | 11 |
| `GET` | `/api/v1/labels/{label}/pdf` | Token i propietari | 12 |
| `POST` | `/api/v1/labels/{label}/pdf/send` | Token i propietari | 13 |

### 1.8 Punt de control

Abans de continuar, comprova que pots respondre:

- [ ] Quina diferència hi ha entre el que retorna una ruta de `web.php` i una d'`api.php`?
- [ ] Per què la URL és `/labels` i no `/getLabels`?
- [ ] Quin codi d'estat retornaries per a una etiqueta inexistent? I per a una dada que no passa la validació?
- [ ] Quina diferència hi ha entre un `401` i un `403`?
- [ ] Per què una API no utilitza sessions i cookies, i què usa en el seu lloc?

## 2. Preparar l'API: Sanctum i `routes/api.php`

Un projecte Laravel nou no porta l'API activada. En aquest punt la deixem preparada: un fitxer de rutes propi, el paquet que gestiona els tokens i una ruta de prova.

### 2.1 Instal·lar l'API

Laravel ho fa tot amb una sola comanda:

```bash
sail artisan install:api
```

::: info Què és Laravel Sanctum?
**Sanctum** és el paquet oficial de Laravel per autenticar mitjançant tokens. Genera els tokens, els guarda a la base de dades i comprova que cada petició en porte un de vàlid. És la solució més senzilla per a una API pròpia, sense la complexitat d'OAuth.
:::

És possible que la comanda et pregunte si vols executar les migracions pendents. Respon que sí; si no, executa després `sail artisan migrate`.

### 2.2 Què ha canviat al projecte

Mira què ha tocat la instal·lació amb Git:

```bash
git status --short -uall
```

Hi has de veure, almenys, aquests canvis:

- `composer.json` i `composer.lock`: s'ha afegit Sanctum.
- `routes/api.php`: fitxer nou on viuran les rutes de l'API.
- `bootstrap/app.php`: ara carrega també el fitxer de rutes de l'API.
- Una migració nova de la taula `personal_access_tokens`: ací es guardaran els tokens.

Fixa't en el que ha passat a `bootstrap/app.php`:

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    api: __DIR__.'/../routes/api.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
)
```

La línia `api:` és la que registra el fitxer. Laravel afig **automàticament el prefix `/api`** a totes les rutes que hi escrivim: una ruta `labels` a `routes/api.php` s'atén a `/api/labels`.

### 2.3 Versionar l'API: el prefix `v1`

El prefix `/api` ja el tenim; el `v1` l'hem d'afegir nosaltres amb un grup de rutes. A més, posarem el prefix `api.v1.` als **noms** de les rutes.

::: warning Els noms de ruta no es poden repetir
A `web.php` ja existeix una ruta anomenada `labels.show`. Si a l'API en defineixes una amb el mateix nom, Laravel només en pot recordar una i el `route('labels.show', ...)` de les vistes pot acabar apuntant a la URL de l'API. Per això a l'API tots els noms començaran per `api.v1.`.
:::

Obri `routes/api.php` i escriu una ruta de prova:

```php
<?php

use Illuminate\Support\Facades\Route;

Route::prefix('v1')->name('api.v1.')->group(function () {
    Route::get('ping', fn () => response()->json(['message' => 'pong']))->name('ping');
});
```

La closure és **provisional**: la tindrem fins al punt 4 i després l'esborrarem. Els controladors de veritat, com a la unitat 5, aniran a una carpeta pròpia: `app/Http/Controllers/Api`.

Comprova que Laravel ha registrat la ruta:

```bash
sail artisan route:list --path=api
```

Has de veure `GET|HEAD api/v1/ping` amb el nom `api.v1.ping`. Obri ara al navegador `http://localhost:8000/api/v1/ping` (adapta el port al teu `APP_URL`). Ha de mostrar:

```json
{"message":"pong"}
```

Encara no tenim Bruno, per això fem la primera prova amb el navegador. Al punt 3 la repetirem amb el client de veritat.

### 2.4 Preparar el model `User` per emetre tokens

Perquè un usuari puga tindre tokens, el model ha d'utilitzar el *trait* de Sanctum. Obri `app/Models/User.php`, importa la classe i afig-la al `use` de dins de la classe, davant dels que ja hi ha:

```php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;

    // ... la resta de la classe no canvia
}
```

::: info Què afig `HasApiTokens` al model?
Un *trait* és un conjunt de mètodes que una classe pot «importar» amb `use`. `HasApiTokens` dona a cada usuari el mètode `createToken()` per generar un token nou, la relació `tokens()` per consultar o esborrar els seus tokens i el mètode `currentAccessToken()` per saber amb quin token ha arribat la petició actual. Els utilitzarem als punts 7 i 8.
:::

::: warning Si t'oblides d'aquest pas
No notaràs res fins al punt 7, quan intentes crear el token i apareix l'error `Call to undefined method App\Models\User::createToken()`. Si el veus, torna ací.
:::

### 2.5 El guard `auth:sanctum`

Per protegir una ruta hi posarem el middleware `auth:sanctum`:

```php
Route::get('...', ...)->middleware('auth:sanctum');
```

::: info Què és un guard?
Un *guard* diu a Laravel **com** ha d'identificar l'usuari d'una petició. A la web, el guard `web` mira la cookie de sessió. El guard `sanctum` mira la capçalera `Authorization: Bearer ...` i busca el token a la taula `personal_access_tokens`. Si no n'hi ha cap de vàlid, la petició s'atura amb un `401`.
:::

Encara no el necessitem: el posarem a les rutes protegides a partir del punt 8.

### 2.6 Punt de control

- [ ] `git status --short -uall` mostra `routes/api.php` i la migració de `personal_access_tokens`.
- [ ] `sail artisan migrate:status` indica que la migració de `personal_access_tokens` està executada.
- [ ] `sail artisan route:list --path=api` mostra `api/v1/ping`.
- [ ] `http://localhost:8000/api/v1/ping` retorna `{"message":"pong"}`.
- [ ] El model `User` utilitza `HasApiTokens`.


## 3. Bruno: el nostre client de proves

Al punt anterior hem comprovat la ruta `ping` amb el navegador, però el navegador no ens val per a una API: només sap fer peticions `GET` des de la barra d'adreces i no ens deixa triar capçaleres ni enviar un cos JSON. Necessitem un **client d'API**.

::: info Què és un client d'API?
Un **client d'API** és un programa que permet construir una petició HTTP a mà (verb, URL, capçaleres i cos), enviar-la al servidor i veure amb detall la resposta: codi d'estat, capçaleres, cos i temps. Existeixen molts (Postman, Insomnia, Thunder Client...). En aquesta unitat utilitzarem **Bruno**, però els conceptes són els mateixos en qualsevol d'ells.
:::

### 3.1 Instal·lar Bruno

Bruno és gratuït i de codi obert. Descarrega'l de [usebruno.com](https://www.usebruno.com) i instal·la'l al teu ordinador (el client s'executa fora de Sail; arriba al servidor a través de `localhost`).

### 3.2 Crear la col·lecció

Una **col·lecció** és el conjunt de totes les peticions d'un projecte. Crea'n una amb el nom `etiquetes-api` i, quan et pregunte on guardar-la, tria una carpeta **dins del projecte**, per exemple `bruno/`.

::: tip Bona pràctica
Bruno guarda cada petició com un fitxer de text pla (extensió `.bru`) dins de la carpeta de la col·lecció. Si la col·lecció està dins del projecte, queda **versionada amb Git** al costat del codi i es pot compartir o recuperar com la resta de fitxers. Pots comprovar-ho amb `git status --short -uall`.
:::

### 3.3 Un entorn amb la URL base

Totes les peticions comencen per la mateixa adreça (`http://localhost:8000/api/v1`). Per no repetir-la en cada petició, la guardarem en una **variable d'entorn**.

1. Obri el menú d'entorns de la col·lecció i crea'n un de nou amb el nom `Local`.
2. Afig una variable `baseUrl` amb el valor `http://localhost:8000/api/v1` (adapta el port al teu `APP_URL`).
3. Selecciona l'entorn `Local` com a actiu.

A partir d'ara, en qualsevol URL escriurem <span v-pre>`{{baseUrl}}`</span> i Bruno el substituirà pel valor. Si algun dia l'API canvia de port o de servidor, només hi ha un lloc per modificar.

### 3.4 La capçalera `Accept: application/json`

Com hem vist al punt 1, cada petició ha d'indicar que espera JSON. En lloc d'afegir-ho a mà a cada petició, ho posarem una sola vegada **per a tota la col·lecció**:

1. Obri la configuració de la col·lecció.
2. Ves a la pestanya de capçaleres (*Headers*).
3. Afig la capçalera `Accept` amb el valor `application/json`.

Totes les peticions de la col·lecció l'heretaran. Al punt 6 veurem què passa quan aquesta capçalera falta.

### 3.5 La primera petició: `ping`

Crea una petició nova a la col·lecció amb aquestes dades:

| Camp | Valor |
|---|---|
| Nom | `Ping` |
| Verb | `GET` |
| URL | `{{baseUrl}}/ping` |

Envia-la. Observa la resposta:

- **Estat:** `200 OK`.
- **Cos (*Body*):** `{"message":"pong"}`.
- **Capçaleres (*Headers*):** busca `Content-Type: application/json`.
- També veuràs el **temps** de la resposta i la **mida**.

Aquest mateix procés (verb, URL, capçaleres, cos i lectura de la resposta) és el que farem a tots els punts de la unitat.

### 3.6 Organitzar la col·lecció

A mesura que construïm els endpoints, afegirem les peticions a carpetes per recurs. Crea ara les carpetes `Auth`, `Categories` i `Labels`: de moment estaran buides i les anirem omplint.

Mou la petició `Ping` fora de les carpetes (la deixem a l'arrel): la ruta desapareixerà al punt 4, però de moment ens serveix per comprovar que l'entorn funciona.

### 3.7 El token, més endavant

Quan arribem al login (punt 8), necessitarem enviar el token a cada petició protegida. Bruno ho permet guardant el token en una variable i configurant l'autenticació de la col·lecció per utilitzar-lo. Ho muntarem en aquell punt, quan ja tinguem un token real.

### 3.8 Punt de control

- [ ] Bruno està instal·lat i la col·lecció `etiquetes-api` està dins del projecte.
- [ ] L'entorn `Local` té la variable `baseUrl` i està seleccionat.
- [ ] La col·lecció té la capçalera `Accept: application/json`.
- [ ] La petició `GET {{baseUrl}}/ping` retorna `200 OK` i `{"message":"pong"}`.
- [ ] `git status --short -uall` mostra els fitxers `.bru` nous.


## 4. Primer endpoint: categories

Comencem per l'endpoint més senzill de tota l'API: el llistat de categories. Només es pot llegir, no necessita autenticació i no té paràgrafs de lògica. Ens servirà per veure el patró que repetirem a la resta: **ruta → controlador → resposta JSON**.

### 4.1 El controlador de l'API

Els controladors de l'API viuen en una subcarpeta pròpia, igual que els del panell. Crea el primer amb Artisan:

```bash
sail artisan make:controller Api/CategoryController
```

Això crea `app/Http/Controllers/Api/CategoryController.php`, amb l'espai de noms `App\Http\Controllers\Api`. Fixa't que el nom de la classe, `CategoryController`, també existiria a la web; l'espai de noms és el que les distingeix, i per això a les rutes importarem la classe completa.

### 4.2 Primera versió: retornar els models directament

Escriu el mètode `index`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Category;

class CategoryController extends Controller
{
    public function index()
    {
        return Category::orderBy('name')->get();
    }
}
```

Fixa't que no cal cap vista ni cap `response()->json()`. Quan un controlador retorna una col·lecció de models, Laravel la converteix **automàticament a JSON**. Les categories van ordenades per nom perquè la resposta siga sempre previsible.

Ara registra la ruta. A `routes/api.php`, **esborra la ruta `ping`** (ja ha complit la seua funció) i deixa el grup així:

```php
<?php

use App\Http\Controllers\Api\CategoryController;
use Illuminate\Support\Facades\Route;

Route::prefix('v1')->name('api.v1.')->group(function () {
    Route::get('categories', [CategoryController::class, 'index'])->name('categories.index');
});
```

Comprova-ho amb Artisan:

```bash
sail artisan route:list --path=api
```

Ha d'aparéixer `GET|HEAD api/v1/categories` amb el nom `api.v1.categories.index`.

### 4.3 Provar-ho amb Bruno

A Bruno, **esborra la petició `Ping`** i crea dins de la carpeta `Categories` una petició nova:

| Camp | Valor |
|---|---|
| Nom | `Llistat de categories` |
| Verb | `GET` |
| URL | `{{baseUrl}}/categories` |

Envia-la. Has de rebre un `200 OK` i un cos com aquest (les teues categories poden ser unes altres):

```json
[
  {
    "id": 1,
    "name": "Fruites",
    "created_at": "2026-12-16T09:30:00.000000Z",
    "updated_at": "2026-12-16T09:30:00.000000Z"
  },
  {
    "id": 2,
    "name": "Verdures",
    "created_at": "2026-12-16T09:30:00.000000Z",
    "updated_at": "2026-12-16T09:30:00.000000Z"
  }
]
```

### 4.4 El problema de retornar el model tal qual

Funciona, però no és una bona idea, per tres motius:

- **Surt tot el que hi ha a la taula**, també les columnes que el client no necessita (`created_at`, `updated_at`). Si demà la taula guarda una dada interna, també eixirà a l'API sense que ningú ho haja decidit.
- **L'API queda lligada a la base de dades.** Si canviem el nom d'una columna, el contracte amb els clients es trenca.
- **No hi ha lloc on decidir el format**: el nom dels camps, les dates, les relacions, els camps calculats...

La solució és posar una capa entre el model i el JSON: una **API Resource**.

::: info Què és una API Resource?
Una **API Resource** és una classe que rep un model i decideix **exactament** quines dades s'envien al client i amb quin format. És l'equivalent, per a l'API, del que és una vista Blade per a la web: el controlador obté les dades i el Resource les «pinta», però en JSON.
:::

### 4.5 Crear el Resource

```bash
sail artisan make:resource CategoryResource
```

Això crea `app/Http/Resources/CategoryResource.php`. Dins del mètode `toArray()` escrivim els camps que volem publicar:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class CategoryResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
        ];
    }
}
```

Dins del Resource, `$this` representa **el model que s'està transformant** (en aquest cas, una categoria). Per això podem escriure `$this->name` i no cal cap variable.

### 4.6 Utilitzar el Resource al controlador

Canvia el mètode `index` perquè transforme cada categoria amb el Resource:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Resources\CategoryResource;
use App\Models\Category;
use Illuminate\Http\Resources\Json\AnonymousResourceCollection;

class CategoryController extends Controller
{
    public function index(): AnonymousResourceCollection
    {
        return CategoryResource::collection(Category::orderBy('name')->get());
    }
}
```

`CategoryResource::collection(...)` aplica el Resource a **cada** element de la col·lecció. El tipus de retorn `AnonymousResourceCollection` és el que retorna aquest mètode estàtic.

Torna a enviar la petició de Bruno. La resposta ha canviat:

```json
{
  "data": [
    { "id": 1, "name": "Fruites" },
    { "id": 2, "name": "Verdures" }
  ]
}
```

Hi ha dos canvis importants:

1. Cada categoria només porta els dos camps que hem triat.
2. Les dades ja no van soltes: Laravel les **envolta dins de la clau `data`**. És el format que ja vam avançar al punt 1 i el que mantindrem a tota l'API. Deixa espai per afegir, a part, informació addicional com la paginació, que vorem al punt 5.

::: tip Bona pràctica
Utilitza sempre un Resource per a les respostes de l'API, **encara que el model siga molt simple**. Quan l'API cresca, ja tindràs el lloc on decidir què es publica, i evitaràs filtrar sense voler dades que no tocaven.
:::

### 4.7 Per què no paginem les categories

Al punt 5 paginarem les etiquetes, però les categories no. És una llista **curta i tancada** (les crea el seeder, no els usuaris) i el client la necessita sencera, per exemple per omplir un desplegable. Paginar-la només faria la vida més difícil al client.

### 4.8 Punt de control

- [ ] Existeixen `Api/CategoryController` i `CategoryResource`.
- [ ] `sail artisan route:list --path=api` mostra `api/v1/categories` (i ja no `api/v1/ping`).
- [ ] La petició de Bruno retorna `200 OK`.
- [ ] La resposta té la clau `data` i cada categoria només porta `id` i `name`.
- [ ] La petició `Ping` ja no existeix a la col·lecció.


## 5. Llistat d'etiquetes amb API Resources

Ara arribem al cor de l'API: el llistat d'etiquetes. Reutilitzarem el patró del punt anterior (ruta → controlador → Resource) i hi afegirem tres coses noves: relacions, paginació i filtre.

### 5.1 El controlador i la ruta

Crea el controlador:

```bash
sail artisan make:controller Api/LabelController
```

De moment només necessita el mètode `index`. El deixem en blanc i registrem la ruta. A `routes/api.php`:

```php
<?php

use App\Http\Controllers\Api\CategoryController;
use App\Http\Controllers\Api\LabelController;
use Illuminate\Support\Facades\Route;

Route::prefix('v1')->name('api.v1.')->group(function () {
    Route::get('categories', [CategoryController::class, 'index'])->name('categories.index');

    Route::apiResource('labels', LabelController::class)->only('index');
});
```

::: info Què és `Route::apiResource`?
És l'equivalent per a l'API del `Route::resource` que vam utilitzar al bloc 5. Amb una sola línia registra les rutes del CRUD d'un recurs, **sense** les de `create` i `edit`, perquè una API no serveix formularis:

| Verb | URL | Mètode del controlador | Nom |
|---|---|---|---|
| `GET` | `/labels` | `index` | `labels.index` |
| `POST` | `/labels` | `store` | `labels.store` |
| `GET` | `/labels/{label}` | `show` | `labels.show` |
| `PUT` / `PATCH` | `/labels/{label}` | `update` | `labels.update` |
| `DELETE` | `/labels/{label}` | `destroy` | `labels.destroy` |

Amb `->only('index')` en registrem només la primera. A mesura que avancem en la unitat, afegirem les altres. Els noms queden amb el prefix del grup: `api.v1.labels.index`.
:::

### 5.2 El `LabelResource`

```bash
sail artisan make:resource LabelResource
```

Obri `app/Http/Resources/LabelResource.php` i escriu els camps que volem publicar:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;
use Illuminate\Support\Facades\Storage;

class LabelResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'product' => $this->product,
            'variety' => $this->variety,
            'category' => new CategoryResource($this->whenLoaded('category')),
            'author' => $this->whenLoaded('user', fn () => $this->user->name),
            'net_weight_g' => $this->net_weight_g,
            'caliber' => $this->caliber,
            'origin' => $this->origin,
            'batch' => $this->batch,
            'packer' => $this->packer,
            'product_code' => $this->product_code,
            'barcode' => $this->barcode,
            'packaged_at' => $this->packaged_at->toDateString(),
            'description' => $this->description,
            'photo_url' => $this->photo_path
                ? Storage::disk('public')->url($this->photo_path)
                : null,
        ];
    }
}
```

Fixa't en les decisions que hem pres:

- **No publiquem `user_id` ni `category_id`.** El client no necessita els identificadors interns: rep la categoria completa i el nom de l'autor.
- **`packaged_at` va en format ISO (`2026-12-01`)**, no en `d/m/Y`. El format `d/m/Y` és per a persones; una API s'ha d'entendre amb qualsevol programa i en qualsevol país.
- **`net_weight_g` conserva la unitat al nom**, així el client no ha d'endevinar si són grams o quilos.
- **`photo_url` retorna la URL completa de la foto o `null`**. Mai no publiquem el camí intern (`photo_path`).

::: info Com es construeix `photo_url`
`Storage::disk('public')->url(...)` genera l'adreça pública del fitxer a partir del disc `public` que vam configurar al bloc 7: `APP_URL` més `/storage/` més el camí de la foto. Per això:

- necessites haver executat `sail artisan storage:link` (ja ho vas fer al bloc 7), i
- si `APP_URL` no coincideix amb el port o el domini que utilitzes, la URL eixirà trencada. El client rep una adreça que no existeix.

Només és de **lectura**: l'API no permet pujar fotos.
:::

### 5.3 Les relacions: `whenLoaded` i `with()`

Observa dues línies del Resource:

```php
'category' => new CategoryResource($this->whenLoaded('category')),
'author' => $this->whenLoaded('user', fn () => $this->user->name),
```

::: info Què fa `whenLoaded`?
`whenLoaded('category')` diu: «inclou aquest camp **només si la relació ja ha estat carregada**». Si no ho està, el camp **desapareix** de la resposta. El Resource no va a la base de dades a buscar la categoria per ell mateix: és el controlador qui decideix quines relacions es carreguen amb `with()`. Això evita que, sense voler, cada etiqueta dispare una consulta nova (el problema N+1 que ja vam estudiar al bloc 4).
:::

Escriu el controlador **sense** `with()` i comprova què passa:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Resources\LabelResource;
use App\Models\Label;
use Illuminate\Http\Resources\Json\AnonymousResourceCollection;

class LabelController extends Controller
{
    public function index(): AnonymousResourceCollection
    {
        return LabelResource::collection(Label::latest('id')->get());
    }
}
```

A Bruno, crea dins de la carpeta `Labels` una petició `Llistat d'etiquetes` (`GET {{baseUrl}}/labels`) i envia-la. Totes les etiquetes surten **sense** els camps `category` i `author`, i no hi ha cap error.

::: warning Una trampa silenciosa
`whenLoaded` evita les consultes extra, però si t'oblides del `with()` no et dona cap error: els camps simplement no apareixen i l'API està retornant una resposta incompleta. Quan una relació «desapareix» de la resposta, el primer que has de mirar és el `with()` del controlador.
:::

Ara corregeix-ho carregant les relacions:

```php
public function index(): AnonymousResourceCollection
{
    $labels = Label::with(['category', 'user'])
        ->latest('id')
        ->get();

    return LabelResource::collection($labels);
}
```

Torna a enviar la petició: ja apareixen `category` i `author`.

::: tip Bona pràctica
Quan la relació sempre s'ha de mostrar, carrega-la al controlador amb `with()` i utilitza `whenLoaded` al Resource. Així el mateix Resource serveix per a respostes que mostren la relació i per a altres que no la necessiten.
:::

### 5.4 Paginació

Fins ara retornem **totes** les etiquetes. A la web ja pagináveu la portada; en una API pública és encara més important: si hi ha 10.000 etiquetes, una sola petició enviaria 10.000 objectes.

Substitueix `get()` per `paginate()`:

```php
public function index(): AnonymousResourceCollection
{
    $labels = Label::with(['category', 'user'])
        ->latest('id')
        ->paginate(10);

    return LabelResource::collection($labels);
}
```

La resposta canvia: apareixen dues claus noves a més de `data`.

```json
{
  "data": [ ... ],
  "links": {
    "first": "http://localhost:8000/api/v1/labels?page=1",
    "last": "http://localhost:8000/api/v1/labels?page=3",
    "prev": null,
    "next": "http://localhost:8000/api/v1/labels?page=2"
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 3,
    "path": "http://localhost:8000/api/v1/labels",
    "per_page": 10,
    "to": 10,
    "total": 27
  }
}
```

(A `meta` també hi ha una llista `links` amb l'enllaç de cada pàgina, que ací no mostrem.)

- `links` diu al client **on anar** per a la pàgina següent o l'anterior.
- `meta` diu **on està**: pàgina actual, total de pàgines i total d'etiquetes.

Per demanar una altra pàgina, el client afig `?page=2` a la URL. Prova-ho a Bruno amb la pestanya de paràmetres (*Params*) i observa com canvien `links` i `meta`.

::: info Per què `latest('id')` i no `latest()`
`latest()` ordena per `created_at`. Si moltes etiquetes es creen en el mateix segon (com al seeder), l'ordre entre elles no està garantit i, en paginar, una etiqueta podria repetir-se o saltar-se entre pàgines. Ordenar per `id` dona un ordre **sempre idèntic**.
:::

### 5.5 Filtre per categoria

Igual que a la portada, volem poder demanar només les etiquetes d'una categoria amb `?category=1`. Ja tenim el *scope* `inCategory` al model `Label` (el vam crear al bloc 5), així que el reaprofitem. Modifica el controlador perquè reba la petició:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Resources\LabelResource;
use App\Models\Label;
use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\AnonymousResourceCollection;

class LabelController extends Controller
{
    public function index(Request $request): AnonymousResourceCollection
    {
        $labels = Label::with(['category', 'user'])
            ->inCategory($request->integer('category'))
            ->latest('id')
            ->paginate(10)
            ->withQueryString();

        return LabelResource::collection($labels);
    }
}
```

::: info Què fan `integer()` i `withQueryString()`?
- `$request->integer('category')` llig el paràmetre `category` de la URL i el converteix a **enter**. Si no s'ha enviat, o no és un número (`?category=abc`), retorna `0`. El scope `inCategory` no filtra quan rep `0`, així que en eixos casos es retornen totes les etiquetes.
- `withQueryString()` fa que els enllaços de `links` conserven els paràmetres de la URL. Sense ell, en demanar `?category=1` la pàgina següent perdria el filtre i el client acabaria veient etiquetes d'altres categories.
:::

::: warning Per què no `$request->query('category')`
El scope declara `int $categoryId`. `query()` retorna una cadena o `null`, i si el valor no es pot convertir a enter (o és `null`) PHP llança un `TypeError` i l'API respon amb un error 500. `integer()` ens dona sempre el tipus que el scope espera.
:::

Prova-ho a Bruno:

| Petició | Resultat esperat |
|---|---|
| `{{baseUrl}}/labels?category=1` | Només etiquetes de la categoria 1, i els `links` conserven `category=1` |
| `{{baseUrl}}/labels?category=9999` | `data` buit (`[]`), amb `200 OK` |
| `{{baseUrl}}/labels?category=abc` | Totes les etiquetes (el valor no vàlid es tracta com si no hi haguera filtre) |
| `{{baseUrl}}/labels` | Totes, paginades |

Una categoria inexistent no és un error: simplement no hi ha etiquetes que complisquen el filtre. Per això la resposta és un `200` amb una llista buida i no un `404`.

### 5.6 Punt de control

- [ ] Existeixen `Api/LabelController` i `LabelResource`.
- [ ] `sail artisan route:list --path=api` mostra `api/v1/labels` amb el nom `api.v1.labels.index`.
- [ ] La resposta de `GET {{baseUrl}}/labels` té `data`, `links` i `meta`.
- [ ] Cada etiqueta porta `category` (objecte), `author` i `photo_url` (URL o `null`).
- [ ] `?page=2` canvia de pàgina i `?category=1` filtra, conservant el filtre als `links`.
- [ ] Si lleves el `with()`, desapareixen `category` i `author` de la resposta (ho has provat i ho has tornat a posar).


## 6. Detall d'etiqueta i errors 404 en JSON

Ja podem llistar etiquetes. Ara toca consultar-ne **una** per identificador i, sobretot, entendre què passa quan l'etiqueta no existeix.

### 6.1 La ruta

A `routes/api.php`, amplia la ruta del recurs perquè incloga també el detall:

```php
Route::apiResource('labels', LabelController::class)->only(['index', 'show']);
```

Això registra `GET /api/v1/labels/{label}` amb el nom `api.v1.labels.show`. Comprova-ho amb `sail artisan route:list --path=api`.

### 6.2 El mètode `show`

Afig el mètode al `LabelController` (i importa `LabelResource`, que ja hi és, de l'anterior punt):

```php
public function show(Label $label): LabelResource
{
    $label->load(['category', 'user']);

    return new LabelResource($label);
}
```

Hi ha tres coses noves o que convé recordar:

- **`Label $label`** utilitza el *route model binding*, igual que a la web: Laravel busca l'etiqueta amb l'`id` de la URL i, si no existeix, respon amb un 404 sense que escriguem cap línia.
- **`load()`** carrega les relacions sobre un model que **ja** hem obtingut. Al llistat utilitzàvem `with()` perquè construïm la consulta; ací el model ja està carregat i per això fem servir `load()`.
- **`new LabelResource($label)`** transforma **un sol** model. Per a una col·lecció utilitzàvem `LabelResource::collection(...)`.

::: warning Altra vegada `whenLoaded`
Si t'oblides del `load()`, `category` i `author` desapareixen de la resposta sense cap error, exactament com al punt 5.3.
:::

### 6.3 Provar l'etiqueta existent

A Bruno, dins de la carpeta `Labels`, crea una petició:

| Camp | Valor |
|---|---|
| Nom | `Detall d'etiqueta` |
| Verb | `GET` |
| URL | `{{baseUrl}}/labels/1` |

(Utilitza l'`id` d'una etiqueta que existisca a la teua base de dades.) Envia-la. Has de rebre un `200 OK` i una resposta com aquesta:

```json
{
  "data": {
    "id": 1,
    "product": "Tomaca de penjar",
    "variety": "Ramellet",
    "category": { "id": 2, "name": "Verdures" },
    "author": "Maria",
    "net_weight_g": 500,
    "caliber": "M",
    "origin": "Alacant",
    "batch": "L-2026-014",
    "packer": "Cooperativa del Camp",
    "product_code": "TOM-001",
    "barcode": "8412345678905",
    "packaged_at": "2026-12-01",
    "description": "Tomaca de penjar de collita pròpia.",
    "photo_url": null
  }
}
```

Fixa't que, a diferència del llistat, **`data` ara és un objecte**, no una llista. Els valors són d'exemple.

### 6.4 L'etiqueta que no existeix

Crea una segona petició amb un identificador que no existisca:

| Camp | Valor |
|---|---|
| Nom | `Detall d'etiqueta inexistent` |
| Verb | `GET` |
| URL | `{{baseUrl}}/labels/9999` |

Envia-la. La resposta és un `404 Not Found` amb un JSON semblant a aquest:

```json
{
  "message": "No query results for model [App\\Models\\Label] 9999."
}
```

(Com que estem en desenvolupament, amb `APP_DEBUG=true`, la resposta porta a més camps com `exception`, `file`, `line` i `trace`, amb tota la pila d'errors.)

Observa dos detalls:

- El **codi d'estat** és el que importa al client: `404`. El missatge és informatiu.
- El missatge **revela el nom intern del model** (`App\Models\Label`). A una API real no volem publicar això. Al punt 14 construirem un format d'error propi, net i igual per a tots els errors.

::: warning APP_DEBUG a producció
Amb `APP_DEBUG=true` l'API mostra la pila d'execució completa. Això només és acceptable en desenvolupament: a producció ha de ser `APP_DEBUG=false`, perquè la pila revela rutes, noms de fitxers i dades internes.
:::

També prova un identificador que no és un número:

| Petició | Resultat |
|---|---|
| `{{baseUrl}}/labels/1` | `200 OK` |
| `{{baseUrl}}/labels/9999` | `404 Not Found` |
| `{{baseUrl}}/labels/abc` | `404 Not Found` |

### 6.5 La trampa: què passa si falta `Accept`

Fins ara tot ha anat bé perquè la col·lecció de Bruno envia la capçalera `Accept: application/json`. Anem a veure què passa quan **no** s'envia.

1. A Bruno, obri la configuració de la col·lecció i **desactiva temporalment** la capçalera `Accept` (desmarca-la, sense esborrar-la).
2. Torna a enviar `GET {{baseUrl}}/labels/9999`.

Ara la resposta ha canviat: l'estat continua sent `404`, però el cos ja no és JSON. És **una pàgina HTML d'error**, com la que veuria un usuari al navegador.

Per què? Laravel decideix el format de la resposta mirant la petició. Sense la capçalera, interpreta que el client és un navegador i li respon amb HTML.

::: info Com sap Laravel que ha de respondre JSON?
Laravel crida internament a `$request->expectsJson()`. Aquest mètode retorna `true` quan la petició demana JSON (capçalera `Accept: application/json`) o és una petició AJAX. Si és `true`, els errors es converteixen a JSON; si no, es mostren com a pàgina HTML o, en alguns casos, com a **redirecció**.
:::

I això és **pitjor** del que sembla. Quan arriben les peticions que requereixen autenticació o validació, la falta de la capçalera no mostra un error en HTML: provoca una **redirecció (`302`)**:

| Situació | Amb `Accept: application/json` | Sense `Accept` |
|---|---|---|
| Etiqueta inexistent | `404` en JSON | `404` amb pàgina HTML |
| Sense token (punt 8) | `401` en JSON | `302` cap a la pàgina de login |
| Dades invàlides (punt 9) | `422` en JSON | `302` cap a la pàgina anterior |

Un client que espera JSON i rep una redirecció a una pàgina HTML no entén res: és la causa d'errors confusos molt habituals quan es prova una API amb un client mal configurat.

Reactiva ara la capçalera `Accept` a la col·lecció de Bruno i comprova que el `404` torna a ser JSON.

::: tip Bona pràctica
Quan una API «es comporta de manera estranya» (redireccions inesperades, HTML en lloc de JSON), mira **sempre** primer la capçalera `Accept` de la petició. Al punt 14 veurem com fer que l'API responga JSON encara que el client se n'oblide.
:::

### 6.6 Punt de control

- [ ] `route:list --path=api` mostra `api/v1/labels/{label}` amb el nom `api.v1.labels.show`.
- [ ] `GET {{baseUrl}}/labels/1` retorna `200 OK` amb `data` com a objecte, amb `category` i `author`.
- [ ] `GET {{baseUrl}}/labels/9999` i `/labels/abc` retornen `404` en JSON.
- [ ] Has provat de **desactivar** la capçalera `Accept` i has comprovat que el 404 arriba com a HTML.
- [ ] Has tornat a **activar** la capçalera `Accept` de la col·lecció.


## 7. Registre amb token

Ara que l'API ja sap llegir dades, toca fer que els usuaris es puguen **registrar** i obtindre el seu primer token. A la web, el registre iniciava la sessió de l'usuari; a l'API no hi ha sessió: el que rebrà el client en registrar-se és un **token**.

### 7.1 El que volem aconseguir

| | |
|---|---|
| **Petició** | `POST /api/v1/register` amb un cos JSON: `name`, `email`, `password` i `password_confirmation` |
| **Resposta correcta** | `201 Created` amb les dades de l'usuari i el token |
| **Resposta amb dades incorrectes** | `422` amb els errors de validació |

### 7.2 Reutilitzar el Form Request del registre

Al bloc 5 vam crear un Form Request per validar el registre web (nom, correu únic, contrasenya amb confirmació, missatges en valencià). Les regles del registre són **exactament les mateixes** per a l'API, així que no en creem de nou: el reutilitzem directament.

::: info Un Form Request també funciona a l'API
Quan un Form Request falla, Laravel mira la petició per decidir com respondre. Amb una petició web, redirigeix al formulari amb els errors a la sessió. Amb una petició que espera JSON (capçalera `Accept: application/json`), respon amb un **`422 Unprocessable Content` i els errors en JSON**. El mateix codi serveix per a les dues portes d'entrada, sense canviar-hi res.
:::

### 7.3 El `UserResource`

Per retornar les dades de l'usuari necessitem un Resource, com amb les etiquetes:

```bash
sail artisan make:resource UserResource
```

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class UserResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
        ];
    }
}
```

Fixa't en el que **no** publiquem: la contrasenya (ni tan sols xifrada), el `remember_token` i les marques de temps. Només el que el client necessita.

### 7.4 El controlador d'autenticació

Totes les accions d'autenticació de l'API (registre, login i logout) viuran en **un sol controlador**:

```bash
sail artisan make:controller Api/AuthController
```

Escriu el mètode `register`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Requests\RegisterRequest;
use App\Http\Resources\UserResource;
use App\Models\User;
use Illuminate\Http\JsonResponse;

class AuthController extends Controller
{
    public function register(RegisterRequest $request): JsonResponse
    {
        $user = User::create($request->validated());

        $token = $user->createToken('api')->plainTextToken;

        return (new UserResource($user))
            ->additional(['token' => $token])
            ->response()
            ->setStatusCode(201);
    }
}
```

Anem per parts:

- **`RegisterRequest $request`** valida les dades **abans** que s'execute el mètode. Si no passen la validació, el controlador ni s'arriba a executar.
- **`$request->validated()`** retorna només les dades que han passat la validació. El camp `password` es xifra automàticament pel *cast* `hashed` del model `User`, per això no hi fem cap `Hash::make`.
- **`createToken('api')`** crea un token per a l'usuari i el guarda a la taula `personal_access_tokens`. El paràmetre és el **nom** del token, només una etiqueta per a reconéixer-lo.
- **`->plainTextToken`** és el text del token que enviarem al client.
- **`additional()`** afig claus a la resposta **al costat** de `data`.
- **`->response()->setStatusCode(201)`** converteix el Resource en una resposta i li posa el codi `201 Created`.

::: info Què fa `createToken`?
`createToken()` és un dels mètodes que el trait `HasApiTokens` va donar al model `User` al punt 2.4. Retorna un objecte amb dues coses: el registre guardat a la base de dades i el text del token (`plainTextToken`). A la base de dades **només es guarda un resum xifrat** del token, mai el text original. Per això el text només es pot consultar **en el moment de crear-lo**: si el client el perd, no es pot recuperar i haurà de fer login per obtindre'n un altre.
:::

::: warning Si apareix `Call to undefined method App\Models\User::createToken()`
Et falta el *trait* `HasApiTokens` al model `User`. Torna al punt 2.4.
:::

### 7.5 La ruta

A `routes/api.php`, dins del grup `v1`, afig-hi la ruta i importa el controlador:

```php
use App\Http\Controllers\Api\AuthController;

Route::prefix('v1')->name('api.v1.')->group(function () {
    Route::post('register', [AuthController::class, 'register'])->name('register');

    Route::get('categories', [CategoryController::class, 'index'])->name('categories.index');

    Route::apiResource('labels', LabelController::class)->only(['index', 'show']);
});
```

Comprova-la amb `sail artisan route:list --path=api`: ha d'aparéixer `POST api/v1/register` amb el nom `api.v1.register`.

### 7.6 Provar-ho amb Bruno

Dins de la carpeta `Auth`, crea una petició:

| Camp | Valor |
|---|---|
| Nom | `Registre` |
| Verb | `POST` |
| URL | `{{baseUrl}}/register` |

A la pestanya del cos (*Body*), tria el tipus **JSON** i escriu:

```json
{
  "name": "Prova API",
  "email": "api@example.com",
  "password": "secret123",
  "password_confirmation": "secret123"
}
```

Envia-la. Has de rebre un `201 Created`:

```json
{
  "data": {
    "id": 5,
    "name": "Prova API",
    "email": "api@example.com"
  },
  "token": "1|aB3dEfGh1jKlMnOpQrStUvWxYz0123456789abcdef"
}
```

(El token serà una altra cadena.) Tres coses importants:

- L'usuari va dins de `data`, i el token **al costat**, perquè no forma part de l'usuari: és una dada de la sessió.
- El token té el format `id|cadena`. El número és l'identificador del token a la taula `personal_access_tokens`.
- **Guarda aquest token**: el necessitarem al punt 8. També pots comprovar que s'ha guardat amb Tinker:

```php
App\Models\User::where('email', 'api@example.com')->first()->tokens()->count();
```

### 7.7 Les dades incorrectes: el 422

Envia **la mateixa petició una segona vegada**. L'adreça de correu ja existeix, així que la validació falla:

```json
{
  "message": "...",
  "errors": {
    "email": [
      "..."
    ]
  }
}
```

(El text dels missatges és el que escrigueres als `messages()` del Form Request, en valencià.) L'estructura és **sempre la mateixa**:

- `message`: un resum de l'error.
- `errors`: un objecte amb una clau per cada camp que ha fallat i una llista de missatges.

Això és el que utilitzarà el client per pintar els errors al costat de cada camp del formulari.

Prova també:

| Cos de la petició | Resultat |
|---|---|
| Sense `name` | `422` amb error a `name` |
| `password_confirmation` diferent de `password` | `422` amb error a `password` |
| Un correu sense format vàlid | `422` amb error a `email` |

Fixa't que **només passa a la base de dades una petició correcta**: si falla la validació no es crea ni l'usuari ni el token.

::: warning El registre és públic
Qualsevol persona pot cridar a aquest endpoint, des de qualsevol lloc, tantes vegades com vulga. Al punt 15 posarem un límit de peticions per evitar que algú cree milers de comptes. A més, en producció l'API s'ha de servir sempre per **HTTPS**: les contrasenyes i els tokens viatgen en text pla pel cos i la capçalera, i sense HTTPS qualsevol podria llegir-los.
:::

### 7.8 Punt de control

- [ ] Existeixen `UserResource` i `Api/AuthController` amb el mètode `register`.
- [ ] `route:list --path=api` mostra `POST api/v1/register`.
- [ ] La petició correcta retorna `201 Created` amb `data` (usuari) i `token`.
- [ ] La mateixa petició repetida retorna `422` amb l'error a `email`.
- [ ] A la base de dades hi ha un registre nou a `personal_access_tokens` (comprovat amb Tinker).
- [ ] Has guardat el token per al punt següent.



## 8. Login i logout <Badge type="tip" text="40 min" />

Al registrar-se, l'usuari ja rep un token. Però el que és habitual és que més tard torne a l'API i necessite un token nou: això és el **login**. I quan acabe, voldrà **invalidar** el token: això és el **logout**. En aquest punt implementem les dues accions i, a més, protegim la primera ruta amb `auth:sanctum`.

### 8.1 El login

Al bloc 6 vam fer el login web amb un Form Request propi (correu i contrasenya) i amb `Auth::attempt()`. El Form Request el reutilitzem, però **`Auth::attempt()` no el podem utilitzar** a l'API. Ara t'explique per què.

::: warning La trampa: `Auth::attempt()` a l'API
`Auth::attempt()` comprova les credencials i, si són correctes, **inicia la sessió** de l'usuari: guarda el seu identificador a la sessió i regenera l'identificador de sessió. Però les rutes de `routes/api.php` **no tenen sessió** (no passen pel middleware que l'activa, perquè l'API no la necessita). Si copies el codi del login web, el resultat és un error `500` amb el missatge `Session store not set on request.`

A l'API **no volem iniciar cap sessió**: només volem comprovar les credencials i donar un token. Per això ho farem a mà.
:::

Afig el mètode `login` a `AuthController`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Requests\LoginRequest;
use App\Http\Requests\RegisterRequest;
use App\Http\Resources\UserResource;
use App\Models\User;
use Illuminate\Http\JsonResponse;
use Illuminate\Support\Facades\Hash;

class AuthController extends Controller
{
    public function register(RegisterRequest $request): JsonResponse
    {
        $user = User::create($request->validated());

        $token = $user->createToken('api')->plainTextToken;

        return (new UserResource($user))
            ->additional(['token' => $token])
            ->response()
            ->setStatusCode(201);
    }

    public function login(LoginRequest $request): JsonResponse
    {
        $user = User::where('email', $request->validated('email'))->first();

        if (! $user || ! Hash::check($request->validated('password'), $user->password)) {
            return response()->json([
                'message' => 'Les credencials no són correctes.',
            ], 401);
        }

        $token = $user->createToken('api')->plainTextToken;

        return (new UserResource($user))
            ->additional(['token' => $token])
            ->response();
    }
}
```

Vegem el que fa:

1. **Busquem l'usuari pel correu.**
2. **Comprovem la contrasenya** amb `Hash::check()`, que compara el text que envia el client amb el resum xifrat guardat a la base de dades.
3. Si l'usuari no existeix **o** la contrasenya no coincideix, retornem un `401 Unauthorized` amb **el mateix missatge** per als dos casos.
4. Si tot és correcte, creem un token i el retornem, igual que al registre però amb un `200 OK` (no es crea cap recurs nou, per això no és un `201`).

::: tip Bona pràctica
Utilitza **sempre el mateix missatge** quan falla el correu o la contrasenya. Si l'API diguera «aquest correu no existeix», qualsevol persona podria provar adreces i descobrir quines estan registrades.
:::

### 8.2 Treure el codi repetit

El codi per crear el token i construir la resposta és idèntic al registre i al login. Extraiem-lo a un mètode privat:

```php
private function tokenResponse(User $user, int $status = 200): JsonResponse
{
    $token = $user->createToken('api')->plainTextToken;

    return (new UserResource($user))
        ->additional(['token' => $token])
        ->response()
        ->setStatusCode($status);
}
```

I els dos mètodes queden així:

```php
public function register(RegisterRequest $request): JsonResponse
{
    $user = User::create($request->validated());

    return $this->tokenResponse($user, 201);
}

public function login(LoginRequest $request): JsonResponse
{
    $user = User::where('email', $request->validated('email'))->first();

    if (! $user || ! Hash::check($request->validated('password'), $user->password)) {
        return response()->json([
            'message' => 'Les credencials no són correctes.',
        ], 401);
    }

    return $this->tokenResponse($user);
}
```

### 8.3 El logout

Fer logout a l'API vol dir **esborrar el token** que s'ha utilitzat en la petició. Afig aquest mètode:

```php
use Illuminate\Http\Request;

public function logout(Request $request): Response
{
    $request->user()->currentAccessToken()->delete();

    return response()->noContent();
}
```

I importa també `use Illuminate\Http\Response;`.

- **`$request->user()`** retorna l'usuari propietari del token amb què s'ha fet la petició.
- **`currentAccessToken()`** és el token concret que ha arribat a la petició (un usuari pot tindre'n molts).
- **`->delete()`** l'esborra de la taula `personal_access_tokens`.
- **`response()->noContent()`** retorna un `204 No Content`: l'acció ha anat bé i no hi ha res més a dir.

::: info Per què només esborrem el token actual
Si un usuari ha iniciat sessió des de dos dispositius, té dos tokens. El logout d'un dispositiu **només ha de tancar aquell**. Per tancar totes les sessions a la vegada s'utilitzaria `$request->user()->tokens()->delete()`, però no el posem en aquesta unitat.
:::

### 8.4 Les rutes i `auth:sanctum`

El logout només té sentit si l'usuari està autenticat. Registra les rutes a `routes/api.php`:

```php
Route::prefix('v1')->name('api.v1.')->group(function () {
    Route::post('register', [AuthController::class, 'register'])->name('register');
    Route::post('login', [AuthController::class, 'login'])->name('login');

    Route::get('categories', [CategoryController::class, 'index'])->name('categories.index');
    Route::apiResource('labels', LabelController::class)->only(['index', 'show']);

    Route::middleware('auth:sanctum')->group(function () {
        Route::post('logout', [AuthController::class, 'logout'])->name('logout');
    });
});
```

Les rutes **públiques** queden al grup `v1`; les que necessiten autenticació s'agrupen dins del `middleware('auth:sanctum')`. Mantindrem aquest esquema a tota la unitat: cada ruta protegida anirà dins d'aquest grup.

Comprova-ho:

```bash
sail artisan route:list --path=api
```

Has de veure `POST api/v1/login` i `POST api/v1/logout`, aquesta última amb el middleware `auth:sanctum`.

### 8.5 Provar el login a Bruno

A la carpeta `Auth` crea una petició `Login`:

| Camp | Valor |
|---|---|
| Verb | `POST` |
| URL | `{{baseUrl}}/login` |
| Cos (JSON) | `{"email": "api@example.com", "password": "secret123"}` |

Amb les dades del registre del punt 7, rebràs un `200 OK` amb `data` (l'usuari) i un `token` **nou**. Prova també:

| Cos | Resultat |
|---|---|
| Contrasenya incorrecta | `401` amb `Les credencials no són correctes.` |
| Un correu que no existeix | `401` amb **el mateix** missatge |
| Sense el camp `email` | `422` amb l'error a `email` |

### 8.6 Guardar el token automàticament

Copiar i enganxar el token a cada petició és pesat. Bruno ens ho pot automatitzar en dos passos.

**Pas 1. Guardar el token en rebre'l.** A l'entorn `Local`, crea una variable `token` buida. Després, a la petició `Login`, obri la pestanya d'scripts i, a la part que s'executa **després de rebre la resposta** (*Post Response*), escriu:

```javascript
bru.setEnvVar("token", res.body.token);
```

Cada vegada que facis login, Bruno guardarà el token nou a la variable `token`.

**Pas 2. Enviar el token en cada petició.** A la configuració de la col·lecció, a la pestanya d'autenticació, tria el tipus **Bearer Token** i escriu <span v-pre>`{{token}}`</span> com a valor. Les peticions que tinguen l'autenticació en mode «heretar» enviaran la capçalera `Authorization: Bearer ...` amb el token guardat.

::: tip
A les peticions `Registre` i `Login`, que són públiques, tria el mode «sense autenticació» perquè no envien cap token. No és obligatori, però deixa clar què requereix token i què no. El nom exacte de les opcions pot variar segons la versió de Bruno.
:::

Executa el `Login` i comprova que la variable `token` de l'entorn s'ha omplit.

### 8.7 Provar el logout

Crea a la carpeta `Auth` una petició `Logout` (`POST {{baseUrl}}/logout`, sense cos, amb l'autenticació heretada) i envia-la. Rebràs un `204 No Content`, sense cos.

Ara torna a enviar **la mateixa petició**. El token que has fet servir ja no existeix a la base de dades, així que ara reps un `401`:

```json
{
  "message": "Unauthenticated."
}
```

El missatge pot eixir en anglés: és el que porta Laravel per defecte. Al punt 14 construirem un format d'error propi.

### 8.8 La falta de `Accept` en una ruta protegida

Al punt 6.5 vam dir que, sense la capçalera `Accept`, un error d'autenticació no retornava un `401` sinó una redirecció. Anem a comprovar-ho amb una petició **sense token**.

1. A l'entorn `Local`, **buida** el valor de la variable `token`.
2. Envia `POST {{baseUrl}}/logout` amb la capçalera `Accept` activada. Rebràs un `401` en JSON.
3. Desactiva temporalment la capçalera `Accept` de la col·lecció i torna a enviar la mateixa petició.

Ara la resposta ja no és un `401` en JSON: Laravel intenta **redirigir l'usuari a la pàgina de login** de la web (`302`). Segons com estiga configurat Bruno, veuràs el `302` o directament l'HTML de la pàgina de login.

4. Torna a **activar** la capçalera `Accept` i fes un `Login` per omplir de nou la variable `token`.

::: warning Aquest és exactament l'error que costa de detectar
Un client mal configurat que no envia `Accept` rep una pàgina de login quan el token és incorrecte o falta, i pensa que l'API ha tornat HTML per error. Al punt 14 farem que l'API responga sempre en JSON, tinga o no la capçalera.
:::

### 8.9 El que ha passat a la base de dades

Cada login crea un token **nou**: els anteriors continuen sent vàlids fins que es fa logout d'ells. Pots comprovar-ho amb Tinker:

```php
App\Models\User::where('email', 'api@example.com')->first()->tokens()->pluck('id');
```

Si fas diversos logins sense fer logout, veuràs la llista creixent d'identificadors.

### 8.10 Punt de control

- [ ] `AuthController` té `register`, `login`, `logout` i el mètode privat `tokenResponse`.
- [ ] `route:list --path=api` mostra `api/v1/login` i `api/v1/logout` (aquesta amb `auth:sanctum`).
- [ ] El login correcte retorna `200 OK` amb `data` i `token`; les credencials incorrectes retornen `401`.
- [ ] La variable `token` de Bruno s'omple automàticament en fer login.
- [ ] El logout retorna `204` i, en repetir-lo, `401`.
- [ ] Has comprovat que, sense `Accept`, la ruta protegida redirigeix en lloc de retornar `401`, i has reactivat la capçalera.