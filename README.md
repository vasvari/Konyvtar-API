# REST API készítése útvonal attribútumokkal
A Web API projektek képesek útvonal választást támogatni, az úgynevezett attribútum-útválasztást. Ebben az oktatóanyagban az attribútum-útválasztással fogunk létrehozni egy REST API-t egy könyvgyűjteményhez. Az API a következő műveleteket támogatja:

| **Művelet** | **Példa URI** |
| --- | --- |
| Az összes könyv lekérdezése | `/api/konyvek` |
| Köny lekérdezése ID alapján | `/api/konyvek/1` |
| Könyv részleteinek lekérdezése | `/api/konyvek/1/reszletek` |
| Könyvek lekérdezése műfaj szerint | `/api/konyvek/fantasy` |
| Könyvek lekérdezése megjelenési dátum alapján | `/api/konyvek/datum/2013-02-16` & `/api/konyvek/datum/2013/02/16 (alternatíva)` |
| Szerző ID által írt könyvek lekérdezése | `/api/szerzok/1/konyvek` |

Minden végpont csak HTTP GET lekérdezéssel érhető el.

Az adatréteghez az Entity Framework-et fogjuk használni. A könyvrekordok a következő mezőket tartalmazzák:
- ID
- Cím
- Műfaj
- Megjelenési dátum
- Ár
- Ismertető
- SzerzőID (Idegen kulcs a Szerzők táblához)

A legtöbb kérés esetén az API csak ezeknek az adatoknak egy részhalmazát adja vissza (cím, szerző és műfaj). A teljes rekord adatainak eléréséhez az kliensnek az `/api/konyvek/{id}/reszletek` erőforrást kell lekérdeznie.

## Projekt előkészítése
Klónozza le **KonyvAPI** a repositoryt  és nyissa meg a Visual Studioban.

### Model osztályok
A model osztályok készítésével fogjuk kezdeni. A Solution Explorerben készíts egy Models mappát majd kattints rá jobb gombbal. Válasszd az **Add** (Hozzáadás), majd az **Class** (Osztály) lehetőséget. Az osztályt nevezd el *Szerzo*-nek. A tartalma legyen a következő kódrészlet:

```csharp
using System.ComponentModel.DataAnnotations;

namespace KonyvAPI.Models
{
    public class Szerzo
    {
        [Key]
        public int SzerzoId { get; set; }
        [StringLength(100)]
        public string Nev { get; set; } = null!;
    }
}
```

Most adj hozzá egy másik osztályt *Konyv* néven.

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace KonyvAPI.Models

{
    public class Konyv
    {
        [Key]
        public int KonyvId { get; set; }
        [StringLength(100)]
        public string Cim { get; set; } = null!;
        public int? Ar { get; set; }
        [StringLength(100)]
        public string? Mufaj { get; set; }
        public DateTime? MegjelenesiDatum { get; set; }
        [StringLength(250)]
        public string? Leiras { get; set; }
        public int SzerzoId { get; set; }
        [ForeignKey("SzerzoId")]
        public Szerzo? Szerzo { get; set; }
    }
}
```

### DbContext hozzáadása
A következő a lépésben egy DbContext osztályt adunk hozzá, amely az Entity Framework-öt használja adatrétegként.

A projekt felépítéséhez és a kód ellenőrzéséhez nyomd meg a <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> billentyűkombinációt. Az Entity Framework tükrözést használ a modellek tulajdonságainak felderítésére, ezért az adatbázisséma létrehozásához egy kapcsolat osztályra van szükség.

Telepítsd a következő NuGet csomagokat a projekthez:
- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore.Tools
- Microsoft.EntityFrameworkCore.SqlServer
- Microsoft.EntityFrameworkCore.Design
- MySql.EntityFrameworkCore vagy Pomelo.EntityFrameworkCore.MySql

Add hozzá a *KonyvContext* osztályt a *Data* mappában:

```csharp
using KonyvAPI.Models;
using Microsoft.EntityFrameworkCore;

namespace KonyvAPI.Data
{
    public class KonyvContext : DbContext
    {
        public DbSet<Szerzo> Szerzok { get; set; } = null!;
        public DbSet<Konyv> Konyvek { get; set; } = null!;

        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            if (!optionsBuilder.IsConfigured)
            {
                // Pomelo.EntityFrameworkCore.MySql esetén:
                //optionsBuilder.UseMySql("server=localhost;user id=root;database=konyvek", ServerVersion.Parse("10.4.24-mariadb"));
                // MySql.EntityFrameworkCore esetén:
                optionsBuilder.UseMySQL("server=localhost;user id=root;database=konyvek");
            }
        }
    }
}
```

### Adatok feltöltése
Lehetőségünk van kezdeti adatokkal feltölteni az adatbázist, hogy a migrációnál ne csak az adatbázis szerkezete készüljön el, hanem az adatok is bekerüljenek. Ez az ún. _Seedelés_.

Egészítsd ki a DbContext osztály a következő metódussal:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Szerzo>().HasData(
        new Szerzo() { SzerzoId = 1, Nev = "Isaac Asimov" }
    );

    modelBuilder.Entity<Konyv>().HasData(
        new Konyv()
        {
            KonyvId = 1,
            SzerzoId = 1,
            Cim = "Alapítvány",
            Mufaj = "Sci-fi",
            MegjelenesiDatum = new DateTime(1942, 05, 01),
            Leiras = "Az Alapítvány-sorozat Isaac Asimov eredetileg trilógiának induló sci-fi műve, amely végül hét regényből álló sorozattá bővült.",
            Ar = 3315,
        });
}
```

A programkód alapján adj hozzá még 5 könyvet a metódushoz, a megfelelő szerzővel.

Nyisd meg a *Program.cs* fájlt, majd add hozzá a *KonyvContext* függőséget a szolgáltatásokhoz.

### Adatbázis elkészítése
Az Eszközök menüben válaszd a **NuGet Package Manager**\-t, majd a **Package Manager Console** elemet. A Package Manager Console ablakban írd be a következő parancsot:

`add-migration Start`

Ez a parancs létrehoz egy Migrations mappát, és hozzáad egy új mai dátum és Start nevű kódfájlt, ami a migrációt készíti elő. Indítsd el a XAMPP-ot és rajta MySQL szolgáltatást.

Package Manager Console ablakban írd be a következő parancsot:

`update-database`

Ez a parancs létrehozza az adatbázist a megadott connectionString és a migrációs fájl alapján. A phpMyAdmin felületen ellenőrizheted az elkészült adatbázist.

## Controller hozzáadása
Jobb klikkeljen a Controller mappára majd hozzon létre a varázsló segítségével egy API Controllert Enitity Framework segítségével a *Konyv* osztályhoz *KonyekController* néven.

> Törölje ki belőle a generált a Put, Post és Delete metódusokat, mert ezekre nem lesz szükség az oktatóanyagban.

## DTO osztályok hozzáadása
Ha most futtatod az alkalmazást, és elküldi a GET-kérést a /api/konyvek/1 címre, a válasz a következőhöz hasonlóan néz ki.

```json
{
    "KonyvId": 1,
    "Cim": "Alapítvány",
    "Mufaj": "Sci-fi",
    "MegjelenesiDatum": "1942-05-01T00:00:00",
    "Leiras": "Az Alapítvány-sorozat Isaac Asimov eredetileg trilógiának induló sci-fi műve, amely végül hét regényből álló sorozattá bővült.",
    "Ar": 3315,
    "SzerzoId": 1,
    "Szerzo": null
}
```

Szeretnénk, hogy ez a kérés a mezők egy részhalmazát adja vissza. Azt is szeretnénk, hogy a szerző nevét adja vissza a szerző azonosítója helyett. Ennek eléréséhez módosítani fogjuk a vezérlő metódusait, hogy az EF modell helyett egy *adatátviteli objektumot* (*data transfer object* - DTO) adjunk vissza. A DTO egy olyan objektum, amelyet csak adatátvitelre terveztek.

A Solution Explorer-ben kattintson a jobb gombbal a projektre, és válassza az **Add** | **New Folder** lehetőséget. Nevezd el a mappát "DTOs"-nak. Adj hozzá egy *KonyvDto* nevű osztályt a DTOs mappához a következő definícióval:

```csharp
namespace KonyvAPI.DTOs
{
    public class KonyvDto
    {
        public string Cim { get; set; } = null!;
        public string Szerzo { get; set; } = null!;
        public string? Mufaj { get; set; }
    }
}
```

Adj hozzá egy másik *KonyvReszletDto* osztályt.

```csharp
namespace KonyvAPI.DTOs
{
    public class KonyvReszletDto
    {
        public string Cim { get; set; } = null!;
        public string? Mufaj { get; set; }
        public DateTime? MegjelenesiDatum { get; set; }
        public string? Leiras { get; set; }
        public decimal? Ar { get; set; }
        public string Szerzo { get; set; } = null!;
    }
}
```

Készíts egy statikus *Conversions* osztályt a DTO mappában, ami átalakítja a kapott Konyv objektumokat DTO objektumokká.

```csharp
using System.Collections.Generic;
using System.Linq;
using KonyvAPI.DTOs;
using KonyvAPI.Models;

namespace KonyvAPI.DTOs
{
    public static class Conversions
    {
        public static KonyvDto ToDto(this Konyv konyv)
        {
            return new KonyvDto()
            {
                Cim = konyv.Cim,
                Mufaj = konyv.Mufaj,
                Szerzo = konyv.Szerzo.Nev
            };
        }

        public static IEnumerable<KonyvDto> ToDto(this IEnumerable<Konyv> konyvek)
        {
            return konyvek.Select(ToDto);
        }
    }
}
```

Ezután frissítsd a *KonyvekController* osztályt legelső két végpontját a *KonyvDto* példányok visszaadásához. Az átalakításhoz módosítani kell a visszatérési típust és be kell illeszteni *ToDto* metódust a végére, a *KonyvDto* példányokba való átalakításhoz.

```csharp
// GET: api/Konyvek
[HttpGet]
public async Task<IEnumerable<KonyvDto>> GetKonyvek()
{
    var konyvek = await _context.Konyvek.Include(x => x.Szerzo).ToListAsync();
    return konyvek.ToDto();
}

// GET: api/Konyvek/5
[HttpGet("{id:int}")]
public async Task<ActionResult<KonyvDto>> GetKonyv(int id)
{
    var konyv = await _context.Konyvek.Include(x => x.Szerzo).FirstOrDefaultAsync(x => x.KonyvId == id);
    if (konyv == null)
    {
        return NotFound();
    }
    return konyv.ToDto();
}
```

Ha most futtatja az alkalmazást, és lekéri az `/api/konyvek/1`-et, a válasz törzsének így kell kinéznie:
```json
{
    "Cim": "Alapítvány",
    "Szerzo": "Isaac Asimov",
    "Mufaj": "Sci-fi"
}
```

## Útvonal attribútumok
Nézzük meg a már előre elkészített útvonal attribútumokat. A Controller osztály tetején láthatjuk az ún. **RoutePrefix** attribútumot. Ez az attribútum határozza meg a kezdeti URI szegmenseket a vezérlő összes metódusához.

## Könyv részleteinek lekérdezése
A könyv részleteinek megtekintéséhez az kliens egy GET kérést küld a `/api/konyvek/{id}/reszletek` címre, ahol az `{id}` a könyv azonosítója.

Bővítsük ki a *Conversions* osztályt még egy statikus metódussal:

```csharp
public static KonyvReszletDto ToReszletDto(this Konyv konyv)
{
    return new KonyvReszletDto()
    {
        Cim = konyv.Cim,
        Mufaj = konyv.Mufaj,
        MegjelenesiDatum = konyv.MegjelenesiDatum,
        Leiras = konyv.Leiras,
        Ar = konyv.Ar,
        Szerzo = konyv.Szerzo.Nev
    };
}
```

Add hozzá a következő metódust a *KonyvController* osztályhoz.

```csharp
// GET: api/Konyvek/5/reszletek
[HttpGet]
[Route("{id:int}/reszletek")]
public async Task<ActionResult<KonyvReszletDto>> GetKonyvReszlet(int id)
{
    var konyv = await _context.Konyvek.Include(x => x.Szerzo).FirstOrDefaultAsync(x => x.KonyvId == id);
    if (konyv == null)
    {
        return NotFound();
    }
    return konyv.ToReszletDto();
}
```

Ha az `/api/konyvek/1/reszletek` URI-t kérdezed le, a válasz így fog kinézni:

```json
{
    "Cim": "Alapítvány",
    "Mufaj": "Sci-fi",
    "MegjelenesiDatum": "1942-05-01T00:00:00",
    "Leiras": "Az Alapítvány-sorozat Isaac Asimov eredetileg trilógiának induló sci-fi műve, amely végül hét regény ",
    "Ar": 3315,
    "Szerzo": "Isaac Asimov"
}
```

## Könyvek lekérdezése műfaj szerint
Egy adott műfajhoz tartozó könyvek listájának megtekintéséhez a kliens egy GET kérést küld az `/api/konyvek/mufaj` címre, ahol a *mufaj* a műfaj neve. (Például `/api/konyvek/sci-fi`.)

Add hozzá a következő módszert a *KonyvekController*hez.

```csharp
// GET: api/Konyvek/mufajneve
[HttpGet]
[Route("{mufaj}")]
public async Task<IEnumerable<KonyvDto>> GetKonyvekMufajSzerint(string mufaj)
{
    var konyvek = await _context.Konyvek.Include(x => x.Szerzo)
        .Where(x => x.Mufaj.Equals(mufaj))
        .ToListAsync();
    return konyvek.ToDto();
}
```

Itt egy olyan útvonalat határozunk meg, amely egy `{mufaj}` paramétert tartalmaz az URI sablonban. Figyeld meg, hogy a Web API képes megkülönböztetni ezt a két URI-t, és különböző metódusokhoz irányítani őket:
- `/api/konyvek/1`
- `/api/konyvek/sci-fi`

Ennek az az oka, hogy a *GetKonyv* metódus tartalmaz egy megkötést, miszerint az „id” szegmensnek egész számnak kell lennie:

```csharp
// GET: api/Konyvek/5
[HttpGet("{id:int}")]
public async Task<ActionResult<KonyvDto>> GetKonyv(int id)
```

Ha az `/api/konyvek/sci-fi`-t kéred, a válasz így néz ki:

```json
[
    {
        "Cim": "Alapítvány",
        "Szerzo": "Isaac Asimov",
        "Mufaj": "Sci-fi"
    }
]
```

## Könyvek lekérdezése szerző szerint
Egy adott szerző könyveinek listájának megtekintéséhez a kliens egy GET kérést küld az `/api/szerzok/id/konyvek` címre, ahol az `id` a szerző azonosítója.

Add hozzá a következő kódot a *KonyvekController*hez:

```csharp
// GET: api/szerzok/1/konyvek
[HttpGet]
[Route("~/api/szerzok/{szerzoId:int}/konyvek")]
public async Task<IEnumerable<KonyvDto>> GetKonyvekSzerzoSzerint(int szerzoId)
{
    var konyvek = await _context.Konyvek.Include(x => x.Szerzo)
        .Where(x => x.SzerzoId == szerzoId)
        .ToListAsync();
    return konyvek.ToDto();
}
```

Ez a példa azért érdekes, mert a szerzőket a könyvek gyermekforrásaként kezeli. Ez a minta meglehetősen gyakori a RESTful API-kban.

## Könyvek lekérdezése dátum alapján
A könyvek megjelenési dátum szerinti listájának megtekintéséhez a kliens egy GET kérést küld a `/api/konyvek/datum/yyyy-mm-dd` címre, ahol az `yyyy-mm-dd` a dátum.

Íme az egyik módja ennek:

```csharp
// GET: api/Konyvek/datum/2013-02-16
[HttpGet]
[Route("datum/{megjelenesiDatum:datetime}")]
public async Task<IEnumerable<KonyvDto>> GetKonyvek(DateTime megjelenesiDatum)
{
    var konyvek = await _context.Konyvek.Include(x => x.Szerzo)
        .Where(x => x.MegjelenesiDatum == megjelenesiDatum)
        .ToListAsync();
    return konyvek.ToDto();
}
```

A `{megjelenesiDatum:datetime}` paraméternek egy **DateTime** értékkel kell megegyeznie. Ez működik, de valójában megengedőbb, mint szeretnénk. Például ezek az URI-k is megfelelnek az útvonalnak:
- `/api/konyvek/datum/Thu, 01 May 2008`
- `/api/konyvek/datum/2000-12-16T00:00:00`

Ezen URI-k engedélyezésével semmi baj. Mindazonáltal korlátozhatjuk az útvonalat egy adott formátumra, ha reguláris kifejezés kényszert adsz hozzá az útvonalsablonhoz:

```csharp
[Route("datum/{megjelenesiDatum:datetime:regex(\\d{4}-\\d{2}-\\d{2})}")]
public async Task<IEnumerable<KonyvDto>> GetKonyvek(DateTime megjelenesiDatum)
```

Figyeld meg, hogy nem használjuk a reguláris kifejezést annak ellenőrzésére, hogy valódi dátumot kaptunk-e. Ez akkor történik meg, amikor a Web API megpróbálja átalakítani az URI szegmenst **DateTime** példányá. Az érvénytelen dátumot, például a '2012-47-99'-et, nem sikerül konvertálni, és az ügyfél 404-es hibát kap.

A perjel elválasztót (`/api/konyvek/datum/yyyy/mm/dd`) is támogathatja, ha hozzáadsz egy másik **\[Route\]** attribútumot egy másik reguláris kifejezéssel.

```csharp
[Route("datum/{megjelenesiDatum:datetime:regex(\\d{{4}}-\\d{{2}}-\\d{{2}})}")] 
[Route("datum/{*megjelenesiDatum:datetime:regex(\\d{{4}}/\\d{{2}}/\\d{{2}})}")] // új
```

Van itt egy apró, de fontos részlet. A második útvonalsablonban egy helyettesítő karakter (`*`) található a `{megjelenesiDatum}` paraméter elején: `{*megjelenesiDatum: ... }`

Ez közli az útválasztó motorral, hogy a `{megjelenesiDatum}` megegyezik vagy lefedi az URI többi részét. Alapértelmezés szerint egy sablonparaméter egyetlen URI szegmensnek felel meg. Ebben az esetben azt szeretnénk, hogy a `{megjelenesiDatum}` több URI szegmenst fedjen le, pl: `/api/konyvek/datum/1942/05/01`

## Összegzés
Az attribútum-útválasztás nagyobb irányítást és rugalmasságot biztosít az API URI-végpontjai tervezésekor. Lehetővé teszi az útvonalak paramétereinek pontosabb meghatározását és validálását, így az API-k könnyebben érthetők és használhatók.
