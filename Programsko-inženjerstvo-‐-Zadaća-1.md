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
