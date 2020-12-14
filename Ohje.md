# Ohje opettajan näkymän käyttöön

Opettajan näkymän osoite on  [https://ilmo.herokuapp.com/#/courses](https://ilmo.herokuapp.com/#/courses)
toistaiseksi opettajan näkymän pääsee kuka tahansa oikean osoitteen arvaamalla. Yksittäisen kurssin tietoihin pääsee kuitenkin ainoastaan oikean käyttäjätunnuksen ja salasanan syöttämällä.

Opettajan näkymä listaa olemassaolevat kurssit sekä tarjoaa mahdollisuuden uuden kurssin luomiseen:

![kuva](https://www.evernote.com/shard/s417/sh/2ca61c7e-8a61-4b4a-afb0-52cce70b34f2/4586f77d1eaa37e1cc66beb73db284c4/res/1940cfc7-b15f-4914-b710-b8b4309db710/skitch.png?resizeSmall&width=832)

## Olemassaolevan kurssin sivu

Olemassaolevan kurssin sivulle pääsee klikkaamalla kurssin nimeä opettajan näkymässä. 

Sivulle mentäessä kysytään käyttäjätunnusta ja salasanaa.

Seuraavassa esimerkkinä kevään 2014 seminaarikurssin sivu:
 
![kuva](https://www.evernote.com/shard/s417/sh/aeb11b35-bd8f-40e2-acf0-010c8a889071/618c27dce2b8521c2e98330918651099/res/960a5519-72ac-4bc1-a3d3-4d5a5b7c0922/skitch.png?resizeSmall&width=832)

Kurssin näkymä sisältää 4 toiminnallisuutta. 

* Osallistujien listaaminen
* Luentojen tiedot ja uuden luennon luominen
* Yksittäisen opiskelijan ilmoittaminen kurssille
* Opiskelijoiden ilmoittaminen WebOodi-excelin avulla

Oletusarvoisesti mikään "toiminto" ei ole näkyvillä, toiminnot aktivoituvat toiminnon nimeä klikkaamalla.

### Osallistujien lista

Kurssille ilmoitettujen osallistujien listalle päästään klikkaamalla harmaassa laatikossa olevaa tekstiä “Participants”. 
Laatikko laajenee klikattaessa osallistujien aakkostetuksi listaksi:

![kuva](https://www.evernote.com/shard/s417/sh/c8902380-37db-4cf8-b38c-d4e3dd6dae7e/edd749399f5acf32cbf37c715cdae7e5/res/666460a6-c519-48b1-a3cd-34962480721a/skitch.png?resizeSmall&width=832)

Opiskelijan rekisteröityessä luennolle, tulee luentoa vastaavaan sarakkeeseen X, viimeinen sarake kertoo läsnäolojen summan.

Oletusarvoisesti näkymällä näytetään kaikki kurssille lisätyt opiskelijat. Laittamalla rasti kohtaan "show only students who have been present" saadaan lista rajoitettua niihin opiskelijoihin jotka ovat olleet läsnä vähintään kerran:

![kuva](https://www.evernote.com/shard/s417/sh/1ae0dec3-21a2-4cdb-98bc-7d54b89a4f25/392910ca57390ce20fe2f56e799a75e2/res/3721b0d4-3d2c-4494-b07c-70c27ef36664/skitch.png) 

Klikkaamalla tekstiä "Participants" uudelleen, opiskelijoiden lista piilottuu.

### Luentojen lista

Luentojen listalle (ja uuden luennon luomistoimintoon) pääsee klikkaamalla harmaassa laatikossa olevaa tekstiä "Lectures".
 
Laatikko laajenee klikattaessa seuraavasti:

![kuva](https://www.evernote.com/shard/s417/sh/e7847ba4-d84f-48cf-bec0-069a7d987e26/dce34f1cee8019f555b03b072b56fe01/res/9e943648-0309-4883-b953-3e59be3fa3b1/skitch.png?resizeSmall&width=832)

Jos luento on merkitty _seminaariksi_, liittyy tilaisuuteen puhuja, opponentti ja puheenjohtaja.

### Luennon sivu

Klikkaamalla luennon päivämäärää avautuu yksittäisen luennon sivu:

![kuva](https://www.evernote.com/shard/s417/sh/7399694b-23a3-4a55-8bc0-96ab9b413c4d/6182333271d2bf8bc8bb83090dc5f8a4/res/bafa7cf1-bb25-402f-9dc3-1bb3e7382243/skitch.png?resizeSmall&width=832)

Yksittäisen luennon sivulla on lista luennolle ilmoittautuneista opiskelijoisa. Lista päivittyy automaattisesti sitä mukaa kuin opiskelijat ilmottautuvat luennolle.

Luenon sivun alalaidassa on kolme nappia:

![kuva](https://www.evernote.com/shard/s417/sh/969349a6-cbb6-44f4-bc71-9734194ebc0f/ad65e97c995c9c11c36670ae34e00b0b/res/b9d3a799-7067-4e92-b9d8-01af4bb6fc58/skitch.png?resizeSmall&width=832)

Näistä vasemmalla oleva (to course page) vie takaisin kurssin sivulle.

Keskimäinen (to registration page) vie sivulle, jonka kautta opettaja voi milloin tahansa ilmoitta (esim. ilmoittautumisen unohtaneita) opiskelijoita luennolla läsnäolleeksi.

Linkeistä oikeanpuolimmainen avaa näkymän, joka mahdollistaa luennon tietojen muokkaamisen. Näkymä on samanlainen kuin seuraavassa esiteltävä uuden luennon luomisnäkymä.

### Luennon luominen

Kurssin sivulla, luentojen näkymän toiminnon "Lectures" laajennettuna ollessa on mahdollisuus myös uusien luentojen ja seminaaritilaisuuksien luomiseen:

![kuva](https://www.evernote.com/shard/s417/sh/eef1320e-4a31-4774-83d9-7cbe30195618/0322969aa9eb966cea4472819c46eea4/res/cd953086-80ba-492c-9617-9ead8ca9d425/skitch.png?resizeSmall&width=832)

Klikattaessa tekstiä “Create a new...” avautuu luennon/seminaaritilaisuuden luomiseen tarkoitettu näkymä:

![](https://github.com/mluukkai/mm-ilmo/raw/master/img/lecture-creation.png)
Päivämäärä ja kellonaika on toistaiseksi annettava “amerikkalaisessa” formaatissa yyyy-mm-dd eli esim syyskuun 1 vuonna 2017 annettaisiin muodossa 2017-09-01

Näkymän kautta voidaan myös määritellä tilaisuus seminaariksi klikkaamalla nuolen osoittamasta valinnasta.

### esitelmöijän, opponentin ja puheenjohtajan lisääminen seminaarin

Jos tilaisuus on seminaari, on tilaisuudelle mahdollista määritellä "henkilökunta" eli esitelmöijä (speaker), opponentti ja puheenjohtaja.

Kun tilaisuus on määritelty seminaariksi, avautuu mahdollisuus seminaarihenkilökunnan lisäämiseen:

![](https://github.com/mluukkai/mm-ilmo/raw/master/img/seminar-creation1.png)

Seminaarihenkilökuntaan kuuluvat voivat olla joko kurssille rekisteröityjä opiskelijoita tai kurssille rekisteröimättömiä henkilöitä. Tietojen syöttäminen alotetaan valitsemalla kumpaan kategoriaan määriteltävä henkilö kuuluu. 

Seuraavassa on määritelty, että esitelmöijä (speaker) on opiskelija:

![](https://github.com/mluukkai/mm-ilmo/raw/master/img/seminar-creation2.png)

Kun hakukenttän kirjoitetaan riittävä määrä kirjaimia opiskelijan nimestä, tulee nimi valittavaksi painamalla "select as speaker"-painiketta.

Seuraavassa puheenjohtajaksi lisätään kurssille rekisteröimätön henkilö:

![](https://github.com/mluukkai/mm-ilmo/raw/master/img/seminar-creation3a.png)

tässä tapauksessa henkilön nimi kirjoitetaan kokonaisuudessaan kenttään ja tallennetaan painamalla "add as chair"-painiketta.

Jos seminaarihenkilökuntaa ei vielä tiedetä kokonaisuudessaan tilaisuutta luotaessa, voidaan puuttuva henkilö lisätä myöhemmin [luennon sivun](https://github.com/mluukkai/mm-ilmo/wiki/Ohje#luennon-sivu) kautta.

Määriteltyjä henkilöitä on myös mahdollista vaihtaa sekä luomissivulla että luennon sivun näkymästä painamalla henkilön kohdalla olevaa "change"-painiketta.

### Opiskelijoiden lisääminen kurssille

Opiskelijoiden lisääminen tapahtuu pääsääntöisesti toiminnon kurssisivun toiminnon "Import students from WebOodi excel" avulla. 

Ensin talletetaan oodista saatava ilmottautuneiden excel-muotoinen lista tietokoneelle.

Klikatessa toiminnon nimeä avautuu näkymä jossa on 2 nappia, harmaa "choose files" ja sinen "Upload". 

Painamalla "choose files"-nappia avautuu näkymä tietokoneen tiedostovalitsimeen. Näkymä on eri käyttöjärjestelmillä hieman erilainen. Seuraavassa kuva Macin näkymästä:

![koe](https://www.evernote.com/shard/s417/sh/f9da59c2-4293-4c8c-8a37-cd15f43fa868/5efcb3230191792f386a25b11e2c6ae6/res/766c2487-26ff-4158-9a5f-fe85b5e449b9/skitch.png?resizeSmall&width=832)

Näkymän kautta navigoidaan kansioon, jonne oodista saatu opiskelijalista on talletettuna. Klikataan tiedoston nimeä ja painetaan nappia "Open".

Tiedoton valinnan jälkeen palataan kurssin näkymään. Valitun tiedoston nimi näkyy nyt napin "choose file" oikealla puolella: 

![kuva](https://www.evernote.com/shard/s417/sh/3cc5ebfe-4109-4c3c-ba4d-304b0d3cbe8d/3af9a7e448a5960c3f4d149c4c22fccc/res/fceb6bc0-fa2e-4d73-9776-437eb41ed701/skitch.png?resizeSmall&width=832)

Painettaessa "Upload" excel-tiedostossa olevat opiskelijat rekisteröityvät kurssille.

Jos tiedosto sisältää jo kurssille aiemmin rekisteröityjä opiskelijoita, jätetään nämä huomioimatta. Jos opiskelijoiden listan sisältämä excel-tedosto päivittyy, voi tiedoston "uploadata" uudelleen, ja ainoastaan uudet exceliin lisätyt opiskelijat liitetään kurssille, "päällekkäisilmoittautumisia" ei siis tapahdu.

### Yksittäisen opiskelijan lisääminen kurssille

Opiskelijoita voi lisätä kurssille myös yksittäin toiminnon "Register a student" kautta:

![kuva](https://www.evernote.com/shard/s417/sh/a60cd5aa-ac70-4437-b683-5fdc215d8451/c015f37eed07f4ee6c43cf4d5a4bc9ef/res/36e4bff1-70c2-4064-97b9-e7d0345ae35c/skitch.png?resizeSmall&width=832)

Opiskelijanumero tulee syöttää ilman etunollaa. 

## Uuden kurssin luominen

Uuden kurssin luominen tapahtuu kaikkien kurssien sivun [https://ilmo.herokuapp.com/#/courses](https://ilmo.herokuapp.com/#/courses) kautta, laajentamalla näkymä "create a new course", syöttämällä kurssin tiedot ja painamalla "create":

![kuva](https://www.evernote.com/shard/s417/sh/22286805-9e11-454f-af39-d7fbe701c9b1/24027180a2d8259b3e2fabc274bae8c9/res/f8d98718-6015-459f-9493-81a50fc57599/skitch.png?resizeSmall&width=832)

# Ohje opiskelijan näkymän käyttöön

Opiskelijan ilmoittautumisnäkymään pääsee menemällä osoitteeseen [http://ilmo.herokuapp.com/](http://ilmo.herokuapp.com/) ja valitsemalla kurssin.

Opiskelijoille voidaan myös antaa kurssin ilmoittautumissivun suora osoite. Esim. "AGTEK-seminaarit 2014-2015" suora osoite on [http://ilmo.herokuapp.com/#/courses/53df516d0f102502003e975f/register](http://ilmo.herokuapp.com/#/courses/53df516d0f102502003e975f/register). Suorat osoitteet ovat ikävän pitkiä. [Tinyurl](http://tinyurl.com/)-sivuston avulla on kuitenkin helppo luoda vaihtoehtoiset, ihmisystävällisemmässä muodossa olevat osoitteet.

Opiskelijan näkymä on yksinkertainen:

![kuva](https://www.evernote.com/shard/s417/sh/7c219898-b5e7-40a0-abdf-226e5de72b1f/84decc29b946910b581a2f1953612c47/res/4dae47aa-bf91-4711-9f87-c3218d309a4a/skitch.png?resizeSmall&width=832)

Kirjoitettaessa nimeä kohtaan "start typing..." tulee hänen nimensä jossain vaiheessa ruudulle, jos opiskelija on ilmoittautunut kurssille: 

![kuva](https://www.evernote.com/shard/s417/sh/87e57da4-e425-476f-b8bd-8eab196708ed/9eb7b0f268a14ec6772edef41e683e53/res/35793110-ad57-4ebd-a62c-171521f5485f/skitch.png?resizeSmall&width=832)

Painamalla "register" opiskelija merkitään läsnäolleeksi.

Opiskelija voi kirjoittaa nimensä joko aloittaen etu- tai sukunimellä. Esim. 

Josjärjestelmä ei tunne opiskelijaa, eli häntä ei ole ilmoitettu kurssille läsnäolleeksi, voi opiskelija lisätä tietonsa kurssille klikkaamalla "If your name is not found, click here":

![kuva](https://www.evernote.com/shard/s417/sh/e638ce8a-dd44-4cc6-a8d4-530da3cfe7cb/82348f25531c9178ae67ebf210f232c1/res/2f028548-2351-498f-8ff4-847ce4d5e4ba/skitch.png?resizeSmall&width=832)

Opiskelija syöttää tietonsa avautuvaan lomakkeeseen:

![kuva](https://www.evernote.com/shard/s417/sh/0b185f49-02c7-4688-b56b-bc4a8ecc5335/7e476f7a6cf696b036b793068acea10e/res/25b69a88-91a6-41f5-8dc9-f008adf2346c/skitch.png?resizeSmall&width=832)

Klikkaamalla "register"-nappia, opiskelijan tiedot tallettuvat kurssille ja hänet myös merkitään ilmoittautuneeksi luennolle. Seuraavalla kerralla opiskelija pystyy siis ilmoittautumaan "normaalilla" tavalla.