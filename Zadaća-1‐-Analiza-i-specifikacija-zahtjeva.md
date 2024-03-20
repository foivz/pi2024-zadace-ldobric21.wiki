# Specifikacija softverskih zahtjeva za Gradski prijevoz 
Sustav upravljanja gradskim prijevozom putnika 

# 1. Uvod 
## 1.1 Svrha 
 Dokument predstavlja specifikaciju softverskih zahtjeva za softver namjenjen upravljanju gradskim prijevozom grada Varaždina. Specifikacija zahtjeva temeljena je na dokumentu _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom putnika_, a predstavlja zahtjeve za aplikaciju od strane poduzeća _Gradski autobusi Varaždin_. 

Dokument je namjenjen programerima, dizajnerima i testerima koji će svoj rad temeljiti na njegovim specifikacijama te samom poduzeću koje će ga koristiti za validaciju. Ovaj dokument služi ujedno kao vrsta ugovora i komunikacije između izvršitelja i naručitelja. 

Struktura dokumenta temelji se na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications.

## 1.2 Opseg 
Softersko rješenje naziva **TransitX** služit će za upravljanje i praćenje gradskog prijevoza grada Varaždina. Konkretnije, sustav će zaposlenicima omogućiti definiranje vozila, autobusnih stanica, voznih linija te voznih redova za svaku od tih stanica. Također će omogućavati lokaciju pojedinog autobusa u određenom trenutku te pregled svih evidentiranih podataka na jednom mjestu. Uzet će u obzir i broj putnika u pojedinom autobusu kako bi izvjestio o potencijalnom kašnjenju autobusa. 

Putnicima će pak omogućiti uvid u evidentirane informacije u vidu autobusnih linija te vremena polazaka i dolazaka na svaku stanicu. Dodatno, putnicima će biti omogućeno ostavljanje povratnih informacija kako bi se kontinuirano prikupljale kritike i prijedlozi, te se koristili za poboljšanje kvalitete usluge.

Rješenje će biti izrađeno prema zahtjevima poduzeća _Gradski prijevoz Varaždin_ te će biti realizirano za korištenje u obliku aplikacije pogodne za instalaciju na računalu i pametnom telefonu. 
Osim za evidenciju i lakšu organiziranost i preglednost vozila i njihovih pripadajućih linija, rješenje će se koristiti i za izradu izvještaja koji će kompaniji znatno olakšati organizaciju i omogućiti poboljšanja. 

Rješenje neće evidentirati izlazak putnika iz autobusa, pa će informacije o mogućem kašnjenju vozila biti definirane samo brojem ukrcanih putnika. 

Softversko rješenje je u potpunosti novo, dakle radi se o prvoj verziji ovakvog rješenja. Ono će biti ostvareno u obliku aplikacije te će kao takvo predstavljati inovativno rješenje, koje će znatno olakšati organizaciju zaposlenicima poduzeća,a putnicima pružiti sve potrebne informacije na jednom mjestu, kako bi najlakše moguće donijeli odluku o svom putovanju. 

## 1.3 Definicije, akronimi i skraćenice 
* **Vozni park**- skup vozila koja su u vlasništvu ili pod kontrolom određene organizacije, poduzeća ili institucije. To može uključivati ​​automobile, kamione, autobuse ili bilo koja druga vozila koja se koriste u svrhu prijevoza 
* **Autobusna stanica**- infrastrukturni objekt ili prostor namijenjen kao terminal za dolazak, odlazak i presijecanje autobuskih linija. To je mjesto gdje autobusi staju kako bi ukrcali ili iskrcali putnike, te često pružaju usluge kao što su prodaja karata, informacije o putovanju, čekaonice i druge pogodnosti za putnike
* **Vozna linija**- ruta kojom se kreću vozila javnog prijevoza, kao što su autobusi, tramvaji, vlakovi ili metroi, s ciljem prijevoza putnika od jedne točke do druge. Ova ruta obično ima određene stanice ili točke na kojima putnici mogu ući ili izaći iz vozila. Vozne linije su numerirane ili imaju nazive kako bi se olakšalo identificiranje i korištenje od strane putnika
* **Vozni red**- raspored koji detaljno opisuje vremenski raspored polazaka i dolazaka vozila javnog prijevoza na određenoj ruti ili liniji. U voznom redu su navedeni sati polazaka i dolazaka na svakoj stanici duž rute, kao i informacije o frekvenciji vožnje, vremenu putovanja i mogućim promjenama u rasporedu.
* **Čitač**-  uređaji ili sistem koji se koristi za čitanje i interpretaciju informacija sa određenih medija ili kartica

## 1.4 Reference 
1. Dokument sa opisanim korisničkim zahtjevima 
2. "830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: https://ieeexplore.ieee.org/document/720574
3. Dokument _INCOSE_ smjernice za pisanje zahtjeva 


 
