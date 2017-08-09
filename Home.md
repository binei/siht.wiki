Aplikacija je dokaj preprosta. Najprej je potrebno zagnati dokument z imenom:db.php le ta bo ustvaril podatkovno bazo, ki jo aplikacija potrebuje za delovanje. 
povsod kjer se uporablja baza je tudi potrebno prilagoditi naslednje vrstice:

- $servername = getenv('IP');
- $username = getenv('C9_USER');
- $password = "";
- $database = "c9";
- $dbport = 3306;

na bazo, ki jo želite uporabljati.te podatke potrebujejo: druga.php, db.php, savekviz.php,izpisi.php,ocenikviz.php.

Na prvi strani (hello-world.php) izdelate svoj kviz, pogledate v bazo kakšen je ID_KVIZA ter v druga.php v 333 vrstici spremenljivki $kvizID nastavite vrednost, ki pripada kvizu, ki ga želite objaviti.
Sama grafika kviza se lahko spreminja, pomembno je le ,da imajo polja, v katere se katera se kasneje avtomatsko izpise kviz pravilne ID-je.

ID-ji, ki jih mora imeti html dokument, v katerih se nahaja vas kviz:
- #naslov – je polje v katerem se bo pojavilo ime vašega kviza
- #krogci – tukaj se ustvari toliko elementov s številkami, kot je vprašanj in sicer v predelu kjer je pasica
- #vprasaj – tukaj se izpise vase vprašanje
- #moznost – tukaj se izpišejo možni odgovori za zgornje vprašanje (s pripadajočimi gumbi)

Kviz mora prav tako vsebovati tri gumbe in sicer moraj biti to gumbi z ID-ji:
- #naprej
- #nazaj
vsi ti gumbi se avtomatsko omogočajo in onemogočajo glede na stran na kateri se nahajamo, prav tako uporabnik ne mora kviza zaključiti, preden odgovori na vsa vprašanja.
-#vnosvsajenega  naj bo paragraf, ki bo uporabnika sproti obveščal o vseh sprotnih stvareh ki jih mora vedeti (vedno je potrebno izbrati vsaj en odgovor, kviz morate rešiti v celoti, ipd).

Ko se kviz zaključi, uporabnika preusmeri na stran ocenikviz.php, kjer se mu izpiše število osvojenih točk. 
za izdelavo potrebujete cisto vse datoteke, za samo delovanje pa lahko (in je tudi zaželjeno) izbrišete odvečne datoteki in sicer:
- hello-world.php
- skripta.js
- savekviz.php

Kviz pa se lahko priredi tudi v drugačne oblike, se spremeni barve, zamenja slike, itd. pomembno je le, da imajo polja prave ID-je saj bo le tako skripta (skripta22.js) delovala pravilno in le tako bo kviz deloval. Za kakšne večje spremembe npr. odgovore spremeniti iz radio button-ov v navadne gumbe… pa so potrebni nekoliko večji popravki tudi v skripti.
V sami kodi je tudi nekaj skritih ( zakomentiranih ) gumbov, za katere obstajajo funkcije, ki npr. izpišejo vsa vprašanja tega kviza v konzolo, ali pa preverijo število zbranih točk itd. Načeloma te gumbi niso mišljeni za prikaz končnemu uporabniku temveč le za olajšanje dela pri spreminjanju ali popravljanju kode.

na zadnji strani (ocenikviz.php) sem dodal tudi 4 polja ime, priimek, email in telefon, ki zaenkrat se nimajo funkcije, vendar bodo v prihodnje sluzila temu, da se tistemu,ki je resil kviz njegov rezultat posreduje na email naslov.
