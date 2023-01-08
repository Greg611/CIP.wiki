# Ez a beadandó wiki!
A program célja, hogy a felhasználók az adatbázisban található filmekből saját gyűjteményeket tudjanak létrehozni. Ezeket később képesek módosítani, kilistázni, törölni belőlük filmeket vagy akár teljes gyűjteményeket törölni.

## Felhasználói műveletek

Felhasználóként( [[User|User]] ) bejelentkezve megtekinthetik a saját adataikat és az általuk létrehozott gyűjteményeket.
A felhasználói műveletek mind regisztrációhoz vannak kötve.
* [[Regisztráció|Regisztráció]]

Ha a felhasználó a gyűjteményre( [[Collection|Collection]] ) kattint megtekintheti a benne lévő filmeket.
A gyűjteményeken kívül a felhasználó meg tudja nézni az adatbázisban lévő összes filmet, ha pedig rákattint egy filmre akkor a film adatai is láthatóvá válnak( [[Movie|Movie]] ).

### Filmek adatai:
* Rendező(k) ( [[CastMember|CastMember]] )
* Stábtagok( [[CastMember|CastMember]] )
* Movie entitás adatai( [[Movie|Movie]] )
* A filmhez tartozó tag-ek( [[Tags|Tags]] )


## Admin műveletek

Ha adminként jelentkezik be egy felhasználó, akkor minden film, szinész, tag és rendező adatlapja melletti szerkesztés ikonra kattintva tudja azokat szerkeszteni. Az oldal jobb felső sarkában lévő + jelre kattintva tud létrehozni újabb példányt.
Képes továbbá kilistázni az összes felhasználót és azok tulajdonságait.
* [[Admin|Admin]]