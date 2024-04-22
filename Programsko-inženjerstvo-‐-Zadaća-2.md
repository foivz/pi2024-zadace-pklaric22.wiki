# Programsko inženjerstvo - Zadaća 2
# 2. Specifikacija dizajna programskog proizvoda "Sustav za praćenje narudžbi u studentskom restoranu"

Autor: Patrik Klarić

Kolegij: Programsko inženjerstvo

Akademska godina: 2023./2024.

Datum izrade: 21.04.2024.

# 2.1 Opis slučajeva korištenja
Dijagramom slučaja korištenja opisani su slučajevi korištenja funkcionalnosti sustava i njihov međusobni odnos bez ulaženja u specifične detalje implementacije. Sustav _Studentaste_ prikazan je kao središnji dio dijagrama.
<br/>
<br/>
![Recenziranje jela](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/3d67b78d-ed96-428c-82af-e46628f00412)

# 2.2 Specifikacija slučaja korištenja Dodavanje recenzije
## 2.2.1 Detaljna specifikacija Dodavanje recenzije

Naslov | Opis
-| -|
Naziv | Dodavanje recenzije
Kratki opis | Studenti mogu recenzirati jela koja su konzumirali, pružajući ocjene za okus i količinu, uz mogućnost dodavanja komentara, kako bi unaprijedili kvalitetu usluge studentskog restorana. 
Sudionici | Student - glavni sudionik koji inicira slučaj korištenja. <br/> Sustav - odgovara na akciju studenta i pruža mehanizam za recenziju.
Okidači| Student bira opciju za dodavanje recenzije unutar aplikacije nakon što je konzumirao jelo.
Preduvjet | Student mora biti autentificiran i mora postojati narudžba povezana s njegovim korisničkim računom koja nije starija od 24 sata. <br/> Student nije prethodno recenzirao tu specifičnu narudžbu.
Stanje sustava nakon uspješnog izvršenja | Recenzija je dodana u sustav. <br/> Ako je primjenjivo, studentu se dodjeljuju bodovi za recenziju.
Iznimke | Ako narudžba ne postoji ili je starija od 24 sata. <br/> Ako je student već dao recenziju za tu narudžbu.
Stanje sustava nakon pojave iznimke | Sustav ne dopušta unos recenzije i prikazuje odgovarajuću poruku o grešci.
Standardni proces | 1. Student odabire opciju za dodavanje recenzije unutar aplikacije. <br/> 2. Sustav provjerava da li postoji valjana narudžba. <br/> 3. Student unosi ocjenu za okus i količinu. <br/> 4. Student opcionalno dodaje tekstualni komentar. <br/> 5. Student potvrđuje i šalje recenziju. <br/> 6. Sustav pohranjuje recenziju i ažurira podatke. <br/> 7. Sustav dodjeljuje bodove studentu, ako je primjenjivo.
Alternativni procesi | **Ako narudžba ne postoji ili je starija od 24 sata:** Student dobiva poruku o grešci i povratak na prethodni korak bez mogućnosti dodavanja recenzije. <br/> **Ako je student već recenzirao narudžbu:** Sustav prikazuje poruku da je recenzija već dana i ne dozvoljava daljnje akcije.

## 2.2.2 Skice ekrana uključenih u Unos rezervacije
<br/>
<br/>
![Prijava u sustav](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/179ef64b-7efc-4a9c-8f11-21ff48e98b26)
<br/>
<br/>
![Recenzija menia](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/6d784000-bb32-4eec-91c2-84be9fb65b83)
<br>
<br>
![Moje recenzije - povijest](https://github.com/foivz/pi2024-zadace-pklaric22/assets/162930139/7e269a5f-72f2-41e1-8500-230057ee45c5)
<br>
<br>
