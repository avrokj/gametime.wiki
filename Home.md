## Analüüs
Kliendiga ühise laua taga arutades selgitati välja kliendi soovid ja vastavalt sellele hakati otsima vajaminevat tehnoloogiat, mille abil luua kliendi vajadusi rahuldav lahendus. Vana tabloo suutis näidata korraga ainult ühe meeskonna punkte. See oli liiga suur ja raske trennides kaasas kandmiseks ja patareide vahetamine oli tülikas. Samuti soovis klient, et mängudest jääks maha logi, mida saaks hiljem analüüsida ja mille põhjal on võimalik teha statistikat ja kokkuvõtteid hooaja lõpus. Logi peaks sisaldama meeskondade koosseise ja iga mängija poolt visatud punktide ja pealevisete arvu.


## Kes on veebilehe sihtgrupp?
Treeningrühmad, võistkonnad, klubid, sportlased - näha jooksvaöt tulemusi ja hiljem analüüsida.
Asjaarmastajad, sõbrad, vanemad ja diivanisportlased - soov näha tulemusi.

## Mis on eesmärk?
Mängu seisude online sisestamine ja kuvamine ning hilisem analüüsimine läbi statistika.

## Mida soovitakse kuvada?
Taskutablool: Mängu skoori ja kui ei ole jooksvat mängu siis, kellaaega ja temperatuuri.
Veebirakenduses: Jooksvad, olnud ja tulevasi mänge, koos statistikaga. 


## Milline funktsionaalsus loodaval kodulehel peaks olema?
Võimalikult lihtne näha skoori ja sisestada tulemusi. Ja läbi sisestuse koguks andmeid statistika jaoks.


## Milline peaks olema disain?
Sõbralik, võimalikult lihtne nii valges kui ka pimedas.


## Tehnilised vajadused

Tasku tabloo on elektrooniline seade, millega saab kuvada temperatuuri, kellaaega ja mängu skoori. Seda saab juhtida veebirakendusest: mobiiltelefonist, tahvelarvutist või sülearvutist jms.

Tabloo ekraaniks on neli seitsme segmendiga punast valgusdiood-näidikut, mida kasutatakse numbrite ja sümbolite kuvamiseks.
Tabloo vajab pidevat internetiühendust, et saada uusi andmeid ja neid ekraanil kuvada. Selle lahenduseks sai paigaldatud Wi-Fi moodul. Wi-Fi ühenduse puudumisel kuvab tabloo kellaaega. Temperatuuri kuvab esimesed kümme sekundit, selle aja jooksul ühendab tabloo end juhtmevabasse võrku ja teeb rakendusliidese _(API)_ päringu ja hakkab näitama kas mängu tulemust või temperatuuri.
Kasutajaliidese kodulehe aadress on gametime.ee. Sealt saab hallata oma meeskonda, luua uusi mänge ja üritusi, muuta mängu tulemust ja vaadata statistikat juba toimunud mängude kohta.

Tabloo küsib andmebaasist infot, mida kuvada kindla ajavahemiku järel, et tagada teabe ajakohasus. Punktide seis uuendatakse vaikimisi iga kümne sekundi tagant. Kellaaeg sünkroniseeritakse iga viieteistkümne minuti tagant. Temperatuuri mõõtmine toimub reaalajas.


### Hilisemad lisad
Võimalus teha kodune seade tablooks.
Statistika kuvamine.
Leht vähemalt kahekeelne (EE ja EN).
Turniiride võimekus.

