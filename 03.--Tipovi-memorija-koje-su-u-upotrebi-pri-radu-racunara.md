**Centralna (unutrašnja) memorija**
Služi za skladištenje programa i podataka sa kojima računar trenutno radi. Nalazi se na matičnoj ploči
Vrste: RAM, ROM, Casche.
**RAM (Random Access Memory)**
 U njoj se nalaze programi i podaci sa kojima računar trenutno radi. Svakom njenom bajtu se može pristupiti nezavisno
od prethodne memorijske lokacije. U ovu memoriju se upisuju podaci i čitaju. Оna podatke koji se u njoj nalaze čuva
samo dok postoji napon napajanja na njoj. Čim se računar ugasi, kompletan sadržaj memorije se gubi. Brzina rada računara je direktno proporcionalna s količinom RAM memorije. Povećanjem RAM memorije znatno ćemo ubrzati rad računara. Slotovi za memoriju-SIMM, DIMM i RIMM (obično piše na samoj matičnoj ploči).
**ROM (Read Only Memory)**
 je memorija koja je sastavni deo matične ploče. Kada se podaci jednom u nju upišu, oni se ne mogu menjati već se mogu samo očitavati. Prilikom isključivanja računara sadržaj ove memorije se ne gubi. Smešten je program (BIOS) koji omogućava proveru ispravnosti hardvera i učitavanje operativnog sistema u RAM memoriju računara prilikom uključivanja računara.
**Keš (Cash) memorija**
Veoma mala i brza memorija  Kada procesor zahteva podatke iz RAM memorije oni se kopiraju u keš memoriju. Sledeći put procesor traži prvo podatke u keš memoriji, i ako ih nema kopira ih iz RAM-a u keš, tako da se u keš memoriji nalaze oni podaci koji se najčešće koriste. Keš memorija se koristi za ubrzavanje pristupa RAM memoriji, a samim tim i za
ubrzavanje rada računara. Na ovaj način procesor ne gubi vreme čekajući da dobije podatke iz RAM memorije.Kapacitet keš memorije je 256-512 KB, i više.  U novijim procesorima se javlja ova vrsta memorije u nekoliko nivoa L1, L2 L3 koji rade na različitim radnim taktovima, a samim tim i brzinama. 
**Baferi (Buffers)**
 Baferi (Buffers) su delovi RAM memorije koje neki programi alociraju za svoje potrebe. Jedna od čestih primena je prilikom ulaza i izlaza podataka. Na primer, ako računar ne može dovoljno brzo da obrađuje podatke koji mu se dostavljaju, oni se privremeno skladište u bafer dok ne stignu na obradu, u cilju uštede procesorskog vremena.
