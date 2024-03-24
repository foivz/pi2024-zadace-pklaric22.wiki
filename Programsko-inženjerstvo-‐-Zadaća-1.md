# 1. Specifikacija softverskih zahtjeva za "Sustav za praćenje narudžbi u studentskom restoranu"
Autor: Patrik Klarić

Kolegij: Programsko inženjerstvo

Akademska godina: 2023./2024.

Datum izrade: 24.03.2024.

# 1. UVOD
## 1.1 Svrha
Svrha ovog dokumenta je specifikacija softverskih zahtjeva za sustav namijenjen praćenju narudžbi u restoranu studentskog centra Varaždin. Dokument je namijenjen cijelom razvojnom timu, uključujući programere, dizajnere, testere i projektne menadžere. Osim što je uloga ovog dokumenta osigurati jasnu i detaljnu osnovu za razvoj i implementaciju softverskog rješenja on je, također, ključan za usklađivanje očekivanja između naručitelja i izvođača. Stoga naručitelji (rukovodstvo SCVZ) također spadaju u ciljnu skupinu ovog dokumneta te ga mogu razumijeti. 

## 1.2 Opseg
Razumijevanje i navigacija kroz širok asortiman jela u studentskim menzama često predstavlja izazov za studente, posebice za one koji tek započinju svoje studentsko putovanje. Ovaj izazov može rezultirati situacijom gdje studenti, potaknuti nesigurnošću oko isprobavanja novih jela, završavaju konstantno birajući ista, već poznata jela. Studentaste je koncipiran kao potpuno novo rješenje koje se usredotočuje na poboljšanje studentskog iskustva u menzi kroz digitalizaciju procesa odabira i narudžbe jela. Primarna svrha ovog rješenja je pružiti studentima platformu za pregled, ocjenjivanje i naručivanje jela, s posebnim naglaskom na smanjenje neodlučnosti kod probavanja novih, različitih jela i ubrzanje protoka narudžbi. Osim osnovne funkcionalnosti Studentaste uvodi i sistem nagrađivanja kroz skupljanje bodova koje studenti mogu pretvoriti u kupone. Ovi kuponi mogu se koristiti za plaćanje narudžbi unutar aplikacije, čime se studenti dodatno motiviraju na aktivno sudjelovanje u ocjenjivanju i naručivanju jela. Osim toga, softversko rješenje olakšava i rad zaposlenicima menze, omogućavajući im da evidentiraju uobičajene narudžbe napravljene na blagajni. Aplikacija će podržavati samo upis kompletnih menija, ne pojedinačnih stavki, radi lakše evidencije i bržeg procesiranja narudžbi. Studentaste, dakle, neće imati uvid u zalihe unutar menze te neće podržavati naručivanje jela izvan okvira studentskog restorana ili dostavu jela. Uvođenjem softverskog rješenja Studentaste očekujemo povećanje zadovoljstva studenata kroz pružanje transparentnih informacije o kvaliteti i popularnosti jela, znatno smanjenje vremena čekanja i djelomičnu eliminaciju redova, poboljšanje kvalitete usluge i ponude jela na temelju stvarnih povratnih informacija studenata.

## 1.3 Definicije, akronimi i skraćenice
   * Studentski restoran, menza: Restoran koji pruža obroke za studente po subvencioniranim cijenama
   * A la carte narudžba: Student samostalno bira jela koja želi naručiti, odabrani obroci iz ponude menija
   * Recenzije jela: Povratne informaije ostavljene od strane studenta nakon konzumiranja jela, uključujući ocjene i komentare o kvaliteti, količini i okusu
   * Status narudžbe: Trenutni status narudžbe studenta, koji može uključivati faze poput "Narudžba zadana", "U obradi", "Jelo pripremljeno", "Posluženo".
   * Meni: Sastoji se od juhe, glavnog jela, priloga i deserta

## 1.4 Reference
1. Dokument Zadatak-SCVZ u kojem su opisani korisnički zahtjevi
2. "830-1998 - IEEE Recomended Practice for Software Requirements Specifications." IEEE, 1998. [Online]. Dostupno: https://ieeexplore.ieee.org/document/720574
3. "Srce - popis jela u studentskom restoranu" Srce, [Online]. Dostupno: https://issp.srce.hr/home/popisjela

## 1.5 Struktura dokumenta
   * U _poglavlju 2_ detaljnije je opisana interakcija Studentaste-a sa korisnicima i drugim sustavima te je opisan kontekst u kojem se nalazi. Također, definirana su ograničenja koja utječu na softversko rješenje
   * U _poglavlju 3_ definirani su i navedeni funkcionalni zahtjevi
   * U _poglavlju 4_ definirani su i navedeni nefunkcionalni zahtjevi
   * U _poglavlju 5_ vizualno su prikazana grafička sučelja Studentaste-a koja prikazuju interakciju korisnika sa samim softverskim rješenjem


# 2. OPĆENITI OPIS
## 2.1 Perspektiva proizvoda
"Studentaste" je potpuno samostalno softversko rješenje koje dohvaća podatke iz sustava "Srce" i sustava studentske menze. To omogućava aplikaciji da studentima pruža aktualne informacije. Interakcija sa "Srcem" i sustavom menze realizira se kroz integraciju API-ja i drugih web servisa, čime se omogućava glatka razmjenapodataka bez potrebe za direktnim djelovanjem korisnika ili osoblja.  


## 2.2 Funkcije proizvoda
Glavne funkcije koje "Studentaste" mora sadržavati:

* Registracija i prijava korisnika u sustav
* Pregled menija i narudžba obroka
* Praćenje statusa narudžbe 
* Recenzije i ocjenjivanje obroka
* Nagrađivanje korisnika bodovima i kuponima
* Evidencija narudžbi
* Izvještavanje i praćenje popularnosti jela
* Administracija kataloga jela

## 2.3 Karakteristike korisnika
U sustav "Studentaste" uključene su tri vrste korisnika, a to su studenti, zaposlenici studentskog restorana te administrator sustava. Studenti predstavljaju najbrojniju grupu korisnika s varirajućim stupnjevima računalne pismenosti i visokom predviđenom učestaloću korištenja. Oni koriste sustav uglanom za dvije ključne aktivnosti: naručivanje obroka i ocjenjivanje istih. Zaposlenici studentskog restorana, uključujući različite uloge poput blagajnika i menadžera, karakteriziraju se srednjom do visokom razinom računalne i tehničke pismenosti te će također intenzivno koristiti "Studentaste". Oni koriste sustav za evidenciju narudžbi i analizu statistike povezane s narudžbama i popularnošću jela. Administratori sustava, s visokom tehničkom pismenosti, imaju zadatak održavanja sustava i pružanja tehničke podrške, s pristupom svim dijelovima sustava.

## 2.4 Ograničenja
Uzimajući u obzir da je za samu prijavu u "Studentaste" potrebno unijeti privatne podatke nužno je ponašati se u skladu s pravilima GDPR-a. Uzimajući u obzit specifičnosti problemske domene i karakteristike predloženog rješenja, nije identificirano prisustvo dodatnih ograničavajućih faktora. Hardveri današnjih mobilnih uređaja su dovoljno snažni za zahtjeve sustava "Studentaste". Očekuje se od izvođača ovog projekta da softversko rješenje bude u skladu s dobrim i ažurnim industrijskim standardima. 

## 2.5 Pretpostavke i ovisnosti
Iako se u vremenskom periodu izrade softverskog rješenja "Studentaste" ne očekuju izmjene u cijenama obroka u studentskim restoranima i u iznosima subvencija za studente, moguće je da će se to mijenjati u budućnosti. Također, potencijalno je moguća promjena i izlazak novih verzija API-ja o koje će ovo softversko rješenje koristiti za dohvaćanje podataka iz vanjskih sustava.

## 2.6 Ostalo
Nema potrebe za elaboracijom ostalih aspekata budućeg softverskog rješenja



# 3. FUNKCIONALNI ZAHTJEVI
 
Identifikator | FZ-1 
-| -|
Zahtjev | TEST 
-| -|
Obrazloženje | 
-| -|
Način
provjere
-| -|
Prioritet
-| -|
Izvor/Porijeklo 