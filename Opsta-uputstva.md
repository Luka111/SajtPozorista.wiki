Prvi commit Faze 5 predstavlja skelet aplikacije. Zamisljeno je da se nad ovim skeletom nadograde sve dogovorene funkcionalnosti. **Uradite Clone** i trebalo bi da sve sto ste do sada radili lako uklopite kada procitate ovo uputstvo.<br/><br/>\*Svaki sledeci put pre nego sto krenete bilo sta da radite obavezno **uradite Pull** da budete sigurni da radite sa najsvezijim podacima.<br/>
***
Skelet ukljucuje:<br/>
1. **Registraciju**<br/>
2. **Login**<br/>
3. **Vesti** - Kompletan primer svih operacija (Create, Read, Update, Delete) nad jednom vrstom sadrzaja<br/>
***
_Par reci o arhitekturi i dizajnu softvera_
***
Aplikacija predstavlja standarni Codeigniter MVC sablon uz par nadogradnji:<br/>
* Primetice te da su svi Kontroleri izvedeni iz klase Base. To je ucinjeno iz razloga sablonizacije: svi kontroleri imaju neke funkcionalosti koje su identicne (prikazivanje header-a, menu-a, footer-a - **Sablonska metoda _View_**), kao i neke funkcionalnosti koje sve moraju da implementiraju na njima svojstven nacin (prikazivanje nekog sadrzaja - **apstraktna funkcija _Obrada_**). Obratite paznju da sablonska metoda View poziva u sebi funkciju Obrada.<br/><br/>
* **U klasi Base se cuva Rola korisnika ($userRole)**. Iako je ona dostupna globalno (session) ovo je ucinjeno iz razloga nepostojanja session-a (neregistrovani korisnik). U tom slucaju je Rola "neregistrovan". Ovim je izbegnuto da se svaki put proverava da li je korisnik ulogovan.<br/><br/>
* Postoje odredjeni view-ovi koji se razlicito prikazuju u zavisnosti od Role (npr. Menu je razlicit za neregistrovanog korisnika i za Moderatora/Administratora...). Ovo je reseno tako sto **postoje razliciti folderi za sve role (views/templates/\<Ime_Role\>) a u svakom od ovih foldera se nalaze fajlovi sa ISTIM NAZIVOM** (menu.php se nalazi i u folderu "neregistrovan" i u folderu "admin").<br/><br/>
* Za hiperlinkove nije koriscena globalna funkcija anchor vec je napravljena funkcija **route_url** (helpers/utility_helper.php). Ova funkcija na osnovni URL dodaje zeljeni link.<br/><br/>Primer: (**route_url('vesti/view') -> http://localhost/SajtPozorista/index.php/vesti/view**)<br/><br/> Ovo je ucinjeno iz razloga moguce promene osnovnog URL (npr. izbacivanje index.php iz svakog linka)<br/><br/>
* JS,CSS,Image fajlovima (assets) se pristupa preko helper funkcije **asset_url** (helpers/utility_helper.php). Ova funkcija trazi odredjeni fajl na fiksnom mestu (trenutno se ovi fajlovi cuvaju u root-u - SajtPozorista/assets/css, SajtPozorista/assets/js, SajtPozorista/assets/img).<br/><br/>Primer: **asset_url('img/pozadina.jpg') -> http://localhost/SajtPozorista/assets/img/pozadina.jpg**<br/><br/>
* Provera role se vrsi pomocu helper funkcije **checkPermission** (helpers/utility_helper.php).<br/>Funkcija prima 2 parametra - **_$allowed_** i **_$role_**:<br/>**_$allowed_** predstavlja niz rola (string)<br/>**_$role_** predstavlja rolu za koju se proverava dozvola.<br/>Funkcija vraca TRUE ako se $role nalazi u $allowed, u suprotnom FALSE.<br/><br/>Primer: **checkPermission(array('admin','moderator'),'registrovan') -> FALSE**

***
_Par reci o uploadovanju slika na server_
***
* Obratiti paznju na to da forma koja sadrzi <input type="file"> mora da bude otvorena sa "**form_open_multipart('\<Ime_kontrolera\>/\<Ime_handler_funkcije\>')**", inace upload fajla nece biti moguc<br/><br/>
* Base klasa je dobila funkciju **loadUploadLibrary** kojoj se kao jedini argument prosledjuje zeljeni naziv foldera gde ce se smestati slike (relativan u odnosu na ./assets/img/) jer se sve slike cuvaju u posebnom folderu za odredjeni sadrzaj (npr za vesti ./assets/img/vesti/, poziva se loadUploadLibrary('vesti/')). Ova funkcija obezbedjuje konfigurisanje i ucitavanje CI 'upload' biblioteke, i ova funkcija se mora pozvati pre zeljenog uploadovanja.<br/><br/>
* Upload slike **NIJE** obavezan tako da se izvrsava sledeca provera - "**$_FILES['slika'] && ($_FILES['slika']['size'] > 0) && !$this->upload->do_upload('slika')**" (pretpostavlja se **\<input type="file" name="slika"\>**). Ovim proveravamo da li uopste postoji slika, i ako postoji da li upload nije uspeo (inace ce nam CI prijaviti gresku da nismo uploadovali sliku sto je dozvoljeno). CI ne obezbedjuje elegentanije resenje od ovoga.<br/><br/>
* **U bazi podataka se cuva samo naziv slike (a ne i relativna putanja do nje).**<br/><br/>