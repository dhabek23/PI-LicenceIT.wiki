# Specifikacija softverskih zahtjeva
## Sustav upravljanja softverskim licencama i instalacijama u IT odjelu Fakulteta

**Kolegij:** Programsko inženjerstvo  
**Akademska godina:** 2025/2026  
**Autor:** Dorijan Habek  
**Datum:** 22.3.2026.

---

## Sadržaj
1. [Uvod](#1-uvod)
   - [1.1 Svrha](#11-svrha)
   - [1.2 Opseg](#12-opseg)
   - [1.3 Definicije, akronimi i skraćenice](#13-definicije-akronimi-i-skraenice)
   - [1.4 Reference](#14-reference)
   - [1.5 Struktura dokumenta](#15-struktura-dokumenta)
2. [Općeniti opis](#2-openiti-opis)
   - [2.1 Perspektiva proizvoda](#21-perspektiva-proizvoda)
   - [2.2 Funkcije proizvoda](#22-funkcije-proizvoda)
   - [2.3 Karakteristike korisnika](#23-karakteristike-korisnika)
   - [2.4 Ograničenja](#24-ogranienja)
   - [2.5 Pretpostavke i ovisnosti](#25-pretpostavke-i-ovisnosti)
3. [Funkcionalni zahtjevi](#3-funkcionalni-zahtjevi)
4. [Nefunkcionalni zahtjevi](#4-nefunkcionalni-zahtjevi)
   - [4.1 Izgled softvera](#41-izgled-softvera)
   - [4.2 Sigurnost i privatnost](#42-sigurnost-i-privatnost)
5. [Skice zaslona](#5-skice-zaslona)

---

# 1. Uvod

## 1.1 Svrha

Ovaj dokument predstavlja specifikaciju softverskih zahtjeva (SRS) za Sustav upravljanja softverskim licencama i instalacijama u IT odjelu Fakulteta. Dokument je namijenjen developerima koji će implementirati rješenje, testerima koji će verificirati ispunjenje zahtjeva, te naručitelju (IT odjel Fakulteta) koji treba potvrditi da dokument ispravno odražava njihove potrebe.

## 1.2 Opseg

Softversko rješenje nosi naziv **LicenceIT**. Radi se o potpuno novom rješenju koje zamjenjuje trenutni sustav temeljen na Excel tablicama, e-mail komunikaciji i osobnim bilješkama.

LicenceIT će omogućiti:
- Centralizirani pregled softvera, licenci i aktivnih instalacija
- Podnošenje i obradu zahtjeva za instalaciju softvera
- Praćenje raspoloživosti licenci u stvarnom vremenu
- Generiranje izvještaja za potrebe internih i vanjskih revizija

LicenceIT **neće** omogućiti:
- Automatsku instalaciju softvera na udaljenim uređajima
- Upravljanje hardverskim inventarom izvan konteksta softverskih instalacija
- Integraciju s vanjskim sustavima nabave ili financijama

Uvođenjem sustava očekuje se eliminacija ručnog praćenja licenci, smanjenje rizika prekoračenja broja licenciranih instalacija te brža i pouzdanija priprema revizijskih izvještaja.

## 1.3 Definicije, akronimi i skraćenice

| Pojam | Definicija |
|---|---|
| **SRS** | Software Requirements Specification — dokument specifikacije softverskih zahtjeva |
| **Licenca** | Pravni dokument koji definira uvjete korištenja određenog softvera |
| **Per-seat licenca** | Model licenciranja gdje svaka aktivna instalacija zauzima jedno od unaprijed definiranog broja mjesta |
| **Pretplata po korisniku** | Model licenciranja gdje se plaća po aktivnom korisniku, bez fiksnog gornjeg limita |
| **Aktivna instalacija** | Instalacija softvera na uređaju koja se trenutno smatra aktivnom i troši licencno pravo |
| **IT odjel** | Informacijsko-tehnološki odjel Fakulteta, naručitelj i administrator sustava |
| **Uređaj** | Računalo (stolno, prijenosno, učionica, laboratorij) evidentirano u sustavu |
| **Inventarni broj** | Jedinstveni identifikator uređaja u evidenciji Fakulteta |

## 1.4 Reference

- Korisnički zahtjevi za Sustav upravljanja softverskim licencama i instalacijama u IT odjelu Fakulteta — dokument opisa problemske domene, IT odjel Fakulteta, 2026.

## 1.5 Struktura dokumenta

Dokument je organiziran na sljedeći način:
- **Poglavlje 1** daje uvodni kontekst, svrhu i pojmovnik
- **Poglavlje 2** opisuje općenite karakteristike sustava, korisnike i ograničenja
- **Poglavlje 3** sadrži detaljne funkcionalne zahtjeve
- **Poglavlje 4** sadrži nefunkcionalne zahtjeve
- **Poglavlje 5** prikazuje skice zaslona (wireframes)

---

# 2. Općeniti opis

## 2.1 Perspektiva proizvoda

LicenceIT je samostalna desktop aplikacija koja se izvodi na Windows operacijskom sustavu unutar interne mreže Fakulteta. Sustav nije dio nekog šireg softverskog sustava, već zamjenjuje postojeći neslužbeni sustav praćenja baziran na Excel tablicama i e-mail komunikaciji.

Aplikacija komunicira s lokalnom bazom podataka smještenom unutar interne mreže. Ne postoji veza s vanjskim sustavima niti s internetom. Svi korisnici pristupaju sustavu isključivo s uređaja spojenih na internu mrežu Fakulteta.

## 2.2 Funkcije proizvoda

Glavne funkcije sustava su:

- **Upravljanje softverom** — evidencija svih softverskih paketa koji se koriste na Fakultetu
- **Upravljanje licencama** — evidencija licenci po tipu (per-seat i pretplata po korisniku), praćenje raspoloživosti i isteka
- **Upravljanje uređajima** — evidencija računala, učionica i laboratorija s pratećim instalacijama
- **Zahtjevi za instalaciju** — podnošenje, obrada i praćenje zahtjeva za instalaciju softvera
- **Deaktivacija instalacija** — evidencija uklanjanja softvera ili rashodovanja uređaja
- **Izvještaji i statistike** — generiranje preglednih izvještaja za revizije i planiranje budžeta

## 2.3 Karakteristike korisnika

Sustav predviđa dvije korisničke uloge:

**Korisnik (zaposlenik Fakulteta)**
- Nastavno i administrativno osoblje
- Osnovna računalna pismenost
- Koristi sustav povremeno, isključivo za podnošenje zahtjeva i praćenje statusa
- Nema pristup administrativnim funkcijama

**IT administrator**
- Djelatnik IT odjela Fakulteta
- Napredna tehnička i računalna pismenost
- Svakodnevno koristi sustav
- Ima pristup svim funkcijama: obradi zahtjeva, upravljanju licencama, uređajima, korisnicima i šifarnicima

## 2.4 Ograničenja

- Aplikacija se izvodi isključivo na **Windows** operacijskom sustavu
- Sustav radi samo unutar **interne mreže** Fakulteta — nema pristupa s interneta
- Osobni podaci korisnika (ime, e-mail) moraju biti obrađivani u skladu s **GDPR** propisima
- Broj istovremenih korisnika ograničen je kapacitetom interne mreže i poslužitelja baze podataka
- Sustav ne smije dopustiti evidenciju instalacije koja bi **prekoračila** licenciranu kvotu (per-seat model)

## 2.5 Pretpostavke i ovisnosti

- Pretpostavlja se da svaki uređaj ima jedinstven inventarni broj ili naziv u evidenciji Fakulteta
- Pretpostavlja se da IT odjel redovito unosi nove licence i uređaje u sustav
- Sustav ovisi o dostupnosti lokalne baze podataka unutar interne mreže
- Ukoliko dođe do promjena u zakonskoj regulativi vezanoj uz licenciranje softvera ili GDPR, zahtjevi vezani uz reviziju i privatnost podataka morat će biti redefinirani

---

# 3. Funkcionalni zahtjevi

---

### F-01 — Prikaz popisa licenci i raspoloživosti

| Polje | Sadržaj |
|---|---|
| **Identifikator** | F-01 |
| **Zahtjev** | Sustav će omogućiti prikaz popisa svih licenci uz informacije o tipu licence (per-seat ili pretplata po korisniku), ukupnom broju mjesta, broju zauzetih mjesta i broju preostalih mjesta, filtrirano po softveru ili tipu licence. |
| **Obrazloženje** | IT administratori moraju u svakom trenutku moći brzo utvrditi raspoloživost pojedinih licenci bez ručnog prebrojavanja iz tablica. |
| **Način provjere** | Nakon unosa licence s 10 mjesta i evidentiranja 3 aktivne instalacije, prikaz mora pokazivati 7 preostalih mjesta. |
| **Prioritet** | 1 |
| **Izvor** | Korisnički zahtjevi — opis problemske domene, IT odjel Fakulteta |

---

### F-02 — Unos zahtjeva za instalaciju softvera

| Polje | Sadržaj |
|---|---|
| **Identifikator** | F-02 |
| **Zahtjev** | Sustav će omogućiti korisniku unos zahtjeva za instalaciju softvera navođenjem imena i prezimena, e-mail adrese, naziva i verzije softvera, inventarnog broja ili naziva uređaja te razloga i opisa upotrebe. |
| **Obrazloženje** | Zahtjevi za instalaciju trenutno se podnose e-mailom bez strukturiranog obrasca, što otežava obradu. Digitalni obrazac omogućuje standardiziran unos i praćenje zahtjeva. |
| **Način provjere** | Korisnik ispunjava sva polja obrasca i šalje zahtjev. Zahtjev se pojavljuje u listi zahtjeva na strani IT administratora sa svim unesenim podacima. |
| **Prioritet** | 1 |
| **Izvor** | Korisnički zahtjevi — opis problemske domene, IT odjel Fakulteta |

---

### F-03 — Obrada zahtjeva za instalaciju

| Polje | Sadržaj |
|---|---|
| **Identifikator** | F-03 |
| **Zahtjev** | Sustav će omogućiti IT administratoru obradu zahtjeva za instalaciju provjerom raspoloživosti licence, odabirom konkretne licence koja pokriva instalaciju te evidentiranjem instalacije kao aktivne, pri čemu sustav automatski smanjuje broj preostalih mjesta kod per-seat licenci ili bilježi novog aktivnog korisnika kod pretplatnog modela. |
| **Obrazloženje** | Ručna provjera raspoloživosti licence trenutno je spora i podložna greškama. Automatska provjera i vezivanje zahtjeva na licencu eliminira te probleme. |
| **Način provjere** | Administrator obrađuje zahtjev, odabire licencu i potvrđuje instalaciju. Broj zauzetih mjesta na odabranoj licenci raste za 1, a instalacija se pojavljuje u evidenciji aktivnih instalacija. |
| **Prioritet** | 1 |
| **Izvor** | Korisnički zahtjevi — opis problemske domene, IT odjel Fakulteta |

---

### F-04 — Evidentiranje deaktivacije instalacije

| Polje | Sadržaj |
|---|---|
| **Identifikator** | F-04 |
| **Zahtjev** | Sustav će omogućiti IT administratoru evidentiranje deaktivacije instalacije softvera s uređaja navođenjem razloga (uklanjanje softvera, rashodovanje uređaja, promjena korisnika), nakon čega sustav automatski oslobađa licencno mjesto ili deaktivira korisničku pretplatu. |
| **Obrazloženje** | Bez urednog zatvaranja instalacija ostaju "zaboravljene" instalacije koje troše licencna prava i stvaraju lažnu sliku zauzetosti. |
| **Način provjere** | Administrator deaktivira instalaciju na uređaju. Broj zauzetih mjesta na pripadajućoj licenci smanjuje se za 1, a instalacija mijenja status iz "aktivna" u "neaktivna". |
| **Prioritet** | 1 |
| **Izvor** | Korisnički zahtjevi — opis problemske domene, IT odjel Fakulteta |

---

### F-05 — Prikaz aktivnih instalacija po softveru i uređaju

| Polje | Sadržaj |
|---|---|
| **Identifikator** | F-05 |
| **Zahtjev** | Sustav će omogućiti prikaz svih aktivnih instalacija filtriranih po nazivu softvera ili po uređaju, s prikazom korisnika, datuma instalacije i povezane licence. |
| **Obrazloženje** | IT odjel mora moći brzo odgovoriti na pitanja poput "Na kojim je računalima instaliran ovaj softver?" koja su trenutno nemoguća bez pretraživanja više tablica. |
| **Način provjere** | Administrator odabire filtar po softveru X. Prikaz prikazuje samo uređaje na kojima je softver X aktivan, s točnim podacima o korisniku i licenci. |
| **Prioritet** | 2 |
| **Izvor** | Korisnički zahtjevi — opis problemske domene, IT odjel Fakulteta |

---

### F-06 — Praćenje statusa zahtjeva od strane korisnika

| Polje | Sadržaj |
|---|---|
| **Identifikator** | F-06 |
| **Zahtjev** | Sustav će omogućiti korisniku pregled statusa vlastitih podnesenih zahtjeva za instalaciju (u obradi, odobreno, odbijeno) te otkazivanje aktivne pretplate kada softver više nije potreban. |
| **Obrazloženje** | Korisnici trenutno nemaju uvid u status zahtjeva i moraju slati dodatne e-mailove za provjeru. Transparentnost smanjuje broj upita prema IT-u. |
| **Način provjere** | Nakon što administrator promijeni status zahtjeva, korisnik pri sljedećoj prijavi vidi ažurirani status svojeg zahtjeva. |
| **Prioritet** | 2 |
| **Izvor** | Korisnički zahtjevi — opis problemske domene, IT odjel Fakulteta |

---

### F-07 — Generiranje revizijskog izvještaja

| Polje | Sadržaj |
|---|---|
| **Identifikator** | F-07 |
| **Zahtjev** | Sustav će omogućiti IT administratoru generiranje revizijskog izvještaja koji sadrži popis svih licenci, broj kupljenih i aktivnih instalacija te popis uređaja na kojima je softver instaliran, s mogućnošću izvoza u PDF ili Excel format. |
| **Obrazloženje** | Priprema revizijskih izvještaja trenutno zahtijeva ručno prikupljanje podataka iz više izvora i traje dugo. Automatski izvještaj skraćuje taj proces na nekoliko minuta. |
| **Način provjere** | Administrator pokreće generiranje izvještaja. Dobiveni dokument sadrži sve licence s točnim brojevima instalacija koji odgovaraju stanju u sustavu. |
| **Prioritet** | 2 |
| **Izvor** | Korisnički zahtjevi — opis problemske domene, IT odjel Fakulteta |

---

### F-08 — Prikaz statističkih podataka o korištenju licenci

| Polje | Sadržaj |
|---|---|
| **Identifikator** | F-08 |
| **Zahtjev** | Sustav će omogućiti prikaz statističkih podataka o iskorištenosti licenci u obliku grafičkog prikaza, uključujući postotak iskorištenosti po licenci, broj aktivnih pretplata po korisniku te trend promjena kroz vremenski period. |
| **Obrazloženje** | Statistički pregled pomaže IT odjelu u planiranju budžeta i pravovremenom prepoznavanju licenci koje se ne koriste ili se bliže iscrpljenju kapaciteta. |
| **Način provjere** | Administrator otvara statistički pregled. Za licencu s 10 mjesta od kojih su 7 zauzeta, prikaz pokazuje 70% iskorištenosti. |
| **Prioritet** | 3 |
| **Izvor** | Korisnički zahtjevi — opis problemske domene, IT odjel Fakulteta |

---

## 3.1 Dinamika realizacije zahtjeva

Zahtjevi F-01, F-02, F-03 i F-04 predstavljaju jezgru sustava i moraju biti realizirani u inicijalnoj verziji. Zahtjevi F-05 i F-06 planiraju se za inicijalnu verziju, ali mogu biti odgođeni za drugu iteraciju. Zahtjevi F-07 i F-08 planiraju se za prvu nadogradnju sustava nakon inicijalnog puštanja u rad.

---

# 4. Nefunkcionalni zahtjevi

## 4.1 Izgled softvera

| Polje | Sadržaj |
|---|---|
| **Identifikator** | NF-01 |
| **Zahtjev** | Sustav će imati formalan i pregledan vizualni stil primjeren poslovnom okruženju, s konzistentnom navigacijom, čitljivim fontovima i jasnim vizualnim razlikovanjem statusa (npr. crveno za prekoračenje licence, zeleno za raspoloživost, žuto za upozorenja). |
| **Obrazloženje** | Aplikacija se koristi u profesionalnom okruženju IT odjela. Pregledan i konzistentan dizajn smanjuje mogućnost pogrešnog čitanja podataka i ubrzava svakodnevni rad. |
| **Način provjere** | Korisničko testiranje s djelatnicima IT odjela — najmanje 80% ispitanika mora ocijeniti sučelje kao pregledno i intuitivno. |
| **Prioritet** | 2 |
| **Izvor** | Korisnički zahtjevi — opis problemske domene, IT odjel Fakulteta |

## 4.2 Sigurnost i privatnost

| Polje | Sadržaj |
|---|---|
| **Identifikator** | NF-02 |
| **Zahtjev** | Sustav će osigurati autentifikaciju korisnika pri prijavi te kontrolu pristupa prema korisničkoj ulozi, pri čemu obični korisnici ne smiju imati pristup administrativnim funkcijama, a osobni podaci korisnika moraju biti obrađivani u skladu s GDPR propisima. |
| **Obrazloženje** | Sustav sadrži osjetljive podatke o korisnicima i licencama. Neovlašteni pristup administrativnim funkcijama mogao bi dovesti do pogrešnih izmjena podataka ili curenja informacija. |
| **Način provjere** | Testiranje prijavom s korisničkim računom — korisnik ne smije imati vidljive niti dostupne administrativne funkcije. Pokušaj izravnog pristupa admin stranicama mora biti blokiran. |
| **Prioritet** | 1 |
| **Izvor** | Korisnički zahtjevi — opis problemske domene, IT odjel Fakulteta |

---

# 5. Skice zaslona
<img width="1441" height="813" alt="dashboard" src="https://github.com/user-attachments/assets/e8c404a4-6d91-428a-88d6-6a6eb838a85c" />

<img width="1165" height="657" alt="licenses" src="https://github.com/user-attachments/assets/466931ed-640e-473a-ad3e-c450b821e1ea" />

<img width="1573" height="889" alt="requests" src="https://github.com/user-attachments/assets/e26d2dd9-c74b-4b22-b4ee-3e80dec611f9" />

<img width="1575" height="889" alt="create-request" src="https://github.com/user-attachments/assets/d24de4cf-64bf-4216-89c9-022b6accae65" />

<img width="1311" height="741" alt="statistics" src="https://github.com/user-attachments/assets/b49e3732-8c50-47b6-b33b-4842651998c9" />

<img width="1308" height="737" alt="reports" src="https://github.com/user-attachments/assets/f8f35f03-fb83-4383-bd5a-11ef7aaf4470" />





