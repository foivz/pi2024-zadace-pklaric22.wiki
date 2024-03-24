# 1. Specifikacija softverskih zahtjeva za "Sustav za praćenje narudžbi u studentskom restoranu"
Autor: Patrik Klarić

Kolegij: Programsko inženjerstvo

Akademska godina: 2023./2024.

Datum izrade: 24.03.2024.

# 1. UVOD
## 1.1 Svrha
Svrha ovog dokumenta je specifikacija softverskih zahtjeva za sustav namijenjen praćenju narudžbi u restoranu studentskog centra Varaždin. Dokument je namijenjen cijelom razvojnom timu, uključujući programere, dizajnere, testere i projektne menadžere. Osim što je uloga ovog dokumenta osigurati jasnu i detaljnu osnovu za razvoj i implementaciju softverskog rješenja on je, također, ključan za usklađivanje očekivanja između naručitelja i izvođača. Stoga naručitelji (rukovodstvo SCVZ) također spadaju u ciljnu skupinu ovog dokumneta te ga mogu razumijeti. 

## 1.2 Opseg
Razumijevanje i navigacija kroz širok asortiman jela u studentskim menzama često predstavlja izazov za studente, posebice za one koji tek započinju svoje studentsko putovanje. Ovaj izazov može rezultirati situacijom gdje studenti, potaknuti nesigurnošću oko isprobavanja novih jela, završavaju konstantno birajući ista, već poznata jela. _Studentaste_ je koncipiran kao potpuno novo rješenje koje se usredotočuje na poboljšanje studentskog iskustva u menzi kroz digitalizaciju procesa odabira i narudžbe jela. Primarna svrha ovog rješenja je pružiti studentima platformu za pregled, ocjenjivanje i naručivanje jela, s posebnim naglaskom na smanjenje neodlučnosti kod probavanja novih, različitih jela i ubrzanje protoka narudžbi. Osim osnovne funkcionalnosti _Studentaste_ uvodi i sistem nagrađivanja kroz skupljanje bodova koje studenti mogu pretvoriti u kupone. Ovi kuponi mogu se koristiti za plaćanje narudžbi unutar aplikacije, čime se studenti dodatno motiviraju na aktivno sudjelovanje u ocjenjivanju i naručivanju jela. Osim toga, softversko rješenje olakšava i rad zaposlenicima menze, omogućavajući im da evidentiraju uobičajene narudžbe napravljene na blagajni. Aplikacija će podržavati samo upis kompletnih menija, ne pojedinačnih stavki, radi lakše evidencije i bržeg procesiranja narudžbi. _Studentaste_, dakle, neće imati uvid u zalihe unutar menze te neće podržavati naručivanje jela izvan okvira studentskog restorana ili dostavu jela. Uvođenjem softverskog rješenja _Studentaste_ očekujemo povećanje zadovoljstva studenata kroz pružanje transparentnih informacije o kvaliteti i popularnosti jela, znatno smanjenje vremena čekanja i djelomičnu eliminaciju redova, poboljšanje kvalitete usluge i ponude jela na temelju stvarnih povratnih informacija studenata.

## 1.3 Definicije, akronimi i skraćenice
   * Studentski restoran, menza: Restoran koji pruža obroke za studente po subvencioniranim cijenama
   * A la carte narudžba: Student samostalno bira jela koja želi naručiti, odabrani obroci iz ponude menija
   * Recenzije jela: Povratne informacije ostavljene od strane studenta nakon konzumiranja jela, uključujući ocjene i komentare o kvaliteti, količini i okusu
   * Status narudžbe: Trenutni status narudžbe studenta, koji može uključivati faze poput "Narudžba zadana", "U obradi", "Jelo pripremljeno", "Posluženo".
   * Meni: Sastoji se od juhe, glavnog jela, priloga i deserta

## 1.4 Reference
1. Dokument Zadatak-SCVZ u kojem su opisani korisnički zahtjevi
2. "830-1998 - IEEE Recomended Practice for Software Requirements Specifications." IEEE, 1998. [Online]. Dostupno: https://ieeexplore.ieee.org/document/720574
3. "Srce - popis jela u studentskom restoranu" Srce, [Online]. Dostupno: https://issp.srce.hr/home/popisjela

## 1.5 Struktura dokumenta
   * U _poglavlju 2_ detaljnije je opisana interakcija _Studentaste_-a sa korisnicima i drugim sustavima te je opisan kontekst u kojem se nalazi. Također, definirana su ograničenja koja utječu na softversko rješenje.
   * U _poglavlju 3_ definirani su i navedeni funkcionalni zahtjevi.
   * U _poglavlju 4_ definirani su i navedeni nefunkcionalni zahtjevi.
   * U _poglavlju 5_ vizualno su prikazana grafička sučelja _Studentaste_-a koja prikazuju interakciju korisnika sa samim softverskim rješenjem.


# 2. OPĆENITI OPIS
## 2.1 Perspektiva proizvoda
_Studentaste_ je potpuno samostalno softversko rješenje koje dohvaća podatke iz sustava "Srce" i sustava studentske menze. To omogućava aplikaciji da studentima pruža aktualne informacije. Interakcija sa "Srcem" i sustavom menze realizira se kroz integraciju API-ja i drugih web servisa, čime se omogućava glatka razmjena podataka bez potrebe za direktnim djelovanjem korisnika ili osoblja.  


## 2.2 Funkcije proizvoda
Glavne funkcije koje _Studentaste_ mora sadržavati:

* Registracija i prijava korisnika u sustav
* Pregled menija i narudžba obroka
* Praćenje statusa narudžbe 
* Recenzije i ocjenjivanje obroka
* Nagrađivanje korisnika bodovima i kuponima
* Evidencija narudžbi
* Izvještavanje i praćenje popularnosti menija
* Administracija kataloga menija

## 2.3 Karakteristike korisnika
U sustav _Studentaste_ uključene su tri vrste korisnika, a to su studenti, zaposlenici studentskog restorana te administrator sustava. Studenti predstavljaju najbrojniju grupu korisnika s varirajućim stupnjevima računalne pismenosti i visokom predviđenom učestaloću korištenja. Oni koriste sustav uglavnom za dvije ključne aktivnosti: naručivanje obroka i ocjenjivanje istih. Zaposlenici studentskog restorana, uključujući različite uloge poput blagajnika i menadžera, karakteriziraju se srednjom do visokom razinom računalne i tehničke pismenosti te će također intenzivno koristiti _Studentaste_. Oni koriste sustav za evidenciju narudžbi i analizu statistike povezane s narudžbama i popularnošću jela. Administratori sustava, s visokom tehničkom pismenosti, imaju zadatak održavanja sustava i pružanja tehničke podrške, s pristupom svim dijelovima sustava.

## 2.4 Ograničenja
Uzimajući u obzir da je za samu prijavu u _Studentaste_ potrebno unijeti privatne podatke nužno je ponašati se u skladu s pravilima GDPR-a. Gledajući na specifičnosti problemske domene i karakteristike predloženog rješenja, nije identificirano prisustvo dodatnih ograničavajućih faktora. Hardveri današnjih mobilnih uređaja su dovoljno snažni za zahtjeve sustava _Studentaste_. Očekuje se od izvođača ovog projekta da softversko rješenje bude u skladu s dobrim i ažurnim industrijskim standardima. 

## 2.5 Pretpostavke i ovisnosti
Iako se u vremenskom periodu izrade softverskog rješenja _Studentaste_ ne očekuju izmjene u cijenama obroka u studentskim restoranima i u iznosima subvencija za studente, moguće je da će se to mijenjati u budućnosti. Također, potencijalno je moguća promjena i izlazak novih verzija API-ja o koje će ovo softversko rješenje koristiti za dohvaćanje podataka iz vanjskih sustava.

## 2.6 Ostalo
Nema potrebe za elaboracijom ostalih aspekata budućeg softverskog rješenja.



# 3. FUNKCIONALNI ZAHTJEVI

Identifikator | FZ-1 
-| -|
Zahtjev | Sustav će omogućiti prijavu korisnicima s važećim studentskim pravima koristeći X-icu ili JMBAG i lozinku.
Obrazloženje | _Studentaste_ ograničava pristup autoriziranim korisnicima i štiti povjerljivost podataka. Valjanost studentskih prava provjerava se u skladu s Informacijskim sustavom studentskih prava (ISSP). Studentu će biti dane na izbor dvije mogućnosti prijave, skeniranje x-ice NFC skenerom na mobilnom uređaju ili upis JMBAG-a s predefiniranom lozinkom.
Način provjere | Upis ispravnih korisničkih podataka treba rezultirati uspješnom autentifikacijom i pružiti korisniku pristup daljnjem radu. Ukoliko su korisnički podaci neispravni autentifikacija je neuspješna i ne smije se omogučiti rad u sustavu.
Prioritet| 1
Izvor/Porijeklo | Korisnički zahtjevi

Skica zaslona zahtjeva se može vidjeti [ovdje](https://github.com/foivz/pi2024-zadace-pklaric22/blob/master/Documentation/Prijava%20u%20sustav.png)

Identifikator | FZ-2 
-| -|
Zahtjev | Sustav će omogućiti prikaz svih dostupnih recenzija jela za posljednja 24 sata.
Obrazloženje | _Studentaste_ omogućuje pregled recenzija jela koje su unesene u sustav u posljednja 24 sata.
Način provjere | Testiranjem provjeriti prikazuju li se recenzije jela i nakon isteklog roka od 24 sata.
Prioritet| 2
Izvor/Porijeklo | Korisnički zahtjevi

Skica zaslona zahtjeva se može vidjeti [ovdje](https://github.com/foivz/pi2024-zadace-pklaric22/blob/master/Documentation/Naslovna%20strana.png)

Identifikator | FZ-3 
-| -|
Zahtjev | Sustav će omogućiti studentima recenziranje jela.
Obrazloženje | _Studentaste_ omogućuje studentima recenziranje jela pod uvjetom da postoji povezana narudžba ne starija od 24 sata i omogućit će samo jednu recenziju po narudžbi kako bi se spriječila zlouporaba sustava i osigurala valjanost povratne informacije. Studenti mogu ocjeniti jelo na skali od 1 do 5, uključujući okus, količinu i opcionalni komentar.
Način provjere | Verifikacija kroz testiranje sustava: 1. Provjera postoji li narudžba prije nego se recenzija dopusti 2. Provjera vremena narudžbe 3. Testiranje jedinstvenosti recenzije.
Prioritet| 1
Izvor/Porijeklo | Korisnički zahtjevi

Skica zaslona zahtjeva se može vidjeti [ovdje](https://github.com/foivz/pi2024-zadace-pklaric22/blob/master/Documentation/Recenzija%20menia.png)

Identifikator | FZ-4
-| -|
Zahtjev | Sustav će omogućiti generiranje i slanje izvještaja voditelju menze o prosječnim ocjenama menija ispod prosjeka.
Obrazloženje | Omogućuje brzu reakciju i prilagodbu ponude menija, ukoliko neki meni konstantno dobiva loše recenzije bit će izmijenjen ili uklonjen. 
Način provjere | Simulirat će se uvjeti koji pokreću generiranje i slanje izvještaja.
Prioritet| 3
Izvor/Porijeklo | Korisnički zahtjevi

Skica zaslona zahtjeva se može vidjeti [ovdje ](https://github.com/foivz/pi2024-zadace-pklaric22/blob/master/Documentation/Izvje%C5%A1taj%20voditelju%20smjene.png)

Identifikator | FZ-5
-| -|
Zahtjev | Sustav će omogućiti prikaz statistike najpopularnijih menija.
Obrazloženje | Temeljeno na ocjenama i narudžbama _Studentaste_ će pružati uvid u preference studenata s ciljem unaprijeđenje menija.
Način provjere | Nakon nekoliko testnih recenzija izvještaj se uspoređuje sa testnim ocjenama.
Prioritet| 4
Izvor/Porijeklo | Korisnički zahtjevi

Skica zaslona zahtjeva se može vidjeti [ovdje](https://github.com/foivz/pi2024-zadace-pklaric22/blob/master/Documentation/najpop.png)

Identifikator | FZ-6
-| -|
Zahtjev | Sustav će omogućiti dodijeljivanje poklon bodova korisnicima nakon recenzije. 
Obrazloženje | Nakon što student recenzira neki meni kao nagradu će dobiti poklon bodove. Na taj način _Studentaste_ potiče korisnike na interakciju.
Način provjere | Nakon što se recenzija potvrdi na saldo se trebaju dodati poklon bodovi.
Prioritet| 3
Izvor/Porijeklo | Korisnički zahtjevi

Identifikator | FZ-7
-| -|
Zahtjev | Sustav će omogućiti smanjivanje salda kupona pri plaćanju narudžbe. 
Obrazloženje | Student osvojene bodove pretvara u kupone. Nakon što napravi narudžbu i odluči se za korištenje kupona isti se skidaju sa ukupnog salda studenta.
Način provjere | Simulacija transakcija i praćenje salda kupona. 
Prioritet| 3
Izvor/Porijeklo | Korisnički zahtjevi

Identifikator | FZ-8
-| -|
Zahtjev | Sustav će omogućiti _a la carte_ narudžbe.
Obrazloženje | Kako bi se smanjilo čekanje tokom kritičnih perioda u studentskom restoranu nužno je omogućiti _a la carte_ narudžbe.
Način provjere | Test kreiranja i obrade _a la carte_ narudžbe.
Prioritet| 2
Izvor/Porijeklo | Korisnički zahtjevi

Skica zaslona zahtjeva se može vidjeti [ovdje](https://github.com/foivz/pi2024-zadace-pklaric22/blob/master/Documentation/A%20la%20carte%20narud%C5%BEba.png)

Identifikator | FZ-9
-| -|
Zahtjev | Sustav će omogućiti praćenje statusa narudžbe
Obrazloženje | Studentski dio aplikacije _Studentaste_ omogućit će praćenje statusa narudžbe. Moguća stanja narudžbe su: "Narudžba zadana", "U obradi", "Jelo pripremljeno", "Posluženo". 
Način provjere | Testirati mijenjaju li se stanja narudžbe u aplikaciji korektno
Prioritet| 2
Izvor/Porijeklo | Korisnički zahtjevi

Identifikator | FZ-10
-| -|
Zahtjev | Sustav će omogućiti bilježenje vremena promjene statusa narudžbe.
Obrazloženje | Sustav bilježi vrijeme promjene svakog statusa radi izvještavanja o brzini pripreme. To se može koristiti kao indikator da određena stavka iz ponude jela stvara gužvu te da se treba prilagoditi.
Način provjere | Provjera točnosti bilježenja vremena između promjena statusa narudžbi.
Prioritet| 4
Izvor/Porijeklo | Korisnički zahtjevi

Identifikator | FZ-11
-| -|
Zahtjev | Sustav će omogućiti evidentiranje narudžbe zaposlenicima.
Obrazloženje | U sustavu _Studentaste_ zaposlenicima će biti omogućeno evidentiranje narudžbi napravljenih na blaganji, ali tako da pri evidentiranju moraju zabilježiti kojem studentu pripada narudžba prema broju X-ice kako bi se studentu omogućilo recenziranje iste. Aplikacije će omogućiti samo upis narudžbe cijelog menija.
Način provjere | Simulirana evidencija testnog korisnika. 
Prioritet| 2
Izvor/Porijeklo | Korisnički zahtjevi

Identifikator | FZ-12
-| -|
Zahtjev | Sustav će omogućiti definiranje dnevnih menija zaposlenicima.
Obrazloženje | U sustavu _Studentaste_ zaposlenicima će biti omogućeno definiranje i promjena dnenvih menija. Svakog dana definirat će se tri menija gdje svaki mora sadržaavati: Juhu, Glavno jelo, Prilog i Desert.
Način provjere | Usporedba dnevnih menija na stranicama studentskog restorana i u aplikaciji _Studentaste_.
Prioritet| 1
Izvor/Porijeklo | Korisnički zahtjevi

## 3.1 Dinamika realizacije zahtjeva
U inicijalnoj verziji _Studentaste_ softverskog rješenja realizirani će biti funkcionalni zahtjevi s prioritetom 1 i 2, bez kojih sustav nema svrhu:
* FZ-1: Sustav će omogućiti prijavu korisnicima s važećim studentskim pravima koristeći X-icu ili JMBAG i lozinku.
* FZ-2: Sustav će omogućiti prikaz svih dostupnih recenzija jela za posljednja 24 sata.
* FZ-3: Sustav će omogućiti studentima recenziranje jela.
* FZ-8: Sustav će omogućiti _a la carte_ narudžbe.
* FZ-9: Sustav će omogućiti praćenje statusa narudžbe.
* FZ-11: Sustav će omogućiti evidentiranje narudžbe zaposlenicima.
* FZ-12: Sustav će omogućiti definiranje dnevnih menija zaposlenicima. 

U budućim verzijama _Studentaste_ softvera realizirat će se i ostali funkcionalni zahtjevi, zahtjevi s prioritetom 3 i 4:
* FZ-4: Sustav će omogućiti generiranje i slanje izvještaja voditelju menze o prosječnim ocjenama menija ispod prosjeka. 
* FZ-5: Sustav će omogućiti prikaz statistike najpopularnijih menija.
* FZ-6: Sustav će omogućiti dodijeljivanje poklon bodova korisnicima nakon recenzije. 
* FZ-7: Sustav će omogućiti smanjivanje salda kupona pri plaćanju narudžbe.
* FZ-10: Sustav će omogućiti bilježenje vremena promjene statusa narudžbe.



# 4. NEFUNKCIONALNI ZAHTJEVI
## 4.1 Izgled softvera
NFZ-1 - Sustav će biti dostupan i funkcionalan na različitim uređajima uključujući tablete, mobitele i desktop računala.
NFZ-2 - Sustav će pratiti formalan odnosno korporativan stil grafičkog sučelja za interakciju s korisnicima.

## 4.2 Upotrebljivost softvera
NFZ-3 - Sustav će omogućiti intuitivno korisničko sučelje.
NFZ-4 - Sustav će odgovarati na korisničke akcije unutar 2 sekunde osiguravajući fluidno iskustvo korištenja.
NFZ-5 - Sustav će prikazivati afirmacijske poruke nakon svake korisnikove akcije koja uključuje slanje podataka, potvrđujući uspješno izvršavanje akcije.

## 4.3 Performanse softvera
NFZ-6 - Sustav će biti dostupan u radnom vremenu studentskog restorana.

## 4.4 Izvođenje softvera i okruženje
NFZ-7 - Sustav će fluidno raditi na Android verzijama 8.0 ili novijim, IOS 14 ili novijim i Windows 10 ili novijim operacijskim sustavima.

## 4.5 Sigurnost i privatnost
NFZ-8 - Sustav će obradu podataka prvoditi u skladu s pravilima GDPR-a.

## 4.6 Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva

# 5. SKICE ZASLONA
## 5.1 Skica zaslona za Prijavu u sustav
![Prijava u sustav](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/3ddabb86-91e1-4be7-99ed-f4af57676544)

## 5.2 Skica zaslona Naslovna strana
![Naslovna strana](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/fdd5299b-85e8-49b4-ba03-688c8339e9e5)

## 5.3 Skica _A la carte narudžbe_
![A la carte narudžba](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/6c728672-45d4-4a9c-a389-8a0bf3a313d9)

## 5.4 Skica zaslona Moje recenzije
![Moje recenzije - povijest](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/d0f62e3e-841a-4f74-94d0-df577241f035)

## 5.5 Skica zaslona Moj profil
![Moj profil](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/eeeff7a4-cc88-4d29-b9ef-586f405cd9a1)

## 5.6 Skica zaslona Recenzija menija
![Recenzija menia](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/20226beb-5667-4a24-b1f9-d296f99021a6)



