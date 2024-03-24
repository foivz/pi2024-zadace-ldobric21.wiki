# Specifikacija softverskih zahtjeva za Gradski prijevoz 
Sustav upravljanja gradskim prijevozom putnika 

# 1. Uvod 
## 1.1. Svrha 
 Dokument predstavlja specifikaciju softverskih zahtjeva za softver namjenjen upravljanju gradskim prijevozom grada Varaždina. Specifikacija zahtjeva temeljena je na dokumentu _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom putnika_, a predstavlja zahtjeve za aplikaciju od strane poduzeća _Gradski autobusi Varaždin_. 

Dokument je namjenjen programerima, dizajnerima i testerima koji će svoj rad temeljiti na njegovim specifikacijama te samom poduzeću koje će ga koristiti za validaciju. Ovaj dokument služi ujedno kao vrsta ugovora i komunikacije između izvršitelja i naručitelja. 

Struktura dokumenta temelji se na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications.

## 1.2. Opseg 
Softersko rješenje naziva **TransitX** služit će za upravljanje i praćenje gradskog prijevoza grada Varaždina. Poduzeće raspolaže sa ukupno 5 autobusnih linija, od kojih svaka ima minimalno 28, a maksimalno 32 stanice. Prijevoz je moguć od ponedjeljka do petka ili od ponedjeljka do subote.  

Sustav će zaposlenicima omogućiti definiranje vozila, autobusnih stanica, voznih linija te voznih redova za svaku od tih stanica. Također će omogućavati lokaciju pojedinog autobusa u određenom trenutku te pregled svih evidentiranih podataka na jednom mjestu. Uzet će u obzir i broj putnika u pojedinom autobusu kako bi izvjestio o potencijalnom kašnjenju autobusa. U svakom će trenutku omogućiti ispis izvještaja o svim unesenim informacijama, tj. o autobusnim linijama, voznim redovima, vozilima itd.  

Putnicima će pak omogućiti uvid u evidentirane informacije u vidu autobusnih linija te vremena polazaka i dolazaka na svaku stanicu. Sustav će također omogućiti lokaciju vozila u svakom trenutku, te onbavijestiti putnike o kašnjenju. Dodatno, putnicima će biti omogućeno ostavljanje povratnih informacija kako bi se kontinuirano prikupljale kritike i prijedlozi, te se koristili za poboljšanje kvalitete usluge.

Rješenje će biti izrađeno prema zahtjevima poduzeća _Gradski prijevoz Varaždin_ te će biti realizirano za korištenje u obliku aplikacije pogodne za instalaciju na računalu i pametnom telefonu. 
Osim za evidenciju i lakšu organiziranost i preglednost vozila i njihovih pripadajućih linija, rješenje će se koristiti i za izradu izvještaja koji će kompaniji znatno olakšati organizaciju i omogućiti poboljšanja. 

Rješenje neće moći utjecati na gužve u prometu te samim time kašnjenje autobusa. 

Softversko rješenje je u potpunosti novo, dakle radi se o prvoj verziji ovakvog rješenja. Ono će biti ostvareno u obliku aplikacije te će kao takvo predstavljati inovativno rješenje, koje će znatno olakšati organizaciju zaposlenicima poduzeća,a putnicima pružiti sve potrebne informacije na jednom mjestu, kako bi najlakše moguće donijeli odluku o svom putovanju. 

## 1.3. Definicije, akronimi i skraćenice 
* **Vozni park**- skup vozila koja su u vlasništvu ili pod kontrolom određene organizacije, poduzeća ili institucije. To može uključivati ​​automobile, kamione, autobuse ili bilo koja druga vozila koja se koriste u svrhu prijevoza 
* **Autobusna stanica**- infrastrukturni objekt ili prostor namijenjen kao terminal za dolazak, odlazak i presijecanje autobuskih linija. To je mjesto gdje autobusi staju kako bi ukrcali ili iskrcali putnike, te često pružaju usluge kao što su prodaja karata, informacije o putovanju, čekaonice i druge pogodnosti za putnike
* **Vozna linija**- ruta kojom se kreću vozila javnog prijevoza, kao što su autobusi, tramvaji, vlakovi ili metroi, s ciljem prijevoza putnika od jedne točke do druge. Ova ruta obično ima određene stanice ili točke na kojima putnici mogu ući ili izaći iz vozila. Vozne linije su numerirane ili imaju nazive kako bi se olakšalo identificiranje i korištenje od strane putnika
* **Vozni red**- raspored koji detaljno opisuje vremenski raspored polazaka i dolazaka vozila javnog prijevoza na određenoj ruti ili liniji. U voznom redu su navedeni sati polazaka i dolazaka na svakoj stanici duž rute, kao i informacije o frekvenciji vožnje, vremenu putovanja i mogućim promjenama u rasporedu.
* **Čitač**-  uređaji ili sistem koji se koristi za čitanje i interpretaciju informacija sa određenih medija ili kartica

## 1.4. Reference 
1. Dokument sa opisanim korisničkim zahtjevima 
2. "830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: https://ieeexplore.ieee.org/document/720574
3. Dokument _INCOSE_ smjernice za pisanje zahtjeva 

## 1.5. Struktura dokumenta 
* U **poglavlju 2** prvenstveno objašnjavamo perspektivu proizvoda, navodimo njegove funkcije, objašnjavamo karakteristike korisnika budećeg rješenja, ograničenja sustava te njegove pretpostavke i ovisnosti te njihov utjecaj na programsko rješenje.  
* U **poglavlju 3** pobliže objašnjavamo te detaljiziramo funkcionalne zahtjeve uz aspekte poput obrazloženja koristi tog zahtjeva, načina provjere je li zahtjev uspješno realiziran, prioriteta pojedinog zahtjeva s obzirom na cijelo rješenje te izvora. 
* U **poglavlju 4** definiramo nefunkcionalne zahtjeve za programsko rješenje koji će omogućiti još dublju detaljizaciju te prilagođenost korisniku.
* U **poglavlju 5** prikazane su skice zaslona koje su trenutna vizualizacija TransitX.
* U **poglavlju 6** prikazan je navigacijski dijagram za TransitX na temelju skica zaslona.

# 2. Općeniti opis 
## 2.1. Perspektiva proizvoda 
TransitX je novo i u potpunosti samostalno softversko rješenje koje nije dio nikakvog drugog većeg sustava. U trenutnoj verziji postoji interakcija sa već postojećom bazom podataka sa informacijama o voznim linijama, voznim redovima, stanicama te vremenima dolaska. Sustav je povezan jedino sa čitačem koji se nalazi na ulazu u autobus, te daje informacije o broju očitanih karata. Čitač karata je opremljen SIM karticom i koristi mobilnu mrežu (GPRS, 3G, 4G ili 5G) za slanje informacija o broju očitanih karata izravno aplikaciji putem interneta.

## 2.2. Funkcije proizvoda 

***Prijava** 

Kako bi se osigurala zaštita podataka poduzeća i spriječila njihova zloupotreba, sustav omogućuje prijavu zaposlenicima poduzeća. Za mogućnost manipulacije podacima potrebno je unjeti korisničko ime i lozinku zaposlenika. 

***Evidencija vozila**

Zaposlenici imaju mogućnost evidencije svakog vozila u voznom parku poduzeća, uključujući podatke o registraciji vozila, njegovog kapaciteta te datuma posljednjeg servisa. 

***Evidencija autobusnih stanica**

Zaposlenici imaju mogućnost unošenja svih autobusnih stanica na kojima vozila pristaju, uključujući podatke o adresi, nazivu te mogućnosti ili nemogućnosti kupovine karte na toj stanici.  

***Evidencija voznih linija** 

Zaposlenici imaju mogućnost kreiranja i unosa voznih linija, uključujući i vozilo koje će voziti tom rutom, te polazište, stajališta te odredište. 

***Evidencija voznog reda**

Zaposlenici imaju mogućnost za konkretne vozne linije odrediti točan vozni red s vremenima polazišta na svakoj adresi. 

***Karte**

Zaposlenici imaju mogućnost uvida u broj kupljenih karata za svaku liniju u određeno vrijeme. Sustav je povezan sa čitačem koji se nalazi na ulazu u autobus, te daje informacije o broju očitanih karata. Čitač karata je opremljen SIM karticom i koristi mobilnu mrežu (GPRS, 3G, 4G ili 5G) za slanje informacija o broju očitanih karata izravno aplikaciji putem interneta.


***Lociranje vozila**

Zaposlenici imaju mogućnost lociranja konkretnog vozila minimalno na razini stanice, dakle mogu odrediti na kojoj se stanici autobus posljednje nalazio. Budući da broj putnika može utjecati na kašnjenje prijevoza, sustav će obavijestiti korisnika o kašnjenju ukoliko je broj ukrcanih putnika, tj. kupljenih karata veći od 30. 

***Izvještaj informacija o voznom parku, stanicama, linijama i voznom redu** 

Za veću produktivnost sastanaka, sustav će omogućiti ispis izvještaja s informacijama o voznom parku, stanicama, voznim linijama te voznom redu. Te će im informacije u budućnosti omogućiti bolju organizaciju te optimizaciju poslovanja. 

***Pregled autobusnih linija i njihovih voznih redova**

Putnicima će sustav omogućiti uvid u sve autobusne linije, vozni red za svaku od njih, autobusne stanice te vremena u kojima će autobusi na njih pristizati. Na taj će način svi korisnici u bilo koje vrijeme moći dobiti konkretan uvid u bilo koju informaciju koja ih zanima.
 
***Komentari**

Putnici će moći u bilo kojem trenutku ostaviti svoj komentar, kritiku ili bilo kakvu povratnu informaciju o uslugama gradskog prijevoza radi poboljšanja kvalitete usluge. 

## 2.3. Karakteristike korisnika 
Korisnici sustava TransitX su zaposlenici _Gradskog prijevoza Varaždin_. Oni su kao dio obuke pri zaposlenju, prošli i evaluaciju informatičke pismenosti te su dovoljno stručni za korištenje svih funkcionalnosti aplikacije. Zaposlenici će sustav koristiti svakodnevno te će se od njih svaki puta tražiti prijava. Zaposlenici posjeduju maksimalnu razinu dozvola u aplikaciji. 
Sustav će također koristiti i putnici, čija informatička pismenost može varirati od vrlo niske do vrlo visoke razine. S obzirom na intuitivnost i jednostavnost aplikacije, smatra se da će svi putnici biti u mogućnosti koristiti aplikaciju. Od putnika se neće tražiti prijava za korištenje sustava. 

## 2.4. Ograničenja 
S obzirom da **TransitX** koristi strogo povjerljive podatke poduzeća, potrebno je osigurati da samo zaposlenici imaju mogućnost prijave u sustav. Daljnja ograničenja u vidu problemske domene aplikacije ne postoje. Jedina interakcija s drugim sustavima jest ona s čitačem karata, ali ona je direktna i ne predstavlja prepreku u razvoju softverskog rješenja. Hardverske karakteristike današnjih mobilnih uređaja i osobnih računala su u potpunosti zadovoljavajuće za rad sa softverom. 
Značajno ograničenje može predstavljati jedino spoj aplikacije s čitačem karata putem GPRS/3G/4G/5G mreže u vidu ovisnosti o pokrivenosti mrežom, međutim, korištenjem više različitih mrežnih pristupa (npr. kombinacija Wi-Fi, mobilne mreže i lokalne mreže), moguće je osigurati kontinuiranu povezivost čitača karata s aplikacijom čak i u slučaju problema s jednim od pristupa.

## 2.5. Pretpostavke i ovisnosti 
Sustav je podložan nekim promjenama, ali one ne bi trebale kompromizirati samo rješenje. Kako se potrebe putnika mijenjaju, može se pojaviti potreba za prilagodbom postojećih linija, dodavanjem novih ruta ili promjenom voznih redova. Softversko rješenje trebalo bi omogućiti lako ažuriranje informacija o rutama i voznom redu. Također, pojava novih tehnologija ili promjene u postojećim tehnologijama  mogu zahtijevati ažuriranje softverskog rješenja kako bi se iskoristile nove mogućnosti ili poboljšala učinkovitost. Posljednji faktor su potencijalne promjene u zakonodavstvu ili propisima koji se odnose na gradski prijevoz. 

# 3. Funkcionalni zahtjevi 
## 3.1. Funkcionalni zahtjev 1
| **Identifikator** | **FZ-1** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti prijavu zaposlenika. |
| **Obrazloženje** | S obzirom da zaposlenici poduzeća sami evidentiraju vozila u voznom parku, autobusne stanice, vozne linije kojima će se kretati te sam vozni red te da se radi o strogo povjerljivim podacima, sustav će samo zaposlenicima omogućiti prijavu. Ovime se osigurava da se podaci u TransitX ne mogu mijenjati od strane putnika ili bilo koje treće osobe. Za prijavu u TransitX potrebno je da svaki zaposlenik najprije kreira vlastiti korisnički račun s jedinstvenim korisničkim imenom i lozinko, koji će biti unaprijed definirani. Na taj će se način moći evidentirati točno koji je zaposlenik unio koju informaciju u sustav. Prijava u sustav vrši se na početku radnog dana te se nije potrebno prijavljivati za vrijeme trajanja 8-satne smjene. |
|**Način provjere**| Ukoliko zaposlenik unese ispravne podatke za prijavu, koji su mu unaprijed definirani i dani na upotrebu, moći će koristiti sustav i sve njegove funkcionalnosti. U slučaju pogrešnog unosa korisničkog imena ili lozinke sustav ispisuje poruku "Pogrešno korisničko ime ili lozinka. Pokušajte ponovno." te će omogućiti ponovni unos podataka. |
|**Prioritet [1-5]**| 1 |
|**Izvor**|Dokument _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom_

## 3.2. Funkcionalni zahtjev 2 
| **Identifikator** | **FZ-2** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti evidentiranje vozila. |
| **Obrazloženje** | Svaki zaposlenik poduzeća ima mogućnost evidencije vozila voznog parka poduzeća. Zaposlenik tada najprije unosi broj vozila, koji će se koristiti i u funkcionalnostima izrade voznih linija i voznih redova. Zatim unosi registraciju vozila te njegov kapacitet, koji je u svakom vozilu ograničen s maksimalno 30 dostupnih mjesta za male autobuse i 50 za velike. Budući da poduzeće posluje u nepredvidivim i opasnim okolnostima, potrebno je i obavezno unijeti datum i godinu posljednjeg servisa vozila, kako bi se zaštitilo poduzeće u slučaju nezgoda, nesreća ili povreda na radu. Taj datum ne smije prelaziti 6 mjeseci od trenutnog datuma. |
|**Način provjere**| Ukoliko su broj vozila, registracija vozila, kapacitet vozila i datum posljednjeg servisa ispravni, sustav omogućuje spremanje vozila te se ono upisuje u bazu podataka poduzeća. Ukoliko je za kapacitet vozila unesena brojka manja od 30 ili veća od 50, sustav ispisuje poruku "Greška. Molimo ponovno provjerite kapacitet vozila.". Također, ukoliko je za posljednji servis vozila odabran datum stariji od 6 mjeseci, sustav neće dopustiti evidenciju vozila. Pri samom uvozu u bazu podataka sustava provjerava se jesu li sva obavezna polja ispunjena te jesu li upisana u ispravnom formatu. |
|**Prioritet [1-5]**| 1 |
|**Izvor**| Dokument _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom_|

## 3.3. Funkcionalni zahtjev 3
| **Identifikator** | **FZ-3** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti evidentiranje autobusnih stanica. |
| **Obrazloženje** | Svaki zaposlenik poduzeća ima mogućnost evidencije autobusne stanice na kojoj vozila mogu pristajati. Potrebno je najprije unijeti identifikator autobusne stanice, kako bi se kasnije mogla pratiti analitika svake stanice zasebno. Zatim je potrebno upisati adresu same stanice te dodatan opis lokacije, ukoliko takav postoji. Budući da je naručitelj zatražio mogućnost kupovine karata preko kioska na stanicama, potrebno je unijeti informaciju o mogućnosti kupovine karata na toj konkretnoj stanici. Ta će informacija ovisiti o mogućnostima same stanice, tj. o njenoj infrastrukturi, veličini i važnosti. |
|**Način provjere**| Nova evidentirana stanica provjerava se pri uvozu u bazu podataka sustava. Provjera se je li adresa točna i postojeća, jesu li sva obavezna polja ispunjena, te jesu li upisana u pravilnom formatu. | 
|**Prioritet [1-5]**| 1 |
|**Izvor**| Dokument _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom_|

## 3.4. Funkcionalni zahtjev 4 
| **Identifikator** | **FZ-4** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti evidentiranje voznih linija. |
| **Obrazloženje** | Obzirom da poduzeće samo kreira vozne linije, potrebno je moći iste evidentirati. Potrebno je liniji dodjeliti identifikator, kako bi se podaci o njoj kasnije mogli koristiti u izvještajima. Zatim je potrebno unijeti vozilo koje će obavljati vožnju tom linijom. Na kraju se unose sve stanice na kojima će autobus pristajati, od kojih sve stanice moraju biti evidentirane u sustavu. |
|**Način provjere**| Upisom ispravnih podataka, spremanje linije je omogućeno. Ukoliko je unesena nepostojeća stanica, tj. stanica koja nije evidentirana, sistem javlja grešku te nije moguće evidentirati voznu liniju.Pri samom uvozu u bazu podataka sustava provjerava se jesu li sva obavezna polja ispunjena te jesu li upisana u ispravnom formatu. |
|**Prioritet [1-5]**| 1 |
|**Izvor**| Dokument _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom_|

## 3.5. Funkcionalni zahtjev 5 
| **Identifikator** | **FZ-5** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti evidentiranje voznih redova. |
| **Obrazloženje** | Za uspješno funkcioniranje poduzeća potrebno je izraditi vozni red za svaku od linija. Zaposlenik pri tome unosi broj linije, tj. njen identifikator, te zatim redom ispunjava termine u kojima će autobus pristizati na svaku od stanica koja je definirana određenom linijom. S obzirom da su linije već prethodno evidentirane, nije potrebno ponovno unositi adrese stanica. |
|**Način provjere**| Upisom ispravnih podataka, spremanje voznog reda je omogućeno. Ukoliko je unesena nepostojeća vozna linija, tj. vozna linija koja nije evidentirana, sistem javlja grešku te nije moguće evidentirati vozni red. Pri samom uvozu u bazu podataka sustava provjerava se jesu li sva obavezna polja ispunjena te jesu li upisana u ispravnom formatu. |
|**Prioritet [1-5]**| 1 |
|**Izvor**| Dokument _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom_|

## 3.6. Funkcionalni zahtjev 6 
| **Identifikator** | **FZ-6** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti uvid u broj kupljenih karata. |
| **Obrazloženje** | Zaposlenici mogu u svakom trenutku u aplikaciji vidjeti broj kupljenih karata za svaku od linija toga dana. Čitač u autobusu je povezan sa aplikacijom te šalje izravno informaciju svaki put kad je karta očitana. Funkcionalnost je primarno namjenjena za tjedne, mjesečne i godišnje izvještaje kako bi se optimiziralo poslovanje, ali je važna i za obavještavanje putnika o mogućem kašnjenju vozila.|
|**Način provjere**| Ulaskom u funkcionalnost "Karte" upisuje se linija za koju se želi saznati broj kupljenih karata. Ukoliko zaposlenik unese liniju koja nije evidentirana u sustavu, sustav izbacuje poruku: "Greška. Molimo ponovno unesite voznu liniju."  |
|**Prioritet [1-5]**| 2 |
|**Izvor**| Dokument _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom_|

## 3.7. Funkcionalni zahtjev 7 
| **Identifikator** | **FZ-7** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti pregled voznih redova za svaku od voznih linija. |
| **Obrazloženje** | Poduzeću je iznimno važno da putnici mogu u svakom trenutku vidjeti informacije o voznim linijama te voznim redovima s vremenima polaska za svaku od njih. Korisnik dobiva sve informacije na jednom mjestu te na temelju toga može odlučiti kjojom će linijom i sa koje stanice obaviti prijevoz.|
|**Način provjere**|  Funkcionalnost se provjerava jednostavnim klikom na ikonu te ona nema nikakvih kontraindikacija.|
|**Prioritet [1-5]**| 2 |
|**Izvor**| Dokument _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom_|

## 3.8. Funkcionalni zahtjev 8 
| **Identifikator** | **FZ-8** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti generiranje mjesečnog statičkog izvješća. |
| **Obrazloženje** | Zaposlenici će za potrebe sastanaka koristiti izvješća kojima mogu pristupiti putem ove funkcionalnosti. Sustav će na tjednoj, mjesečnoj i godišnjoj razini generirati izvješća o broju kupljenih karata za svaku od linija. Potrebno je označiti željenu liniju ili više njih te vremenski raspon za koji će željeno izvješće biti generirano. Također će generirati broj kašnjenja za istu. Takvo će izvješće biti moguće ispisati ili spremiti u .pdf obliku. za daljnje korištenje. |
|**Način provjere**| Ukoliko je odabrana barem jedna autobusna linija, sustav će uspješno kreirati izvješće u obliku grafa, sa točnim numeričkim podacima.|
|**Prioritet [1-5]**| 2 |
|**Izvor**| Dokument _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom_|

## 3.9. Funkcionalni zahtjev 9 
| **Identifikator** | **FZ-9** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti lokaciju vozila na razini stanice.  |
| **Obrazloženje** | Korisnik odabire liniju koju želi locirati. Sistem povlači trenutno vrijeme te na temelju toga predviđa na kojoj se relaciji vozilo trenutno nalazi. Ta je funkcionalnost povezana sa brojem karata te u slučaju da je broj kupljenih karata za tu liniju veći od 30, obavještava korisnika o potencijalnom kašnjenju vozila. |
|**Način provjere**| Ukoliko je za vrijeme radnog vremena poduzeća odabrana postojeća linija, ispisat će se lokacija vozila. Ukoliko autobusi više ne voze, ili je neradni dan, sustav ispisuje poruku: "Žao nam je, prijevoz trenutno nije dostupan."  |
|**Prioritet [1-5]**| 2 |
|**Izvor**| Dokument _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom_|

## 3.10. Funkcionalni zahtjev 10 
| **Identifikator** | **FZ-10** |
| :--- | :--- |
| **Zahtjev** | Sustav će putnicima omogućiti ostavljanje komentara.  |
| **Obrazloženje** | Korisnici mogu u bilo kojem trenutku u aplikaciji ostaviti vlastiti komentar, pohvalu, kritiku ili opasku vezanu uz uslugu, prijevoz, kašnjenja i slično. Ti su podaci vidljivi zaposlenicima te se mogu koristiti za optimizaciju poslovanja. Komentar može biti do 2500 znakova. |
|**Način provjere**| Pri uvozu u bazu podataka sustava provjerava se je li polje ispunjeno u traženom formatu te prekoračuje li dozvoljeni broj znakova. |
|**Prioritet [1-5]**| 3 |
|**Izvor**| Dokument _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom_|

## 3.11. Dinamika realizacije funkcionalnih zahtjeva 
Funkcionalni zahtjevi izrađivat će se po prioritetima. Najprije će se realizirati zahtjevi s prioritetom 1: 
* **FZ-1** Sustav će omogućiti prijavu zaposlenika
* **FZ-2** Sustav će omogućiti evidenciju vozila
* **FZ-3** Sustav će omogućiti evidentiranje autobusnih stanica
* **FZ-4** Sustav će omogućiti evidentiranje voznih linija
* **FZ-5** Sustav će omogućiti evidentiranje voznih redova

Zatim će se realizirati zahtjevi sa prioritetima 2: 
* **FZ-6** Sustav će omogućiti uvid u broj kupljenih karata
* **FZ-7** Sustav će omogućiti pregled voznih redova za svaku od voznih linija
* **FZ-8** Sustav će omogućiti generiranje mjesečnog statičkog izvješća
* **FZ-9** Sustav će omogućiti lokaciju vozila na razini stanice

Na kraju će se realizirati i najmanje važna funkcionalnost, koja nije od kritične važnosti za funkcioniranje softverskog rješenja: 
* **FZ-10** Sustav će putnicima omogućiti ostavljanje komentara

# 4. Nefunkcionalni zahtjevi 
## 4.1. Izgled softvera 
**NFZ01** - Softversko će rješenje biti jednostavno i intunitivno za korištenje, budući da je raspon godina njegovih korisnika vrlo širok. Softversko će rješenje imati formalan stil sa primarno neutralnim bojama, sa naglašenim važnijim sekcijama. Svi će zasloni unutar softvera biti ujednačeni i skladno povezani te će velika važnost biti pridata konzistentnosti boja, naslova, fontova i stilovima gumbova. 

## 4.2. Upotrebljivost softvera 
**NFZ02** - Sustav će omogućiti prilagodbu korisnicima svih dobnih skupina i nacionalnosti, uz mogućnosti podešavanja jezika, veličine teksta te odabira tamnog načina. 

## 4.3. Performanse softvera 
**NFZ03** - Sustav će biti upotrebljiv 24 sata dnevno, 365 dana u godini. Međutim, funkcionalost lociranja vozila i provjere karata bit će dostupna samo za vrijeme radnog vremena poduzeća. 

## 4.4 Izvođenje softvera i okruženje 
**NF04** - Sustav će raditi na svim računalima s instaliranim Windows 10 ili novijim operacijskim sustavima, na svim macOS računalima te na svim Android, iOS te HarmonyOS mobilnim uređajima. 

## 4.5. Sigurnost i privatnost 
**NF05** - Sustav će upotrebljavati korisničke podatke sukladno najnovijim GDPR odredbama. 

# 5. Skice zaslona 

## 5.1. Početni zaslon

![Početni izbornik 2](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/4ea130eb-0e62-498b-a949-4767bf9270a4)


## 5.2. Prijava korisnika 

![Prijava](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/b5f306c9-ad69-4770-8681-f8d07fa6ef77)

## 5.3. Izbornik prijavljenog korisnika 

![Prijavljeni korisnik](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/57c5a7a8-923e-41f7-85de-dbee2bb1a240)

## 5.3. Evidencija vozila

![Component 1](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/2591f447-61c7-4570-a50a-956a8281ab2f)

## 5.4. Evidencija autobusne stanice 

![Nova stanica](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/4ca359aa-577c-4abd-a207-e965132b173e)

## 5.5. Evidencija vozne linije 

![Nova linija](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/a1d58b41-8102-483c-b63f-f4108a8aeb15)

## 5.6. Evidencija voznog reda 

![Vozni red](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/43976ee4-1d64-4a0e-a762-03ac3e5749ff)

## 5.7. Karte 

![Karte](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/ac048f59-6466-44db-a254-950b2712d2bb)

## 5.8. Pregled voznih linija 

<img width="645" alt="Screenshot 2024-03-24 at 08 21 18" src="https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/b55f5030-7e34-49df-b0b0-a2613c3b840e">

## 5.9. Izvješća 

![Component 14](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/d9a6185d-6237-45ab-a9e6-ed77b949a30a)

![Izvješće](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/7a852594-0f92-4fb3-82fb-f082c9d7ba04)

## 5.10. Lociraj vozilo 

![Lociraj vozio](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/035bda6d-edac-45db-bba7-302c2e3d1016)

# 5.11. Recenzije

![Recenzije](https://github.com/foivz/pi2024-zadace-ldobric21/assets/162701728/19816afc-03f3-48a0-b6b0-f82c6e18cb4b)






 
