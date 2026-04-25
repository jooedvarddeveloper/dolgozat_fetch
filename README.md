# JavaScript dolgozat – `fetch()` és a JSONPlaceholder API

**Időtartam:** 45 perc &nbsp;|&nbsp; **Maximum pontszám:** 50 pont

---

## Tudnivalók

A dolgozat során a JSONPlaceholder ingyenes teszt-API-t fogod használni. Az API alap URL-je:

```
https://jsonplaceholder.typicode.com
```

### Elérhető végpontok (csak GET kérésekkel kell dolgoznod)

| Végpont | Leírás |
|---|---|
| `/posts` | 100 db blogposzt (`id`, `userId`, `title`, `body`) |
| `/posts/{id}` | egy konkrét poszt |
| `/posts/{id}/comments` | egy poszthoz tartozó kommentek |
| `/comments` | 500 db komment (`id`, `postId`, `name`, `email`, `body`) |
| `/users` | 10 db felhasználó (`id`, `name`, `username`, `email`, `address`, `company`) |
| `/users/{id}` | egy konkrét felhasználó |
| `/todos` | 200 db teendő (`id`, `userId`, `title`, `completed`) |
| `/albums` | 100 db album (`id`, `userId`, `title`) |

---

## Kötelező munkamenet

1. Hozz létre egy mappát a saját neveddel: `vezeteknev_keresztnev_dolgozat/`
2. A mappában legyen egy `index.html` és egy `script.js` fájl.
3. Az `index.html`-be csak az alapvető HTML-vázat és a `<script src="script.js"></script>` sort kell beletenni – látható tartalom nem kötelező.
4. Minden megoldást a `script.js` fájlba írj.
5. A megoldásokat **böngészőben** futtasd, és a **fejlesztői eszközök Konzol fülén** ellenőrizd.
6. Minden feladathoz írd a kódod elé kommentben a feladat sorszámát, pl.:
   ```
   // ========== 1. feladat ==========
   ```
7. Az utolsó sorban hívd meg az összes függvényt, hogy futtatáskor mindegyik lefusson.

### Beadás
A teljes mappát tömörítsd `.zip`-be a tanári megosztáson keresztül.

### Szabályok
- Használhatsz **`async/await` szintaxist**, vagy **`.then()` láncolást** – mindkettő elfogadott.
- Hibakezelést (`try/catch` vagy `.catch()`) ott kell alkalmaznod, ahol a feladat kifejezetten kéri.
- A megjelenítéshez **`console.log()`** használata kötelező – DOM-műveletre nincs szükség.
- **Csak `GET` kéréseket használj** – nincs `POST`, `PUT`, `DELETE`.
- Internet használata megengedett dokumentáció olvasásához, **kódmásolás más oldalról vagy AI eszközből nem megengedett**.

---

## 1. feladat – Egyszerű GET kérés *(7 pont)*

**Használandó végpont:**
```
https://jsonplaceholder.typicode.com/posts/1
```

Írj egy `getElsoPoszt()` nevű **async függvényt**, amely:

- lekéri az **1-es azonosítójú posztot** a fenti végpontról,
- majd a konzolra kiírja a poszt címét és tartalmát az alábbi formában:

```
Cím: sunt aut facere repellat...
Tartalom: quia et suscipit suscipit...
```

**Pontozás:** helyes URL (1p), `await` használata (1p), `.json()` hívás (1p), helyes kiírási formátum (4p).

---

## 2. feladat – Lista bejárása *(8 pont)*

**Használandó végpont:**
```
https://jsonplaceholder.typicode.com/users
```

Írj egy `felhasznalokListaja()` async függvényt, amely:

- lekéri az **összes felhasználót** a fenti végpontról,
- majd a konzolra kiírja mindegyik felhasználó nevét és email-címét az alábbi formában:

```
1. Leanne Graham - Sincere@april.biz
2. Ervin Howell - Shanna@melissa.tv
...
```

A sorszámozás **1-től induljon** (nem az `id`-tól, hanem a tömbben elfoglalt helytől).

---

## 3. feladat – Szűrés *(9 pont)*

**Használandó végpont:**
```
https://jsonplaceholder.typicode.com/todos
```

Írj egy `befejezetlenTeendok(userId)` async függvényt, amely:

- paraméterül kap egy felhasználói azonosítót,
- lekéri a fenti végpontot,
- majd **visszaad egy tömbben** azoknak a teendőknek a címét (`title`), amelyek:
  - a megadott `userId`-hez tartoznak, **ÉS**
  - még nincsenek teljesítve (`completed === false`).

**Példa hívás és elvárt működés:**

```
const eredmeny = await befejezetlenTeendok(3);
console.log(eredmeny);
// ["fugiat pariatur ratione...", "laborum aut in quam", ...]
```

⚠️ Ügyelj arra, hogy a függvény **visszatérési értéke egy tömb legyen** (ne pedig csak konzol-kiírás)!

---

## 4. feladat – Hibakezelés *(9 pont)*

**Használandó végpont:**
```
https://jsonplaceholder.typicode.com/posts/{id}
```
(ahol `{id}` a függvény paramétere)

Írj egy `biztonsagosPosztLekero(id)` async függvényt, amely:

- lekéri a megadott `id`-jű posztot a fenti végpontról,
- ellenőrzi a `response.ok` értékét. Ha a válasz **nem sikeres** (pl. 404), **dobjon egy hibát** a következő üzenettel:
  ```
  A poszt nem található (id: X)
  ```
  (ahol `X` a kapott `id`),
- a teljes kódot `try/catch` blokkba kell tenni. A `catch` ágban a hibaüzenetet írja ki a konzolra így:
  ```
  Hiba történt: <hibaüzenet>
  ```
- sikeres válasz esetén adja vissza a poszt objektumot.

💡 **Tipp:** a JSONPlaceholder a `9999`-es id-re már 404-et ad vissza – ezzel tesztelheted a hibaágat. Mindkét esetet teszteld a kódod végén:
- hívd meg pl. `biztonsagosPosztLekero(1)` → sikeres lekérés,
- hívd meg `biztonsagosPosztLekero(9999)` → hibaüzenet.

---

## 5. feladat – Két kérés egymás után *(9 pont)*

**Használandó végpontok:**
```
https://jsonplaceholder.typicode.com/posts/{postId}
https://jsonplaceholder.typicode.com/posts/{postId}/comments
```

Írj egy `posztKommentekkel(postId)` async függvényt, amely:

- először lekéri a megadott azonosítójú posztot az **első végpontról**,
- utána lekéri ugyanennek a posztnak a kommentjeit a **második végpontról**,
- majd visszaad egy objektumot a következő formában:

```
{
  cim: "...",          // a poszt címe
  kommentekSzama: 5,   // a kommentek darabszáma
  emailek: [...]       // a kommentelők email-címei tömbként
}
```

⚠️ Ügyelj arra, hogy a két kérés **egymás után fusson le**, és csak az adatok feldolgozása után térjen vissza a függvény!

---

## 6. feladat – Adatfeldolgozás és csoportosítás *(8 pont)*

**Használandó végpont:**
```
https://jsonplaceholder.typicode.com/posts
```

Írj egy `felhasznaloStatisztika()` async függvényt, amely:

- egyetlen kéréssel lekéri az **összes posztot** a fenti végpontról,
- megszámolja, hogy melyik felhasználóhoz (`userId`) hány poszt tartozik,
- visszaad egy objektumot, ahol a kulcsok a `userId`-k (1–10), az értékek pedig a posztok darabszáma.

**Elvárt visszatérési érték formája:**

```
{
  1: 10,
  2: 10,
  3: 10,
  ...
}
```

🎯 **Plusz pont (+1 pont):** a függvény írja ki a konzolra azt a `userId`-t is, amelyhez **a legtöbb poszt tartozik**.

---

## Pontozás és érdemjegy

| Feladat | Téma | Pont |
|---|---|---|
| 1. | Egyszerű GET kérés | 7 |
| 2. | Lista bejárása | 8 |
| 3. | Szűrés feltételekkel | 9 |
| 4. | Hibakezelés (`try/catch`, `response.ok`) | 9 |
| 5. | Két egymás utáni kérés | 9 |
| 6. | Adatfeldolgozás, csoportosítás | 8 |
| | **Összesen** | **50** |

### Érdemjegy ponthatárok

| Pontszám | Érdemjegy |
|---|---|
| 0 – 22 | elégtelen (1) |
| 23 – 30 | elégséges (2) |
| 31 – 37 | közepes (3) |
| 38 – 44 | jó (4) |
| 45 – 50 | jeles (5) |

---

## Hasznos tippek

- A fejlesztői eszközöket az **F12** billentyűvel nyithatod meg.
- A **Konzol** (`Console`) fülön látod a `console.log()` kimeneteit és a hibaüzeneteket is.
- Ha a böngésző cache-eli a fájlokat, használd a **Ctrl + F5** billentyűkombinációt frissítéshez.
- A JSONPlaceholder válaszait közvetlenül is megnézheted a böngésző címsorába másolva az URL-t (pl. `https://jsonplaceholder.typicode.com/users/1`).

**Sok sikert!** 🍀
