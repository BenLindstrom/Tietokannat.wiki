# Relaatiot
SQL-pohjaisissa tietokannoissa taulut liitetään toisiinsa relaatioiden avulla. Tämän tarkoituksena on varmistaa tietokanna tietojen järkevyys. Tästä käytetään nimitystä eheys (integrity). Tarkkaan ottaen taulujen yhteydessä puhutaan viite-eheydestä (referential integrity). Relaatiot syntyvät ns. normalisoinnin tuloksena  (normalization).

## Relaatiokaavion tulkinta
Relaatiot piirretään taulujen välille käyttäen vakiintunutta kuvaustapaa. Joissakin tietokannan hallintajärjestelmissä käytetään poikkeavia symboleita,
mutta niiden käytön oppii nopeasti, kun standardikuvaustapa on tuttu.

1. Yksi (pystyviiva)
2. Nolla (rengas)
3. Monta (haarukka)

![](https://github.com/BenLindstrom/Tietokannat/blob/main/docs/pictures/6_symbolitulkinta.png)


## Yksi-yhteen
Yksi-yhteen relaatio on sallittu, mutta tekee tietokannasta monimutkaisemman kuin olisin tarpeen. Seuraavassa kuvassa yksi-yhteen relaatio.

![Yksi-yhteen-relaatio](https://github.com/BenLindstrom/Tietokannat/blob/main/docs/pictures/1_yksi-yhteen-liitos.png)

> _Yhdellä asiakkaalla on yksi y-tunnus_

Relaatio poistetaan ja sijoitetaan viiteavaintaulun sarakkeet perusavaintauluun

![purettu-yksi-yhteen-liitos](https://github.com/BenLindstrom/Tietokannat/blob/main/docs/pictures/2_purettu-yksi-yhteen-liitos.png)

## Yksi-moneen
Tämä on relaatio, jota tavoitellaan. Esimerkiksi asiakkaalla on monta yhteyshenkilöä. Yhteyshenkilöiden tiedot sijoitetaat omaan tauluun ja rivit kytketään asiakkaaseen viiteavaimen (foreign key) avulla.

![yksi-moneen-liitos](https://github.com/BenLindstrom/Tietokannat/blob/main/docs/pictures/3_yksi-moneen-liitos.png)

> _Asiakkaalla on monta yhteyshenkilöä_

## monta-moneen
Monta-moneen-relaatio on kielletty. Se puretaan kahdeksi yksi-moneen-relaatioksi uuden taulun eli ns. välittävän käsitteen avulla.

![monta-moneen-relaatio](https://github.com/BenLindstrom/Tietokannat/blob/main/docs/pictures/4_monta-moneen-liitos.png)

Seuraavassa kuvassa on esimerkki relaation purkamisesta kahdeksi yksi-moneen relaatioksi:

![Välittäväkäsite](https://github.com/BenLindstrom/Tietokannat/blob/main/docs/pictures/5_valittavakasite.png)

## liitokset

Kun tietokannasta halutaan tehdä kyselyitä (query), on oikean tulosjoukon (result set) saamiseksi kerrottava, millä tavalla taulut liittyvät toisiinsa. Joissakin tietokannan hallintajärjestelmissä relaatioiden perusteella tehdään automaattisesti liitokset eri taulujen välille. Useimmissa tapauksissa ohjelmoija, joka kirjoittaa kyselyä, joutuu määrittelemään liitosehdot käsin vastaamaan käsitemallin relaatioita. Perusliitostyypit ilmenevät seuraavasta taulukosta:

| Liitos | Käyttötarkoitus | 
|---|---| Sisäliitos  (inner join) | tulosjoukkoon tulevat ne rivit molemmista tauluista, joissa hakukriteeri on sama Ulkoliitos (outer join) | tulosjoukkoon tulee toisesta taulusta kaikki rivit ja toisesta joukosta ne, joissa hakukriteeri on sama Luonnollinen liitos (natural join) | kuten sisäliitos, mutta kriteerejä ei tarvitse kirjoittaa  ## Sisäliitos Yleisin ja tärkein taulujen välinen liitos. Tulosjoukkoon tulevat vain ne rivit, missä määriteltyjen sarakkeiden arvot ovat samat. Seuraavassa koodikatkelmassa on esimerkki vuokraustietokannasta:









