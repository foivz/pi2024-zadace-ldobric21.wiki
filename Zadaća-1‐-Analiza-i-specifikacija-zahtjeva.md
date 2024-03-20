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



 
