# Programsko inženjerstvo - Zadaća 2
# 2. Specifikacija dizajna programskog proizvoda "Sustav za praćenje narudžbi u studentskom restoranu"

Autor: Patrik Klarić

Kolegij: Programsko inženjerstvo

Akademska godina: 2023./2024.

Datum izrade: 21.04.2024.

# 2.1 Opis slučajeva korištenja
Dijagramom slučaja korištenja opisani su slučajevi korištenja funkcionalnosti sustava i njihov međusobni odnos bez ulaženja u specifične detalje implementacije. Sustav _Studentaste_ prikazan je kao središnji dio dijagrama.

Naslov | Opis
-| -|
Naziv | Dodavanje recenzije
Kratki opis |Studenti mogu recenzirati jela koja su konzumirali, pružajući ocjene za okus i količinu, uz mogućnost dodavanja komentara, kako bi unaprijedili kvalitetu usluge studentskog restorana. 
Sudionici | *Student - glavni sudionik koji inicira slučaj korištenja.
*Sustav - odgovara na akciju studenta i pruža mehanizam za recenziju.
Okidači| Student bira opciju za dodavanje recenzije unutar aplikacije nakon što je konzumirao jelo.
Preduvjet | *Student mora biti autentificiran i mora postojati narudžba povezana s njegovim korisničkim računom koja nije starija od 24 sata.
*Student nije prethodno recenzirao tu specifičnu narudžbu.
