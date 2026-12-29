# Specifikacija projektnog zadatka - Pametni terarijum

Projektni zadatak se radi samostalno.

## Opis sistema

Potrebno je simulirati pametni terarijum za gekona. Sistem sam održava temperaturu i vlažnost i smenu dana i noći prema potrebama izabrane vrste, hrani gekona i prati njegovu aktivnost. Korisnik preko web aplikacije vidi gekona i njegovo stanje, prati uslove u terarijumu, bira vrstu i može da ga nahrani.

## Komponente

- **DHT:** senzor temperature i vlažnosti u terarijumu
- **PIR senzor:** detekcija kretanja gekona
- **Servo motor:** otvaranje i zatvaranje hranilice
- **RGB sijalica:** osvetljenje za dan, sumrak i noć
- **LED diode (dve):** prikaz rada grejača i raspršivača
- **Buzzer:** zvučna upozorenja

## Funkcionalni zahtevi

1. U konfiguraciji se zadaju dve vrste gekona (npr. leopard i krestasti gekon). Svaka ima dozvoljene opsege temperature i vlažnosti za dan i noć i najmanji razmak između dva hranjenja. Vrsta se bira u web aplikaciji, a sistem odmah počinje da održava uslove za izabranu vrstu.
2. Vreme u terarijumu je ubrzano, a brzina se zadaje u konfiguraciji. RGB sijalica postepeno menja boju i jačinu svetla kroz dan, sumrak i noć.
3. Grejač i raspršivač se automatski uključuju kada vrednost padne ispod donje granice, a isključuju kada pređe gornju. Njihov rad postepeno menja simuliranu temperaturu i vlažnost.
4. Servo motor otvara hranilicu po zadatom rasporedu ili na zahtev korisnika. Ako od prethodnog hranjenja nije prošlo dovoljno vremena, zahtev se odbija i korisnik dobija obaveštenje.
5. PIR senzor beleži kretanje gekona. Mirovanje tokom dana smatra se normalnim, a ako noću nema kretanja duže od zadatog vremena, šalje se upozorenje.
6. Na osnovu uslova, doba dana, hranjenja i aktivnosti sistem određuje stanje gekona: srećan, spava, gladan, hladno mu je, vruće mu je, neodgovarajuća vlažnost ili neaktivan. Ako važi više stanja, prikazuje se najvažnije, po unapred utvrđenom redosledu.
7. Buzzer se oglašava kada su temperatura ili vlažnost van dozvoljenih granica duže od zadatog vremena i kada je gekon neaktivan. Ova dva upozorenja imaju različite zvučne signale. Signal traje dok se uzrok ne otkloni ili dok ga korisnik ne utiša.

## Web aplikacija

- Jednostavna ilustracija gekona, koja se menja u zavisnosti od njegovog stanja
- Trenutna temperatura, vlažnost, vreme u terarijumu i stanje svih uređaja
- Izbor vrste gekona
- Dugmad za hranjenje i utišavanje alarma
- Lista poslednjih događaja: kretanja, hranjenja i upozorenja

## Opciona proširenja

Sledeće funkcionalnosti nisu obavezan deo projekta i biće urađene ako bude vremena:

- Ručni režim, u kojem korisnik preko web aplikacije sam uključuje i isključuje grejač i raspršivač
- Promena izgleda terarijuma u web aplikaciji u zavisnosti od vrste gekona i doba dana
- Dodatne vrste gekona

## Podaci u InfluxDB i vizualizacija

Pored vrednosti sa komponenti, u bazu se upisuju hranjenja (vreme, način pokretanja i da li je zahtev prihvaćen), promene stanja gekona, promene vrste i upozorenja.

Potrebno je implementirati vizualizaciju za:

- Temperaturu i vlažnost kroz vreme, sa dozvoljenim granicama (grafik)
- Aktivnost gekona po dobu dana
- Rad grejača i raspršivača kroz vreme
- Tabelu hranjenja i upozorenja

## Tehnički zahtevi

Projekat se u potpunosti radi u simulaciji, nije potrebno povezivati fizičke komponente. Simulirane vrednosti treba da budu smislene (menjaju se postepeno i u realnim granicama), a ne potpuno nasumične.

- Skripta koja simulira uređaj (PI) ima konfiguracioni fajl sa nazivom PI uređaja, nazivima komponenti, periodom očitavanja, pragovima, MQTT podešavanjima i uključenim ili isključenim logovima po komponenti.
- Svaka komponenta (senzor i aktuator) radi u sopstvenoj niti.
- Svi ulazi sa senzora i sve promene stanja aktuatora ispisuju se u konzoli, uz vreme i naziv komponente.
- Za svaku komponentu logovi mogu zasebno da se uključe i isključe, i kroz konfiguracioni fajl i tokom rada, komandom iz konzole. Isključivanje logova ne zaustavlja komponentu niti slanje podataka.
- Kroz konzolnu aplikaciju moguće je upravljati aktuatorima i ručno izazvati događaje na senzorima, kako bi svaka funkcionalnost mogla da se demonstrira po potrebi.
- MQTT komunikacija radi u posebnoj niti. Izmerene vrednosti šalju se u batch-evima na odgovarajuće topic-e, a svaka poruka sadrži tag koji označava da je vrednost simulirana, naziv PI uređaja i naziv komponente.
- Skripta ne sme da ulazi u deadlock, a delovi koda koji se zaključavaju mutex-ima treba da budu minimalni.
- Serverska aplikacija (FastAPI) preuzima poruke sa MQTT broker-a i čuva ih u InfluxDB bazu podataka.
- Web aplikacija komunicira isključivo sa serverskom aplikacijom: preko njenog API-ja dobija trenutno stanje i šalje komande, a server komande prosleđuje uređaju preko MQTT-a.
- Grafici i tabele prikazuju se u Grafani, a trenutno stanje i upravljanje u web aplikaciji. Svaki tip senzora i aktuatora ima svoj panel.
