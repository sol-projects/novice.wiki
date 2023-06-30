Geolang je programski jezik za risanje likov v okolju Geojson. Lahko ga uporabiš na spletni strani za razno označevanje okolja okoli novic.

# Navodila za uporabo:

## Spremenljivke in tipi

Jezik ima konstante inspremenljivke. Lahko podaš tipe eksplicitno ali implicitno. Vsi tipi so zapisani v kodi, lahko pa imaš tudi več dimenzionalna polja in funkcijo kot tip.

```
let int: i32 = 10
let int2 = 0
 
let float: f32 = 0.0
let float2 = 5.5
 
let str: string = ""
let str2 = "asd"
 
let arr = [1, 234]
let arr2 = []

println("${int} ${int2} ${float} ${float2} ${str} ${str2} ${arr} ${arr2}")
```

izpis: ```10 0 0.0 5.5  asd 1, 234```

## Pogojni stavki

Pogojni stavki so tudi izrazi, sicer pa delujejo enako kot v večini programskih jezikov. Rezervirane besede so if, elif, else.

```
let res = 5
if res == 5 {
   if 1 > 2 {
       res = 11
   } elif 3 < 2 {
       res = 10
   } elif 2 > 1 {
       if res == 5 {
           res = 9
        else {
           res = 20
       }
   } elif 2 > 1 {
       res = 8
   } else {
       res = 7
   }
}
println("Rezultat je: ${res}")
```

## Funkcije

Jezik ima konstante inspremenljivke. Lahko podaš tipe eksplicitno ali implicitno. Vsi tipi so zapisani v kodi, lahko pa imaš tudi več dimenzionalna polja in funkcijo kot tip.

```
let sum = 0
for m in [5, 1, 2] {
   sum = sum + m
}


println("${sum}")
 
let arr = [5, 1, 2]
for m in arr {
   sum = sum + m
}
 
println("${sum}")
```
## Primer uporabe na spletni strani

Navigiraj na spletno stran, klikni zemljevid in na desni strani podaj kodo spodaj. Generiralo bo kroge okoli vsake novice.

```
let articles = fetch
let loc: [f32] = [0.0, 0.0]
for article in articles {
   loc = article.location
   println("created a circle around ${loc}")
   group {
       circle "novica" loc 0.05
   }
}
```
