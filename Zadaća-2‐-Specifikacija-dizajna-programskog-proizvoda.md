# Specifikacija dizajna programskog proizvoda TransitX
# 2.1. Opis slučajeva korištenja 
Slučajevi korištenja i njihov međusobni odnos prikazani su dijagramom slučajeva korištenja (Use case dijagramom).
Središnji dio dolje priloženog dijagrama je sam sustav, TransitX koji je u interakciji s dvije vrste korisnika: zaposlenik poduzeća te putnik. Zaposlenici se koriste sustavom kako bi olakšali pregled i evidenciju svih podataka poduzeća te dobili uvid u izvješća o poslovanju, dok se putnici koriste sustavom kako bi na jednom mjestu i olakšano mogli saznati sve informacije o voznim linijama, redovima, kašnjenjima, te kako bi imali uvid u najefikasnije rute za njihove potrebe. 
Kao podloga za izradu dolje priloženog dijagrama slučajeva korištenja koristit će se svi funkcionalni zahtjevi iz
dokumenta _Analiza i specifikacija zahtjeva_ :
1. FZ-1 Sustav će omogućiti prijavu zaposlenika
2. FZ-2 Sustav će omogućiti evidenciju vozila
3. FZ-3 Sustav će omogućiti evidentiranje autobusnih stanica
4. FZ-4 Sustav će omogućiti evidentiranje voznih linija
5. FZ-5 Sustav će omogućiti evidentiranje voznih redova
6. FZ-6 Sustav će omogućiti uvid u broj kupljenih karata
7. FZ-7 Sustav će omogućiti pregled voznih redova za svaku od voznih linija
8. FZ-8 Sustav će omogućiti generiranje mjesečnog statičkog izvješća
9. FZ-9 Sustav će omogućiti lokaciju vozila na razini stanice
10. FZ-10 Sustav će putnicima omogućiti ostavljanje komentara


<img width="901" alt="Opis slučajeva korištenja " src="https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/9fd7c25c-1036-40eb-8c0c-8429b6eac0bb">

# 2.2. Specifikacija slučaja korištenja _Evidentiranje vozila_ 
## 2.2.1. Detaljna specifikacija _Evidentiranje vozila_
|**Naziv**| **Opis** |
| :--- | :--- |
|**Naziv**| Evidentiranje vozila u sustav (FZ02) |
|**Kratki opis** | Zaposlenici mogu unijeti svako vozilo koje se nalazi u voznom parku poduzeća. Ukoliko poduzeće nabavi novo vozilo, važno je imati mogućnost evidencije svakog takvog vozila.  |
|**Sudionici**| Zaposlenici poduzeća _Gradski prijevoz Varaždin_|
|**Okidači**| Zaposlenik odabire opciju evidencije vozila na početnom izborniku |
|**Preduvjet**| Zaposlenik je prijavljen u sustav sa svojim odgovarajućim korisničkim imenom i lozinkom |
|**Stanje sustava nakon uspješnog izvršavanja:**| Vozilo čije su informacije evidentirane uspješno je spremljeno u sustav |
|**Iznimke**| Iznimka 1: Unesen je kapacitet vozila manji od 30 ili veći od 50; Iznimka 2: Unesen je datum posljednjeg servisa stariji od 6 mjeseci |
|**Stanje sustava nakon iznimke**| Sustav u slučaju unosa pogrešnog kapaciteta vozila (manjeg od 30 ili većeg od 50) obavještava korisnika o greški te ga moli da ponovno unese ispravan podatak. Sustav u slučaju unosa pogrešnog datuma posljednjeg servisa vozila (stariji od 6 mjeseci). |
|**Standardni proces**| 1. Zaposlenik se prijavljuje u sustav svojim ispravnim podacima za prijavu. <br> 2. Zaposlenik unosi broj vozila. <br> 3. Zaposlenik unosi registraciju vozila. <br> 4. Zaposlenik unosi kapacitet vozila. <br> 5. Zaposlenik unosi datum posljednjeg servisa vozila. <br> 6. Zaposlenik sprema podatke. |
|**Alternativni procesi**| 1. Koraci 1-6 isti kao i standardni proces. <br> 7. Nije moguće spremiti vozilo jer je unesen pogrešan kapacitet vozila. <br> 8. Nije moguće spremiti vozilo jer je unesen pogrešan datum posljednjeg servisa vozila.  |

## 2.2.2. Skice ekrana uključenih u _Evidentiranje vozila_ 

![Početni izbornik 2](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/ecd42fe3-d2ff-4ce8-ae21-9a31fefaadb1)   ![Prijava](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/9386b690-8b86-4014-bd35-2b0c6a7e1aa2)  ![Prijavljeni korisnik](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/00291dd7-8846-4b37-b01e-1d409011ba65)  ![Evidencija vozila](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/25642429-2d6d-4e66-bfa6-d49521eb953f)

## 2.2.3. Dijagram slijeda _Evidentiranje vozila_ 

Dijagram slijeda za aktivnost _Evidentiranje vozila_ sastoji se od pet objekta. Objekti su Zaposlenik, Sustav, Repozitorij TransitX, Vozilo i Baza podataka. Evidencija vozila započinje odabirom opcije "Evidentiraj vozilo" iz početnog izbornika. Sustav to registrira te povratno šalje obrazac za unos podataka o vozilu. Zaposlenik zatim unosi sve potrebne podatke o vozilu. Nakon što korisnik unese sve podatke i klikne na gumb "Spremi", sustav šalje zahtjev za evidenciju u Repozitorij Transitx-a. Repozitorij zatim uspostavlja vezu s bazom podataka, nakon čega se inicira čitač. Uspostavljena je veza između Repozitorija i Vozila i veza se zatvara. Sustav provjerava ispravnost podataka te javlja povratnu informaciju u obliku bool-a. Na kraju sustav omogućava spremanje podataka. 

<img width="1116" alt="Dijagram slijeda za evidenciju vozila" src="https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/5dcb9b17-4fde-4889-b0fd-cd0713be9be0">

## 2.2.4. Dijagram aktivnosti _Evidencija vozila_ 
Dijagram aktivnosti za evidenciju vozila prikazuje aktivnosti koje su potrebne od samog početka do
kraja interakcije korisnika sa sustavom. Korisniku se otvara glavni izbornik iz kojeg odabire opciju evidencije novog vozila. Zatim mu se otvara ekran za unos novog vozila gdje redom upisuje sve tražene podatke. Najprije unosi broj vozila, zatim registracijsku oznaku, pa kapacitet vozila, te na kraju datum posljednjeg servisa vozila. Nakon ispune svih podataka, korisnik klikom na gumb "Spremi" ažurira podatke u bazu. Ukoliko podaci zbog pogrešnog unosa ( kapacitet vozila manji od 30 ili veći od 50 ili datum posljedenjeg servisa stariji od 6 mjeseci) ne mogu biti uneseni, sustav obavještava korisnika o greški te ga moli da ih ponovno unese ispravno. 


<img width="1197" alt="Dijagram akcija za evidentiranje vozila" src="https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/28fdc5b7-d487-4b05-afbe-f12af9690f93">

## 2.2.5. Dijagram klasa _Evidencija vozila_ 


# 2.3. Specifikacija slučaja korištenja _Generiranje izvješća o broju kupljenih karata i kašnjenja_
## 2.3.1. Detaljna specifikacija slučaja korištenja _Gener|**Naziv**| **Opis** |
| :--- | :--- |
|**Naziv**| Generiranje izvješća o broju kupljenih karata i kašnjenja (FZ08) |
|**Kratki opis** | Zaposlenici mogu unijeti svako vozilo koje se nalazi u voznom parku poduzeća. Ukoliko poduzeće nabavi novo vozilo, važno je imati mogućnost evidencije svakog takvog vozila.  |
|**Sudionici**| Zaposlenici poduzeća _Gradski prijevoz Varaždin_|
|**Okidači**| Zaposlenik odabire opciju  |
|**Preduvjet**| Zaposlenik je prijavljen u sustav sa svojim odgovarajućim korisničkim imenom i lozinkom |
|**Stanje sustava nakon uspješnog izvršavanja:**| Vozilo čije su informacije evidentirane uspješno je spremljeno u sustav |
|**Iznimke**| Iznimka 1: Unesen je kapacitet vozila manji od 30 ili veći od 50; Iznimka 2: Unesen je datum posljednjeg servisa stariji od 6 mjeseci |
|**Stanje sustava nakon iznimke**| Sustav u slučaju unosa pogrešnog kapaciteta vozila (manjeg od 30 ili većeg od 50) obavještava korisnika o greški te ga moli da ponovno unese ispravan podatak. Sustav u slučaju unosa pogrešnog datuma posljednjeg servisa vozila (stariji od 6 mjeseci). |
|**Standardni proces**| 1. Zaposlenik se prijavljuje u sustav svojim ispravnim podacima za prijavu. <br> 2. Zaposlenik unosi broj vozila. <br> 3. Zaposlenik unosi registraciju vozila. <br> 4. Zaposlenik unosi kapacitet vozila. <br> 5. Zaposlenik unosi datum posljednjeg servisa vozila. <br> 6. Zaposlenik sprema podatke. |
|**Alternativni procesi**| 1. Koraci 1-6 isti kao i standardni proces. <br> 7. Nije moguće spremiti vozilo jer je unesen pogrešan kapacitet vozila. <br> 8. Nije moguće spremiti vozilo jer je unesen pogrešan datum posljednjeg servisa vozila.  |
iranje izvješća o broju kupljenih karata i kašnjenja_










