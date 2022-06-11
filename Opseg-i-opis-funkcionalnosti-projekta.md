## Opseg karakteristika koje projekat pokriva
* Validacija bitnih promena u bazi
* Autorizacija JW Tokenima
* Bacanje specificnog izuzetka na svim potrebnim mestima
* Kompletna Swagger Specifikacija
* CodeFirst pristup bazi
* Slanje mejla smtp-om
* Pretrazivanje i paginacija vecine entiteta
* Upload slike
* Belezenje aktivnosti korisnika
* Vracanje odgovarajucih http response kodova

## Detaljnije o funkcionalnostima projekta
Preporucujem da se testira u Swagger-u
### Token
Generisanje JWT tokena, kredencijali admina su email: admin@gmail.com sifra: lozinka
Nakon sto se token dobije, kliknuti na bilo koji otkljucani katanac ili na dugme Authorize na vrhu strane i upisati: Bearer tokenZaAutorizaciju

Ostale funkcionalnosti su opisane u swagger-u