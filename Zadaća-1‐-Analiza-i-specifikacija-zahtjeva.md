# Specifikacija softverskih zahtjeva za Gradski prijevoz 
Sustav upravljanja gradskim prijevozom putnika 

# 1. Uvod 
## 1.1 Svrha 
 Dokument predstavlja specifikaciju softverskih zahtjeva za softver namjenjen upravljanju gradskim prijevozom grada Varaždina. Specifikacija zahtjeva temeljena je na dokumentu _Korisnički zahtjevi za sustav upravljanja gradskim prijevozom putnika_, a predstavlja zahtjeve za aplikaciju od strane poduzeća _Gradski autobusi Varaždin_. 

Dokument je namjenjen programerima, dizajnerima i testerima koji će svoj rad temeljiti na njegovim specifikacijama te samom poduzeću koje će ga koristiti za validaciju. Ovaj dokument služi ujedno kao vrsta ugovora i komunikacije između izvršitelja i naručitelja. 

Struktura dokumenta temelji se na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications.

## 1.2 Opseg 
Softersko rješenje naziva **TransitX** služit će za upravljanje i praćenje gradskog prijevoza grada Varaždina. Konkretnije, sustav će zaposlenicima omogućiti definiranje vozila, autobusnih stanica, voznih linija te voznih redova za svaku od tih stanica. Također će omogućavati lokaciju pojedinog autobusa u određenom trenutku te pregled svih evidentiranih podataka na jednom mjestu. Uzet će u obzir i broj putnika u pojedinom autobusu kako bi izvjestio o potencijalnom kašnjenju autobusa. Putnicima će pak omogućiti uvid u evidentirane informacije u vidu autobusnih linija te vremena polazaka i dolazaka na svaku stanicu. Dodatno, putnicima će biti omogućeno ostavljanje povratnih informacija kako bi se kontinuirano prikupljale kritike i prijedlozi, te se koristili za poboljšanje kvalitete usluge.
Rješenje će biti izrađeno prema zahtjevima poduzeća _Gradski prijevoz Varaždin_ te će biti realizirano za korištenje u obliku aplikacije pogodne za instalaciju na računalu i pametnom telefonu. 
Osim za evidenciju i lakšu organiziranost i preglednost vozila i njihovih pripadajućih linija, rješenje će se koristiti i za izradu izvještaja koji će kompaniji znatno olakšati organizaciju i omogućiti poboljšanja. 
Rješenje neće evidentirati izlazak putnika iz autobusa, pa će informacije o mogućem kašnjenju vozila biti definirane samo brojem ukrcanih putnika. 
Softversko rješenje je u potpunosti novo, dakle radi se o prvoj verziji ovakvog rješenja. Ono će biti ostvareno u obliku aplikacije te će kao takvo predstavljati inovativno rješenje, koje će znatno olakšati organizaciju zaposlenicima poduzeća,a putnicima pružiti sve potrebne informacije na jednom mjestu, kako bi najlakše moguće donijeli odluku o svom putovanju. 
 
