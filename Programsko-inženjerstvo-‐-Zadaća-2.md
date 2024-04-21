# Programsko inženjerstvo - Zadaća 2
# 2. Specifikacija dizajna programskog proizvoda "Sustav za praćenje narudžbi u studentskom restoranu"

Autor: Patrik Klarić

Kolegij: Programsko inženjerstvo

Akademska godina: 2023./2024.

Datum izrade: 21.04.2024.

# 2.1 Opis slučajeva korištenja
Dijagramom slučaja korištenja opisani su slučajevi korištenja funkcionalnosti sustava i njihov međusobni odnos bez ulaženja u specifične detalje implementacije. Sustav _Studentaste_ prikazan je kao središnji dio dijagrama.

Dodavanje recenzije

Kratki opis
Studenti mogu recenzirati jela koja su konzumirali, pružajući ocjene za okus i količinu, uz mogućnost dodavanja komentara, kako bi unaprijedili kvalitetu usluge studentskog restorana.

Sudionici
Student - glavni sudionik koji inicira slučaj korištenja.
Sustav - odgovara na akciju studenta i pruža mehanizam za recenziju.
Okidač
Student bira opciju za dodavanje recenzije unutar aplikacije nakon što je konzumirao jelo.

Preduvjet za uspješno izvršenje
Student mora biti autentificiran i mora postojati narudžba povezana s njegovim korisničkim računom koja nije starija od 24 sata.
Student nije prethodno recenzirao tu specifičnu narudžbu.
Stanje sustava nakon uspješnog izvršenja
Recenzija je dodana u sustav.
Ako je primjenjivo, studentu se dodjeljuju bodovi za recenziju.
Iznimke
Ako narudžba ne postoji ili je starija od 24 sata.
Ako je student već dao recenziju za tu narudžbu.
Stanje sustava nakon pojave iznimke
Sustav ne dopušta unos recenzije i prikazuje odgovarajuću poruku o grešci.
Standardni proces
Student odabire opciju za dodavanje recenzije unutar aplikacije.
Sustav provjerava da li postoji valjana narudžba.
Student unosi ocjenu za okus i količinu.
Student opcionalno dodaje tekstualni komentar.
Student potvrđuje i šalje recenziju.
Sustav pohranjuje recenziju i ažurira podatke.
Sustav dodjeljuje bodove studentu, ako je primjenjivo.
Alternativni procesi
Ako narudžba ne postoji ili je starija od 24 sata: Student dobiva poruku o grešci i povratak na prethodni korak bez mogućnosti dodavanja recenzije.
Ako je student već recenzirao narudžbu: Sustav prikazuje poruku da je recenzija već dana i ne dozvoljava daljnje akcije.