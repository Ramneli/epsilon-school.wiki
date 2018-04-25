## Hetkeseis

URLi kaudu ei saa SQL injectionit teha, saadame andmeid JSONiga. Sisestades suvalise URLi laetakse HomeComponent, mis kuvab pealehe.

Kasutajad ei saa otseselt (kasutades veebilehte) teiste kasutajate informatsioonile ligi. Küll aga saab ligi kasutades Postmani ja teades teise kasutaja Google uid'd ning frontendi ja backendi vahel liikuvate JSONite väljasid.

XSS injection on blokeeritud. Saates serverile mingi skripti sisalduva kodutöö või aine loetakse see lihtsalt tekstiks. Näide: 

![JS injection](https://imgur.com/a/8a3xF9s.png)

## Plaanis

Kavatseme lisada tokenid POST requestidele kaasa, mis peaks eemaldama Postmaniga info sisestamise ohu.