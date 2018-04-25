## Hetkeseis

URLi kaudu ei saa SQL injectionit teha, saadame andmeid JSONiga. Sisestades suvalise URLi laetakse HomeComponent, mis kuvab pealehe.

`@PostMapping("/save")
public void saveSettings(@RequestBody Settings settings) {
    this.settingsService.saveUserSettings(settings);<br>}`

Kasutajad ei saa otseselt (kasutades veebilehte) teiste kasutajate informatsioonile ligi. Küll aga saab ligi kasutades Postmani ja teades teise kasutaja Google uid'd ning frontendi ja backendi vahel liikuvate JSONite väljasid.

XSS injection on blokeeritud. Saates serverile mingi skripti sisalduva kodutöö või aine loetakse see lihtsalt tekstiks. Näide: 

![JS injection](http://i.imgur.com/NSM6xPp.png)

## Plaanis

Kavatseme lisada tokenid POST requestidele kaasa, mis peaks eemaldama Postmaniga info sisestamise ohu.