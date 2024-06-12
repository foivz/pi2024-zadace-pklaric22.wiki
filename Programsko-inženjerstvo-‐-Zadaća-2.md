# Programsko inženjerstvo - Zadaća 2
# 2. Specifikacija dizajna programskog proizvoda "Sustav za praćenje narudžbi u studentskom restoranu"

Autor: Patrik Klarić

Kolegij: Programsko inženjerstvo

Akademska godina: 2023./2024.

Datum izrade: 21.04.2024.

# 2.1 Opis slučajeva korištenja
Dijagramom slučaja korištenja opisani su slučajevi korištenja funkcionalnosti sustava i njihov međusobni odnos bez ulaženja u specifične detalje implementacije. U nastavku će se detaljno razraditi dva slučaja korištenja sustava _Studentaste_. 


Prvi slučaj korištenja koji će se detaljno obraditi jest Recenziranje jela. Njegova glavna ideja je pružanje mogućnosti studentima da ostave svoju povratnu informaciju i ocijene jelo koje su netom konzumirali. 


Drugi slučaj korištenja koji će se detaljno obraditi jest Generiranje izvještaja o menijima s prosječnim ocjenama ispod prosjeka. Ovaj slučaj korištenja omogućavati će generiranje i slanje izvještaja voditelju menze o prosječnim ocjenama menija ispod prosjeka što omogućuje brzu reakciju i prilagodbu ponude menija. Ukoliko neki meni konstantno dobiva loše recenzije bit će izmijenjen ili uklonjen.

<br/>
<br/>

![DIJAGRAM SLUČAJEVA KORIŠTENJA - Studentaste](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/55a119c0-a4f1-47e6-9b5c-bdafee096106)

# 2.2 Specifikacija slučaja korištenja _Recenziranje jela_
## 2.2.1 Detaljna specifikacija _Recenziranje jela_

Naslov | Opis
-| -|
Naziv | Slučaj korištenja: "Recenziranje jela"
Kratki opis | Studenti mogu recenzirati jela koja su konzumirali, pružajući ocjene za okus i količinu, uz mogućnost dodavanja komentara kako bi unaprijedili kvalitetu usluge studentskog restorana.
Sudionici | Student – glavni sudionik koji inicira slučaj korištenja
Okidači| Student bira opciju za dodavanje recenzije unutar aplikacije nakon što je konzumirao jelo.
Preduvjet | Student mora biti autentificiran i mora postojati narudžba povezana s njegovim korisničkim računom koja nije starija od 24 sata. <br/> Student nije prethodno recenzirao tu specifičnu narudžbu.
Stanje sustava nakon uspješnog izvršenja | Recenzija je dodana u sustav. <br/> Ako je primjenjivo, studentu se dodjeljuju bodovi za recenziju.
Iznimke | Ako narudžba ne postoji ili je starija od 24 sata. <br/> Ako je student već recenzirao to jelo
Stanje sustava nakon pojave iznimke | Sustav ne dopušta unos recenzije, prikazuje odgovarajuću poruku o grešci te vraća studenta na prethodni korak.
Standardni proces | 1. Student pristupa Povijesti svojih narudžbi. <br/> 2. Sustav prikazuje popis naručenih jela. <br/> 3. Studnet bira jelo koje želi recenzirati. <br/> 4. Sustav provjerava jeli to jelo naručeno u zadnjih 24 sata. <br/> 5. Ako je naručeno u zadnjih 24 sata, sustav prikazuje formu za unos ocjene i komentara. <br/> 6. Student unosi ocjenu za okus i količinu. <br/> 7. Student opcionalno dodaje tekstualni komentar. <br/> 8. Student potvrđuje unos recenzije <br/> 9. Sustav provjerava postoji li već recenzija za to jelo <br/> 10. Ako ne postoji, sustav pohranjuje recenziju u bazu podataka <br/> 11. Sustav prikazuje poruku o uspješnom unosu recenzije <br/> 12. Sustav dodjeljuje poklon bodove studentu.
Alternativni procesi | **A** <br/> (1-2) Student slijedi standardni proces. <br/> (3) Student odabire jelo koje nije naručeno u prethodnih 24 sata <br/> (4) Sustav prikazuje pogrešku sugerirajući studentu da odabere drugo jelo <br/> <br/> **B** <br/> (1-7) Student prati standardni proces <br/> (8) Student pokušava recenzirati jelo koje je već recenzirao <br/> (9) Sustav prikazuje pogrešku s porukom da je jelo već recenzirano.

## 2.2.2 Skice ekrana uključenih u _Recenziranje jela_

![Recenziranje jela - Login](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/1e936c0d-de5f-4f49-a6a7-f646180e3d39)
![Recenziranje jela - Glavni izbornik](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/63a1ccfc-7fa4-495d-83e8-ffcee2751a74)
![Recenziranje jela - Povijest narudžbi](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/4205c8c7-27b2-4e6a-8e98-0e52a5ad6d04)
![Recenziranje jela - Recenzija narudžbe](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/0cfe3ea5-e789-48fb-abc6-740bda54ec43)
![Recenziranje jela - Uspješna recenzija](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/c5b537e3-11a5-40c1-8cc4-f03d6bf6ef97)
![Recenziranje jela - Već recenzirano](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/d3880a44-02fa-4df2-8f04-a83e974a3731)
![Recenziranje jela - Sve recenzije](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/5cd80361-c8c3-4da9-bd61-a349e96a0d9f)


## 2.2.3 Dijagram slijeda _Recenziranje jela_

Student pregledava povijest svojih narudžbi u _Studentaste_ sustavu (koje sustav dohvaća iz baze podataka) te zatim odabire jelo koje želi recenzirati. Sustav preko repozitorija recenzija i sloja za pristup bazi podataka provjerava mogućnost recenziranja i prikazuje opciju recenziranja ukoliko jelo nije već ocijenjeno. Student unosi ocjenu za okus i količinu, a može opcionalno dodati i komentar. Nakon što student potvrdi recenziju, sustav obrađuje unos, pohranjuje recenziju u bazu podataka te ažurira dodatne bodove studenta za sudjelovanje u recenziranju.

![Dijagram slijeda - Recenziranje jela ](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/8b643a56-a9b5-4d8c-948e-ecf60d8bf238)

## 2.2.4 Dijagram aktivnosti _Recenziranje jela_
![Dijagram aktivnosti - Recenziranje jela](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/5d572627-2df1-428a-b3c2-fcdc5bc0a519)
!Slika je slabo vidljiva. Klikom na  desni klik-> Otvori u novom prozoru slika je čitljiva!

## 2.2.5 Dijagram klasa _Recenziranje jela_
Klasa Student ima atribute studentId, ime, email i korisnickoIme, koji identificiraju studenta i omogućuju njegovo prijavljivanje u sustav. Klasa također ima metode prijaviSe i odjaviSe, kao i metodu ostaviRecenziju koja omogućuje studentu da ostavi recenziju jela specificirajući jelo_id, ocjena_okusa, ocjena_kolicine i opcionalni komentar.


Klasa Narudžba sadrži atribute narudzbaId, datumVrijeme, listaJela i studentId, koji omogućuju praćenje narudžbi koje su studenti napravili. Metoda getNarudzbeStudenata vraća listu narudžbi za određene studente.


Klasa Recenzija uključuje atribute recenzijaId, ocjenaOkusa, ocjenaKolicine i komentar, koji omogućuju detaljno ocjenjivanje jela. Metode kreirajRecenziju, validirajRecenziju, dodajRecenziju, prikaziGresku i prikaziUspjesnuPoruku koriste se za kreiranje i validaciju recenzija te za prikazivanje odgovarajućih poruka korisniku.


Klasa Jelo ima atribute jeloId, naziv i opis, koji opisuju jelo dostupno za recenziju. Metoda getJeloInfo vraća informacije o jelu.
>br/>
![Recenziranje jela - dijagram klasa](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/b9a8e728-5a49-469b-897f-adec7fec27e7)


# 2.3 Specifikacija slučaja korištenja _Generiranje izvještaja o menijima s prosječnim ocjenama ispod prosjeka_
## 2.3.1 Detaljna specifikacija slučaja korištenja _Generiranje izvještaja o menijima s prosječnim ocjenama ispod prosjeka_
Naslov | Opis
-| -|
Naziv | Slučaj korištenja: „Generiranje izvještaja o menijima s prosječnim ocjenama ispod prosjeka“
Kratki opis | Sustav generira izvještaje o prosječnim ocjenama menija ispod predefiniranog prosjeka kako bi omogućio voditelju menze praćenje kvalitete poslužene hrane i identifikaciju menija s ocjenama ispod zadovoljavajućeg praga. 
Sudionici | Voditelj menze – prima izvještaj i koristi ga za donošenje odluka
Okidači| Postizanje prosječne ocjene nekog menija koja je ispod predefiniranog općeg praga prosječne ocjene svih menija
Preduvjet | Recenzije za meni moraju biti dostupne u sustavu. <br/> Dostignut je minimalan broj recenzija za statističku obradu.
Stanje sustava nakon uspješnog izvršenja | Izvještaj s prosječnim ocjenama je generiran i poslan voditelju menze.
Iznimke | Nedovoljan broj recenzija za pouzdanu statističku analizu. <br/> Tehnički problemi ili greške u sustavu tijekom generiranja izvještaja.
Stanje sustava nakon pojave iznimke |Izvještaj nije generiran ili poslan. <br/> Sustav prikazuje odgovarajuću poruku o grešci ili obavijest voditelju o nedostatku podataka.
Standardni proces | 1. Sustav na temelju unaprijed definiranog vremenskog rasporeda i unaprijed definiranog praga prosječne ocjene pokreće generiranje izvještaja  <br/> 2. Provodi se obrada i analiza recenzija menija unutar definiranog vremenskog perioda. <br/> 3. 3.	Izračunavaju se prosječne ocjene za svaki meni <br/> 4. Sustav identificira menije s prosječnim ocjenama ispod praga i priprema podatke za izvještaj. <br/> 5. Sustav generira izvještaj i šalje ga voditelju menze putem e-maila ili unutar aplikacije. <br/> 6. Ažurira se dashboard za praćenje kvalitete menija s novim podacima iz izvještaja 
Alternativni procesi | U slučaju tehničkih problema, sustav pokušava ponoviti proces nakon određenog vremena. <br/> Ako postoji nedovoljan broj recenzija, sustav obavještava voditelja da izvještaj ne može biti generiran i predlaže sljedeće korake (npr. čekanje na više recenzija ili pregled dostupnih podataka).

## 2.3.2 Skice ekrana uključenih u slučaj korištenja _Generiranje izvještaja o menijima s prosječnim ocjenama ispod prosjeka_

![Generiranje izvještaja - Login](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/4911e235-db3a-46f0-b0e1-8d93d658f3fe)
![Izvještaj voditelju smjene](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/fbe2b38a-4f48-410b-b865-9028d26b983b)

## 2.3.3 Dijagram slijeda za slučaj korištenja _Generiranje izvještaja o menijima s prosječnim ocjenama ispod prosjeka_
Voditelj menze inicira proces generiranja izvještaja putem sustava koji automatski pokreće provjeru recenzija za prethodni period. Sustav dohvaća recenzije iz baze podataka kroz sloj za pristup bazi podataka. Nakon što dobije podatke o recenzijama, sustav broji recenzije.

U slučaju da je broj recenzija manji od zadanog praga, sustav obavještava voditelja menze i predlaže korake za rješavanje problema. Ako je broj recenzija dovoljan, sustav obrađuje te zatim filtrira menije s ocjenama ispod praga i šalje filtrirane podatke.

Nakon obrade, sustav generira izvještaj. Generirani izvještaj šalje se voditelju menze putem e-maila. Cijeli proces omogućava voditelju menze da dobije pregled recenzija i poduzme potrebne akcije za poboljšanje kvalitete usluge u menzi.


![Dijagram slijeda - Generiranje izvještaja](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/ef4ddaf0-bafe-4e63-8fed-ab8943a238a6)

## 2.3.4 Dijagram aktivnosti za slučaj korištenja _Generiranje izvještaja o menijima s prosječnim ocjenama ispod prosjeka_
![Dijagram aktivnosti - Generiranje izvještaja](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/1041e073-6b48-489d-a08c-d7a8ee14f364)

## 2.3.5 Dijagram klasa za slučaj korištenja _Generiranje izvještaja o menijima s prosječnim ocjenama ispod prosjekaa_
Klasa Recenzija ima atribute recenzijaId, ocjenaOkusa, ocjenaKolicine, komentar, datumVrijeme i jeloId koji identificiraju recenziju i povezuju je s određenim jelom. Metoda dohvatiOcjenu vraća prosječnu ocjenu recenzije.

Klasa Jelo uključuje atribute jeloId, naziv, opis i recenzije, što omogućuje pohranjivanje informacija o jelu i povezanih recenzija. Metode dohvatiProsjecnuOcjenu, ispodPraga i dohvatiRecenzije koriste se za dohvat prosječne ocjene, provjeru je li ocjena ispod zadanog praga i dohvaćanje povezanih recenzija.

Klasa UpraviteljRecenzija ima atribute minRecenzija i pragProsjeka, koji definiraju minimalni broj recenzija i prag za prosjek ocjena. Metode provjeriDostupnostRecenzija, dohvatiRecenzije, izračunajProsjek i generirajIzvještaj koriste se za provjeru dostupnosti recenzija, dohvaćanje svih recenzija, izračunavanje prosjeka ocjena i generiranje izvještaja.

Klasa Izvještaj uključuje atribute datumKreiranja, naslov, jeloSNajmanjomOcjenomNaziv, jeloSNajmanjomOcjenomId, najnizaOcjena i najvisaOcjena, što omogućuje pohranjivanje informacija o izvještaju. Metode dohvatiSadržaj i pošaljiIzvještaj koriste se za dohvaćanje sadržaja izvještaja i slanje izvještaja primatelju.

Upravitelj recenzija koristi sve ove klase kako bi prikupljao i obrađivao recenzije, izračunavao prosječne ocjene jela i generirao izvještaje koji pomažu u upravljanju kvalitetom hrane u menzi. Izvještaji se generiraju i šalju voditelju menze kako bi se mogli poduzeti odgovarajući koraci za poboljšanje usluge.


![Dijagram klasa - Generiranje izvještaja](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/1df393f4-048f-423b-95c0-7691146a1aa6)


# 2.4 Kompletan dijagram klasa


![Kompletan DK](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/379ef219-8ee5-4dfb-9310-19b42b665042)


# 2.5 Kompletan model podataka

![ERA](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/f6d42f14-e63a-4923-92a0-47c120070957)
