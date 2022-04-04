### Automatinės taisyklės

Šioje skiltyje aprašytas automatinių taisyklių kūrimas. Apačioje pateikti keli pavyzdžiai kaip juos kurti.  
Juos kurti galima naudojant paprastą tekstą arba reguliarias išraiškas (RegEx).  

Naudojant automatines taisykles galima pakeisti esančias sistemos žinutes ir išsiųsti žaidėjui kitokią ar uždrausti rašyti tam tikrą tekstą.

> Reguliariom išraiškom mokintis rašyti galit naudoti įrankį https://regexr.com/.  
> Pamoka apie reguliarias išraiškas: https://xn--n-soa.lt/wiki/Regexp

**Operatoriai**:  
   
Galiojanti reguliarios išraiškos eilutė, atitinkanti pranešimą.
* `match <regex>`
  
Priskirti ID arba pavadinimą taisyklei. (Nebūtina)
* `id <number/string>`
  
Vykdyti toliau tik jeigu žaidėjas turi atitinkamą permission.
* `require perm <permission> [message]`
An optional parameter [message] is the no permission message.
Kitas nebūtinas parametras ([message]) yra custom „neturi tam leidimo“ žinutė.
  
Ignoruoti tam tikrą tekstą ar reguliarią išraišką. Galima atskirti kelis su `|`
* `ignore string <string/regex|anotherString..>`
  
If the rule triggers on specified event it will be ignored.
* `ignore event <chat/commands/signs/book|item>`
  
Permissionas, kurį ignoruot. 
* `ignore perm <permission>`
(Pvz. `group.gold` - taisyklė neveiks Gold grupės žaidėjams)
  
Žaidimo režimai, kuriuos ignoruoti. Galima atskirti kelis su `|`
* `ignore gamemode <survival/creative/adventure/spectator/0/1/2/3>`
  
If chat ignorer is enabled and a rule catches the message, players who ignore the set won't see the message.
* `ignore chatdisplay <setName>`  
  
Ignoruoti žaidėją jei jis yra nurodytam pasaulyje. Galima atskirti kelis su `|`
* `ignore world <world|anotherWorld>`

Prieš tikrinant išvalyti iš žinutės nurodytą tekstą ar reguliarią išraišką.
* `before strip <regex>`

Prieš tikrinant pakeisti iš žinutės nurodytą tekstą ar reguliarią išraišką į ką nors kitą.
* `before replace <regex> with <message>`

Tekstas, į kurį bus pakeistas **aptiktas** tekstas.
* `then replace <replacement|replacement2>`
Galima atskirti kelis su `|`, iš jų bus renkama atsitiktinai.

Tekstas, į kurį bus pakeistas **visas** tekstas.
* `then rewrite <message|message2>`
Galima atskirti kelis su `|`, iš jų bus renkama atsitiktinai.

(A message used to replace the whole checked message in the specified world only. 
* `then rewritein <world> <message>`
You can use this together with 'rewrite' as a fallback on other worlds. It is possible to add multiple operators in one rule for multiple worlds.

Atšaukti žaidėjo išsiųsta žinutę.
* `then deny` 

Komandas, kurias išsiųsti, kaip žaidėjas. Galima atskirti kelis su `|`
* `then command <command|command2|command3>`
Žaidėjo vardo placeholder: `{player}`

Komandas, kurias išsiųsti, kaip konsolė. Galima atskirti kelis su `|`
* `then console <command|command2|command3>`
Žaidėjo vardo placeholder: `{player}`

Komandos, kurios bus siunčiamos per visus serverius. Galima atskirti kelis su `|`
* `then bungeeconsole <command|command2|command3>`

Žinutė, kuri bus išsiųsta žaidėjui.
* `then warn <message>`
Galima atskirti tekstą į kelias eilutes su `|` arba `\n`.

Išmesti žaidėją. Priežastis nebūtina.
* `then kick [optionalReason]`

Pranešti žinutę visiems žaidėjams, kurie turi nurodytą permission. (Pvz. administracijai)
* `then notify <permission> <message>` 

Atiimti iš žaidėjo nurodytą kiekį pinigų.
* `then fine <amount>`

Sugroja nurodyta garsą žaidėjui.
* `then sound <bukkitSoundName>, <volume>, <pitch>`
Pvz. `then sound ENTITY_ARROW_HIT_PLAYER, 1.0, 0.1`

Parodyti „title“ žaidėjui. (Tekstą centre)
* `then title <title\nsubtitle>`

Parodyti „actionbar“ žinutę žaidėjui. (Tekstą prie hotbar)
* `then actionbar <message>`

Parodyti „bossbar“ žaidėjui. (Tekstą, kur rodomos boso gyvybės)
* `then bossbar <color> <style> <secondsToShow> <message>`

Išsaugoti žinutę `rules_log.txt` išraše.
* `then log`

Iškviesti tam tikro handerlio veiksmus.
* handle as <handler_name> 
Esami „handlers“: advertisement, swear, illegal

Papildinys palaiko reguliariųjų išraiškų fiksavimo grupes ir į jas galima kreiptis kituose operatoriuose su $<numeris>.  
Jei $1 nerodo svarbios informacijos, pabandykite naudoti $0.  
Taip pat turite pridėti prie grupės pirmąją reguliariosios išraiškos dalį.

**Pavyzdys**:
```
match ^/(pay) (.*) (\d)+(k|K)
then deny
then command $1 $2 $3000
```

Variables:
* {message} - Aptikta žinutė.
* {permission} - Permissionas. (Tik kai yra `require permission` operatorius)
* {player} - Žaidėjo vardas. (Tik kai yra `then command` arba `then console` operatorius)

#### Pavyzdžiai: 
```
match (You are being teleported to) (.*)
then rewrite You have been moved to $1. Do /spawn to get back.

match \b(.*)+(cheatas|hackeris|cheatina|cheateris|hackas).*
then warn &0&l&o[&4&l-!-&0&l] &fPamatei žaidėją naudojantį neleistinas modifikacijas? Pranešk su komanda /report <žaidėjo_vardas>

# Pakeisti /pay <vardas> <skaičius>m į /pay <vardas> <skaičius>000000
match ^/(pay) (.*) (\d)+(m|M)
then deny
then command $1 $2 $3000000
# $1 - /pay komanda (^ - reiškia žinutės pradžia)
# $2 - žaidėjo vardas ((.*) - reiškia bet kokio teksto grupė) 
# $3 - skaičius ((\d) - reiškia skaičius)
# $4 - m didžioji arba mažoji. ((m|M))

# Blokuoja 'LMG' tekstą ir bet kokius simbolius tarp raidžių.
match \b(L+(\W|\d|_)*M+(\W|\d|_)*G+(\W|\d|_)*(\.| )+(\W|\d|_)*)
handle as advertisement

# Blokuoja 'fly true'
match set fly true
then deny

match ^/(helpop) (tp|pagalbos|padekit|ateikit)
then warn &2» &aNaudojant komandą &2/helpop &aprašome iškart paaiškinti savo bėda ir detales!
then deny

# Aptinka tinklapius ir pan.
match [a-zA-Z0-9\-\.]+\s?(\.|dot|\(dot\)|-|;|:|,)\s?(com|gg|org|cz|co|uk|sk|biz|mobi|xxx|eu|me|io)\b
match [a-zA-Z0-9\-\.]+\s?(\.|dot|\(dot\)|-|;|:|,)\s?(c(| +)o(| +)m|o(| +)r(| +)g|c(| +)z|c(| +)o|u(| +)k|s(| +)k|b(| +)i(| +)z|m(| +)o(| +)b(| +)i|x(| +)x(| +)x|e(| +)u|m(| +)e|i(| +)o)\b
ignore string minecraft:|youtube.com|imgur.com|mcslime.com|imgur.com|mc.mcslime.lt|prntscr.com|streamable.com|challonge.com|gmail.com|gmail|hotmail|hotmail.lt|(@)+.*(\.com|\.lt|\.net)
id 2
before replace dot|\[|\]|\{|\}|\(|\) with .
before strip [\(\[\]\)]
handle as advertisement
```

#### Kas yra „handler“

Šiuo metu turime tris „handlerius“: advertisement, swear, illegal  
„advertisement“ „handleris“ atrodo štai taip:

```yaml
advertisement:
  Bypass_With_Permission: "chatcontrol.bypass.ad"
  Ignore_Commands: 
    - // # WorldEdit
    - /brush
    - /auction
    - /auc
    - /register
    - /reg
    - /login
    - /l
    - /skin
    - /res

  Player_Warn_Message: "&0&l[&c&l-&4&l!&c&l-&0&l] &4Jūsų žinutė buvo pranešta administratoriams, prašome nereklamuoti arba būsite užblokuotas!"
  Staff_Alert: "chatcontrol.notify.ad Ad_Info"
  Block_Message: true
  Write_To_File: logs/advertisements.log
```

Šis „handleris“ panašiai atitinka taisyklę:

```
match <tekstas, kuris skaitytųsi kaip reklama>
ignore perm chatcontrol.bypass.ad
ignore string ^/(reg|login|l) # Ir kitos komandos...
then warn &0&l[&c&l-&4&l!&c&l-&0&l] &4Jūsų žinutė buvo pranešta administratoriams, prašome nereklamuoti arba būsite užblokuotas
then notify chatcontrol.notify.ad <žinutė administracijai>
then deny
```
