###  Pagrindinės komandos

`/afk` - nestovėti ilgiau kaip 20 min.

`/am` - administracijos meniu su įvairiomis komandomis.

`/invsee <nick>` - patikrinti žaidėjo inventorių. (`/invsee Justas27`)

`/tphere <nick>` - teleportuoti žaidėją pas save. (`/tphere Justas27`)

`/vanish` arba `/v` - žaidėjams esi nematomas. Stengtis neviršyti 20 minučių vanish režime.

`/invisibility`, `/invis` - uždės invisibility efektą, todėl matysis nick TAB sąraše ir žaidėjai galės jums rašyti.

`/alts`, `/dupeip` - parodys žaidėjo paskyras, jų būseną.

`/history` - parodys žaidėjo užblokavimų, įspėjimų ir išmetimų istoriją, atitinkamai pagal komandą.

`/ranged` - viso serverio žinučių matymo įjungimas/išjungimas.

`/socialspy` - /msg (privačių) žinučių matymas.

`/f chatspy` - frakcijų žinučių matymas.

`/ipreport` - rodo žmonių paskyras ir jų alt'us.

`/phase` - spectator rėžimas 5 sekundėms. 

`/spawn <žaidėjas>` - nuteleportuoti žaidėją į pasaulio pradžią.

`/report list` - peržiūrėti pranešimų sąrašą.

[CoreProtect](https://github.com/M0diis/MCSlime.LT-Issue-Tracker/wiki/CoreProtect-pagrindai) informacija.

***

### Rezidencijos ir /resadmin

`/resadmin` - priėjimas prie kitų žmonių rezidencijų, išskirtinių nustatymų.

`/resadmin` naudoja tik pagalbos, todėl rezidencijos **neatiduodame** ir **neparduodame**.

`/resdiff <rezidencija1> <rezidencija2>` - parodo sukūrimo skirtumą tarp dviejų rezidencijų.

> Pastebėjus, kad žaidėjas rezidencijoje turi fly ar ji didesnė negu 50x50 ir t.t., pagalba, kuri pakeitė rezidencijos nustatymus gauna įspėjimą.

***

### „Cheat“ patikros

`/chp {nick} -f` - parašys patikros žinutę ir užšaldys žaidėją (-f naudojamas užšaldyti žaidėją, kad jis nepabėgtų) (`/chp M0dii -f`)
Komanda taip pat nusiunčia žaidėjui jūsų discord tag ir, jeigu žaidėjas turi susietą paskyra, jums atsiunčia žaidėjo discord.

`/freeze` - užšaldyti/atšaldyti žaidėją.

`/xraycheck <nick> <laikas>` - patikrinti neseniai iškastas iškasenas. (`/xraycheck Justas27 24h`)

> **Atsijungimas per patikrą** - užblokavimas visam laikui.  
> **Patikros atsisakymas** - užblokavimas visam laikui. t.y. įrodymų nesiuntimas, nepridėjimas prie discord per duotą laiką (5 minutės), ignoravimas.  
> **Prisipažinimas patikros metu** - sumažinama bausmė, kai prisipažįsta, kad padarė nusižengimą.  

***

### Bausmių suteikimo komandos

`/ban <žaidėjas> <laikas> <priežastis>` - žaidėjo užblokavimas. (`/ban Justas27 14d Cheats`)

`/ipban <nick> <laikas> <priežastis>` - žaidėjo IP adreso užblokavimas. (`/ipban Justas27 14d Cheats. 3 užblokuotos paskyros per 24 valandas`)

`/kick <žaidėjas> <priežastis>` - žaidėjo išmetimas iš serverio.  (`/kick Justas27 administracijos darbo trukdymas`)

`/unban <nick>` - žaidėjo atblokavimas. (`/unban Justas27`)

> Norėdami užblokuoti žaidėją visam laikui, rašydami komandą praleiskite `<laikas>` laukelį.  
> **IP Ban (14 d.) naudojame, kai užblokuojamos 3 ar daugiau žaidėjo paskyrų per 24 valandas arba jau yra užblokuotos 5+ paskyros.**  
> Pridėjus `-s` (silent) prie komandos (`/ban Justas27 Cheats -s`), žaidėjai nematys pranešimo pokalbių lange.  

### Pagrindinės bausmės

Visas bausmes galit rasti [forume](https://mcslime.lt/topic/5-pagrindinės-serverio-taisyklės/).

Kilus klausimams kreiptis į **Vyr. Pagalbą** arba kitus administracijos narius.

### Patikra

Patikras žaidėjams daryti tik esant įtarimui ir nepraėjus daugiau nei 12 val.
Patikros metu, esant reikalui, leidžiama tikrinti žaidimo failus ir pačio žaidimo vaizdą.

#### Kaip rasti „Vape Client“

Pačiame launcheryje jokios informacijos rasti neįmanoma, jeigu modifikacijos yra išjungtos.
T.y. nei logai, nei f3, nei laucherio išjungimas ir įjungimas nerodys.

Kaip rasti?
1. Žaidėjas žaidžia su „Forge“ arba „ForgeOptifine“ https://prnt.sc/wG6G6IyUeoOb  
![image](https://user-images.githubusercontent.com/53468997/168168109-861e1050-6607-4f2d-9954-b154abfda19a.png)

2. Atsidaryti „Task Manager“ (https://prnt.sc/4zNMCnKKL4sQ)  
![image](https://user-images.githubusercontent.com/53468997/168168268-cca88fcc-e10a-4d74-bb52-f06917c51929.png)

3. Rikiuoti pagal „GPU Engine“.  
![image](https://user-images.githubusercontent.com/53468997/168168443-29eb6875-1283-421c-9ff3-403a4247aecc.png)

4. Susirasti įtartinus `.exe`. (Tiek tarp „Task Manager“, tiek atsisiuntimuose) Pvz. „ekSTqNTE“. Dažniausiai būna panašus pavadinimai su ivairiomis didžiosiomis ir/ar mažosiomis raidėmis. (Žaidėjas gali pervadinti)  
![image](https://user-images.githubusercontent.com/53468997/168168682-05791fb4-735c-4c3b-9fdf-50e12cb2fa03.png)

5. Išskleisti įtartino failo sąrašą.  
![image](https://user-images.githubusercontent.com/53468997/168168983-cac49726-5bd8-4cd6-9012-30b54e335f56.png)

Jeigu jūsų rezultatai panašūs - žaidėjas gali būti blokuojamas.

> „Vape Client“ išjungti pilnai neįmanoma ir žaidimas iš kart nulūžta. (https://prnt.sc/36lqZEl0CuY-)