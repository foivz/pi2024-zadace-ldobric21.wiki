# Specifikacija dizajna programskog proizvoda TransitX
# 2.1. Opis slučajeva korištenja 
Slučajevi korištenja i njihov međusobni odnos prikazani su dijagramom slučajeva korištenja (Use case dijagramom).
Središnji dio dolje priloženog dijagrama je sam sustav, TransitX koji je u interakciji s dvije vrste korisnika: zaposlenik poduzeća te putnik. Zaposlenici se koriste sustavom kako bi olakšali pregled i evidenciju svih podataka poduzeća te dobili uvid u izvješća o poslovanju, dok se putnici koriste sustavom kako bi na jednom mjestu i olakšano mogli saznati sve informacije o voznim linijama, redovima, kašnjenjima, te kako bi imali uvid u najefikasnije rute za njihove potrebe. 
Kao podloga za izradu dolje priloženog dijagrama slučajeva korištenja koristit će se svi funkcionalni zahtjevi iz dokumenta _Analiza i specifikacija zahtjeva_ :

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

![Početni izbornik 2](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/5ccdd17f-3657-40a0-9989-852f36b2112c) ![Zaslon1](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/fb37305d-3926-4393-8848-54f1960b3cc6) ![Frame 2](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/93a1fee3-24e8-4fac-8ade-08f4fdebcb49) !
![Zaslon 2](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/0304eef1-5fd4-4ce9-a92b-7d9d364dd475)

## 2.2.3. Dijagram slijeda _Evidentiranje vozila_ 

Dijagram slijeda za aktivnost _Evidentiranje vozila_ sastoji se od pet objekta. Objekti su Zaposlenik, Sustav, Repozitorij TransitX, Vozilo i Baza podataka. Evidencija vozila započinje odabirom opcije "Evidentiraj vozilo" iz početnog izbornika. Sustav to registrira te povratno šalje obrazac za unos podataka o vozilu. Zaposlenik zatim unosi sve potrebne podatke o vozilu. Nakon što korisnik unese sve podatke i klikne na gumb "Spremi", sustav šalje zahtjev za evidenciju u Repozitorij Transitx-a. Repozitorij zatim uspostavlja vezu s bazom podataka, nakon čega se inicira čitač. Uspostavljena je veza između Repozitorija i Vozila i veza se zatvara. Sustav provjerava ispravnost podataka te javlja povratnu informaciju u obliku bool-a. Na kraju sustav omogućava spremanje podataka. 

<img width="1116" alt="Dijagram slijeda za evidenciju vozila" src="https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/5dcb9b17-4fde-4889-b0fd-cd0713be9be0">

## 2.2.4. Dijagram aktivnosti _Evidencija vozila_ 

Dijagram aktivnosti za evidenciju vozila prikazuje aktivnosti koje su potrebne od samog početka do
kraja interakcije korisnika sa sustavom. Korisniku se otvara glavni izbornik iz kojeg odabire opciju evidencije novog vozila. Zatim mu se otvara ekran za unos novog vozila gdje redom upisuje sve tražene podatke. Najprije unosi broj vozila, zatim registracijsku oznaku, pa kapacitet vozila, te na kraju datum posljednjeg servisa vozila. Nakon ispune svih podataka, korisnik klikom na gumb "Spremi" ažurira podatke u bazu. Ukoliko podaci zbog pogrešnog unosa ( kapacitet vozila manji od 30 ili veći od 50 ili datum posljedenjeg servisa stariji od 6 mjeseci) ne mogu biti uneseni, sustav obavještava korisnika o greški te ga moli da ih ponovno unese ispravno. 


<img width="1197" alt="Dijagram akcija za evidentiranje vozila" src="https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/28fdc5b7-d487-4b05-afbe-f12af9690f93">

## 2.2.5. Dijagram klasa _Evidencija vozila_ 

Unutar dolje priloženog dijagrama klasa nalaze se 3 klase: Zaposlenik, Vozilo i Evidencija Vozila. Klasa zaposlenik ima 3 atributa i povezana je s klasom Evidencija vozila vezom agregacije. Klasa Evidencija vozila ima 3 atributa i spojena je vezom kompozicije klasom Vozilo, koja sadrži ukupno 4 atributa. 

<img width="789" alt="Dijagram klasa za vozila" src="https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/e6285218-147d-48fb-ab0c-e4712118a62c">



# 2.3. Specifikacija slučaja korištenja _Generiranje izvješća o broju kupljenih karata_
## 2.3.1. Detaljna specifikacija slučaja korištenja _Generiranje izvješća o broju kupljenih karata_

|**Naziv**| **Opis** |
| :--- | :--- |
|**Naziv**| Generiranje izvješća o broju kupljenih karata (FZ08) |
|**Kratki opis** | Zaposlenici za potrebe sastanaka koriste izvješća koja im koriste za analizu i optimizaciju poslovanja poduzeća. Moguće je generirati izvješća na tjednoj i mjesečnoj razini. Izvješća prikazuju informacije o broju kupljenih karata u odabranom periodu za svaku od odabranih voznih linija.   |
|**Sudionici**| Zaposlenici poduzeća _Gradski prijevoz Varaždin_|
|**Okidači**| Zaposlenik odabire opciju Izvještaj u izborniku prijavljenog zaposlenika.  |
|**Preduvjet**| Zaposlenik je prijavljen u sustav sa svojim odgovarajućim korisničkim imenom i lozinkom |
|**Stanje sustava nakon uspješnog izvršavanja:**| Generiran je izvještaj za linije koje su odabrane za vremenski period koji je odabran. |
|**Iznimke**| Nije odabrana ni jedna vozna linija, ili je odabrana vozna linija koja više ne postoji. |
|**Stanje sustava nakon iznimke**| Sustav u slučaju odabira vremenskog perioda, ali nepostojeće ili nijedne vozne linije neće generirati izvješće. |
|**Standardni proces**| 1. Zaposlenik se prijavljuje u sustav svojim ispravnim podacima za prijavu. <br> 2. Zaposlenik odabire voznu liniju ili njih više za koje želi dobiti izvješće. <br> 3. Zaposlenik odabire vremenski period za koji želi generirati izvješće. <br> 4. Zaposleniku se prikazuje izvješće. <br> 5. Zaposlenik odabire želi li izvješće ispisati ili spremiti u obliku .pdf dokumenta. |
|**Alternativni procesi**| 1. Koraci 1.5. isti kao i standardni proces. <br> 6. Nije moguće generirati izvješće jer nije izabrana niti jedna vozna linija. <br> 7. Nije moguće generirati izvješće jer je izabrana nepostojeća vozna linija. |

## 2.3.2. Skice ekrana uključenih u _Generiranje izvješća o broju kupljenih karata i kašnjenja_

![Početni izbornik 2](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/1369f689-15ac-456c-b578-3116851fe5ac)  ![Zaslon1](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/c831e281-abbf-479a-8ce7-0393a26aa099)  ![Frame 2](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/7323fdb8-28bf-4ac5-84a8-cf19fd9e6b4f)
![Zaslon 6](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/463065ff-ffb0-43df-9448-2419def22b9a) ![Izvješće](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/d71a7a87-aff7-44a1-aa24-620b9003d91f)


## 2.3.3. Dijagram slijeda _Generiranje izvješća o broju kupljenih karata_

Aktivnost  započinje pritiskom na gumb "Izvješće" na glavnom izborniku. Otvara se obrazac gdje se  korisniku nudi opcija odabira linija za koje želi generirati izvješće, te opcija odabira vremenskog perioda za koji želi generirati izvješće. Nakon što je ispunio oba pitanja, pritišće gumb "Generiraj". Tada se generira statistički izvještaj koji se temelji na svim očitanim kartama za željene linije. 

<img width="1215" alt="Dijagram slijeda za izvještaj" src="https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/8cd8053d-9897-4fe2-bf91-45a92b8841a8">

## 2.3.4. Dijagram aktivnosti _Generiranje izvješća o broju kupljenih karata_

Dijagram aktivnosti za generiranje izvještaja prikazuje aktivnosti koje su potrebne od samog početka do kraja interakcije korisnika sa sustavom. Korisniku se najprije otvara glavni izbornik, u kojem on tada odabire opciju "Izvještaj". Nakon toga sustav prikazuje obrazac koji korisnik ispunjava podacima o linijama i vremenskom periodu za koji želi dobiti izvještaj. Ukoliko su svi podaci uneseni, sustav generira izvještaj. Ukoliko nisu svi podaci uneseni, sustav traži ponovni unos podataka, te tek tada generira izvještaj. Korisniku je omogućen ispis ili spremanje dokumenta u .pdf formatu. 

<img width="1165" alt="Dijagram aktivnosti za  Generiraj izvještaj" src="https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/29f3d460-c686-4626-87e0-2f0419dfc81b">

## 2.3.5. Dijagram klasa za _Generiranje izvješća o broju kupljenih karata_

Unutar dolje priloženog dijagrama klasa nalaze se 4 klase: Zaposlenik, Izvještaj, Generiranje izvještaja i Baza. Zaposlenik je vezom agregacije spojen sa klasom Izvještaj, koja sadrži 5 atributa. Klase Izvještaj i Generiranje Izvještaja spojene su vezom kompozicije. Klase Izvještaj i Generiranje Izvještaja spojene su sa klasom Baza vezom agregacije. 

<img width="689" alt="Dijagram klasa za izvještaj" src="https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/c1072e73-a3a8-401b-9d14-61d59871692f">

# 2.4. Kompletan dijagram klasa

Kompletan dijagram klasa prikazuje sve klase definirane za odabrane slučajeve korištenja, tj. Evidentiranje vozila i Generiranje izvješća o broju kupljenih karata. 

<img width="890" alt="Kompletan dijagram klasa" src="https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/a1e0e9bc-dacc-47ed-bee8-4f8f11adf07a">

# 2.5. Kompletan model podataka (ERA dijagram) 

ERA dijagram sastoji se od 5 entiteta: Zaposlenik, Vozilo, Izvještaj, Linija te IzvještajLinija. Entitet Zaposlenik ima 3 atributa koji su vezani uz 2 druga entiteta. Zaposlenik je povezan s entitetom Izvještaj, koji ima 3 vlastita atributa: id, linije koje su uključene u izvještaj, vremenski raspon za koji se izrađuje izvještaj i sadrži id zaposlenika. Oni su povezani vezom 1: više, budući da jedan zaposlenik može generirati više izvješća, ali svako izvješće je generirano od strane jednog zaposlenika. Zaposlenik je također povezan s entitetom Vozilo, koji ima 4 atributa: brojVozila, koji je ujedno i primarni ključ, registracijaVozila, podatka tipa char, zatim kapacitet vozila čiji je raspon od 30 do 50 i datumPosljednjegServisa vozila koji je tipa timestamp. Također je povezan s id zaposlenika. Ta su dva entiteta povezana vezom 1:više jer jedan zaposlenik može evidentirati više vozila, ali svako vozilo je evidentirano od strane jednog zaposlenika. Entitet Linija sastoji se od 3 atributa: idLinije, koji služi kao primarni ključ, zatim naziv linije tipa char, te brojKupljenihKarata podatkovnog tipa integer, za tu konkretnu liniju. Entiteti Linija i Izvještaj povezani su zajedničkim entitetom IzvještajLinija, koji sadrži Id linije te Id Izvještaja. Jedan izvještaj sadrži podatke o broju kupljenih karata za odabrane linije i vremenski raspon.

<img width="761" alt="Kompletan ERA" src="https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/80fa9e08-482d-4b45-9a8d-5622f1e92245">















