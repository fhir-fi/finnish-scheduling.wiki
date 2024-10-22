# Historiaa

HL7 Finland on aiemmin julkaissut kaksi ajanvaraukseen liittyvää FHIR-soveltamisopasta.
* Vuonna 2020 julkaistu [FinnishScheduling R4](https://simplifier.net/FinnishSchedulingR4/~log) kuvaa silloisen ajanvarauksen loogisen tietomallin. Siis THL:n määrityksen senhetkisen version FHIR-standardin avulla.
* Vuonna 2021 julkaistu [FinnishAppointment](https://simplifier.net/FinnishAppointment/~log)-soveltamisopas kuvaa itse ajanvarauksen toiminnallisuuden.

Kansallisten perusprofiilien työstön jälkeen alkuvuodesta 2023 oli selkeää, että jo aiemmin julkaistut ajanvaraukseen soveltamisoppaat kaipaavat päivittämistä

* Looginen tietomalli oli muuttunut ajan kanssa ja sitä kuvaava FinnishScheduling R4 -soveltamisopas oli jäänyt ajasta jälkeen.
* Itse ajanvaraustoiminnallisuuden käytöstä oli kertynyt kokemusta ja sitä kuvaava FinnishAppointment -soveltamisopas pitäisi päivittää nykytietämyksen mukaiseksi.
* Kela ja THL olivat alkamassa työstämään ajanvarausasiakirjan tallennusta Kantaan.
* Myös muilla toimijoilla oli toiveita ajanvarauksen soveltamisoppaiden suhteen, esimerkiksi kuinka saadaan ajanvaraustiedon osaksi riittävä määrä esitietoja ja toisaalta kuinka selvitetään tarkemmin mitä ajanvaraus koskee.

Olisi ollut ihanteellista, että näihin kaikkiin tarpeisiin oltaisiin voitu vastata yhdessä yhteistyöhankkeessa. Ehdotimme ensin mallia, jossa Kela ja THL osallistuisivat aktiivisesti HL7 Finlandin hankkeeseen ja sitten mallia, jossa Kanta-työtä avattaisiin laajemmin HL7 Finlandin osallistujille. Kumpikaan ei kuitenkaan Kelan puolesta onnistunut. Ehdotusta pidettiin kyllä hyvänä ja siitä on kuulemma keskusteltu Kanta-palveluissa ja tullaan keskustelemaan lisää.

Kela ja THL ovat kyllä osallistuneet aktiivisesti myös HL7 Finlandin soveltamisoppaan työstöön ja Kelan soveltamisoppaatkin ovat olleet työstävaiheessa avoimia. Kaikkia aikatauluja ei kuitenkaan olla saatu sopimaan yhteen eikä myöskään ole täyttä selvyyttä siitä, missä esimerkiksi laajennosten määrittelyt julkaistaan.


# Nykytilanne

Nyt Kanta on siis työstänyt määrittelyitä irrallaan HL7 Finlandin työstä ja julkaissut omat määrittelynsä itse.
HL7 Finlandin puolella soveltamisoppaiden työstö on kesken.

Nykytilanteesta aiheutuu joitakin haasteita ja epäselvyyksiä.

On epäselvää, missä loogisen mallin FHIR-kuvausta ylläpidetään. Kanta ja THL ovat tehneet tiivistä yhteistyötä ja Kanta-määrittelyt vastaavat nyt paljon paremmin ajantasaista THL:n määrittelyä. Pitäisikö HL7 Finlandin

1. jättää tämä työ kokonaan ja pudottaa loogisen mallin FHIR-kuvaus omista soveltamisoppaistaan kokonaan?
2. kopioida Kanta-soveltamisoppaisiin tehty työ ja julkaista vastaava kuvaus rinnakkaisena määrittelynä?

Laajennosten ylläpito muutenkin on epäselvää. Tällä hetkellä [Kanta Potilastiedon arkiston FHIR R4](https://simplifier.net/kanta-potilastiedon-arkiston-fhir-r4/~resources?category=Extension&sortBy=DisplayName) -soveltamisoppaaseen on imuroitu FinnishScheduling R4 -soveltamisoppaan laajennokset ja ne on julkaistu siellä alkuperäisessä `http://hl7.fi/`-nimiavaruudessa. On epäselvää mitä tapahtuu, kun HL7 Finland päivittää noita laajennoksia. Kuinka päivitykset pidetään synkronoituina?

