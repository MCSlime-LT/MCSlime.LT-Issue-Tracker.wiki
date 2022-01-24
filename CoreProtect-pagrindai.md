# CoreProtect pagrindai
***


## Pagrindinės komandos:

`/co inspect (/co i)`

`/co lookup (/co l)`

`/co near (/co near)`

***

`/co inspect (/co i)`

Įsijungę CoreProtect funkciją „inspect“ galėsite pažiūrėti kokius blokus žaidėjas griovė, statė, ką įdėjo ar išėmė iš skrynių, ką rašė ant sign, kokius mygtukus, duris, trapdoor’s naudojo.

Suvedus `/co i` komandą jums nebeleis griauti blokų, nes su pelės kairiuoju ir dešiniuoju mygtuku jūs „tirsit“ blokus. 

**Kairysis pelės mygtukas:** 

* Paspaudus ant bloko matysite kas padėjo bloką.

**Dešinysis pelės mygtukas:**

Tam, kad suprastumėte kaip veikia tyrimas su dešiniu pelės mygtuku reikia įsivaizduoti, kad statot bloką, o ten kur pasideda įsivaizduojamas blokas yra gaunama informacija.

* Paspaudus bloką bus rodoma kas padėjo ar išgriovė bloką

* Padėjus bloką į bloką (smėlį padėjus į vandenį) rodys kas papylė vandenį ar lavą

* Paspaudus ant durų, mygtuko, svirties, chesto ir t.t., rodys kas naudojo tą bloką


Įjungti ir išjungti „inspect“ rėžimą reikia su `/co i`

***

`/co near`

Panaudojus `/co near` komandą, pamatysite viską, kas įvyko aplink jus **5 blokų** atstumu.

***

## `/co lookup (/co l)`

Turbūt pati sudėtingiausia, bet naudingiausia CoreProtect funkcija. Naudoti dažnai netenka, bet prireikus - naudinga.

Naudojant `/co lookup` komandą yra labai daug pasirinkimų, bet kiti, mums (Pagalboms), nereikalingi, todėl aprašysiu tik dažniausiai naudojamus.

**Komandos naudojimas:**

`/co l user:<nick> action:<action> time:<time>`

`/co l user:Justas27 action:+item time:1h` - parodys kokius daiktus žaidėjas paėmė per paskutinę valandą, o pakeitus komandą į -item, rodys kokius daiktus išmetė per paskutinę valandą.

`/co l Justas27 action:+block time:1h` - parodys kokius blokus žaidėjas paėmė per paskutinę valandą, o pakeitus komandą į -block, rodys kokius blokus žaidėjas išmetė per paskutinę valandą.


## Pagrindiniai `/co l` parametrai ir jų aprašymai:

**_user:<nick> (u:<nick>)_**

Galite pasirinkti vieną arba kelis žaidėjus. Pvz.: _u:Justas27_ arba _u:Justas27,Beqnoi_

***

**_action:<action> (a:<action>)_**

`a:block` - parodys griautus ir statytus blokus

`a:-block` - parodys nugriautus blokus

`a:+block` - parodys pastatytus blokus

`a:chat` - parodys žinutes, kurias rašė žaidėjas.

`a:container` - parodys daiktus įdėtus ir išimtus iš skrynių ir t.t.

`a:-container` - parodys daiktus išimtus iš skrynių ir t.t.

`a:+container` - parodys daiktus įdėtus į skrynias ir t.t.

`a:item` - rodys daiktus išimtus ir įdėtus į container ir į inventory

`a:-item` - rodys daiktus išimtus iš container ir inventory

`a:+item` - rodys daiktus įdėtus į container ir inventory

`a:sign` - rodys žaidėjo padėtus ženklus ir tekstą, kurį parašė


***

**_time:<time> (t:<time>)_**

Galite pasirinkti laiką savaitėmis, dienomis, valandomis, minutėmis ir sekundėmis.

`t:1w` - viena savaitė

`t:1d` - viena diena

`t:1h` - viena valanda

`t:1m` - viena minutė

`t:1s` - viena sekundė

`t:2d12h` - dvi dienos ir dvylika valandų

`t:2.50h` - dvi su puse valandos

***

## Blokų ir objektų sąrašai:

https://coreprotect.net/wiki-blocks

https://coreprotect.net/wiki-entities

## Papildoma informacija:
`/co l <page>`

`/co l <page>:<lines>`

Dažniausiai atgal Gaunama informacija yra per kelis puslapius, o tam, kad nerašyti visalaik `/co l 2`, `/co l 3` ir eiti per puslapius galima naudoti `/l 1:co 15`. Panaudojus komandą pamatysite 15 eilučių teksto nuo pirmo puslapio, parašius `/co l 2:15`, parodys 15 eilučių nuo antro puslapio.

**Kartu su CoreProtect rekomenduojama naudoti** [Watson](https://www.curseforge.com/minecraft/mc-mods/watson)