When we have something to record from our weekly office hours meetings, we record the notes here.

# August 15, 2024

## Agenda

### Appointment.status

Aiemmassa soveltamisoppaassa Appointment.status on määritelty koodeilla
`suunniteltu | tilattu | varattu | peruttu | siirretty | alkanut` | toteutunut | ehdotettu | saapumatta`
vaikka FHIR-määrittely vaatii käyttämään koodeja
`proposed | pending | booked | arrived | fulfilled | cancelled | noshow | entered-in-error | checked-in | waitlist`.

Ks. [Appointment.status](https://hl7.org/fhir/R4B/appointment-definitions.html#Appointment.status). Keskustellaan siitä, kuinka nämä koodistot sidotaan toisiinsa ja kuinka kuvataan siirretty aika.

Mika Tuomainen:
> siirretty tilaa ei ole FHIR:ssa, sillä siellä sitä ei lueta ajanvarauksen tilaksi, siirtoon liittyvät asiat pitäisi hanskata ilmeisesti Task resurssin avulla!

Juha Mykkänen:
> Jo viime vuoden HL7 PH SIG käsittelyjen ja alkuvuoden kommenttikierroksen osalta ajanvarauksen tila-koodisto on päivitetty niin että arvoihin löytyy FHIR-vastineet:
https://koodistopalvelu.kanta.fi/codeserver/pages/classification-view-page.xhtml?classificationKey=1943&versionKey=2203
> 
> Erillinen siirretty tila on poistunut koska monissa järjestelmissä asia on toteutettu peruminen+varaus logiikalla ja siirretty on ”varattu, mutta toiseen ajankohtaan” (eikä ole myöskään FHIR koodistossa), tämä sai kannatusta PH SIGille ja Kela-toimittajayhteistyökokoukseen tehdyissä kyselyissä sekä kommentointikierroksella. Perumisen tai siirron syy on tärkeä tieto hoitoonpääsyn seurannassa, sen välittämiseen kannattaa varautua.
> 
> Mukaan kansalliseen koodistoon otettiin myös ”ilmoittautunut” (checked-in), kun kommenteissa sitä kaivattiin (vaikka Kanta-toteutuksissa sitä ei tarvita).
> 
> Vanhan FHIR-oppaan mukaista standardin kanssa epäyhteensopivaa koodistoa ei varmastikaan kannata enää käyttää.



### Rajatut kardinaliteetit

Aiemmat soveltamisoppaat rajoittavat monien kenttien kardinaliteettia arvosta 0..* muotoon 1..1, eli sallivat vain yhden koodin käytön. Tämä estää monet fiksut käyttötapaukset.

Keskustellaan yleisestä lähestymistavasta ja yleisistä ratkaisumalleista, joilla saadaan hyvä yhteentoimivuus ja kuitenkin mahdollistetaan useat eri käyttötapaukset.

Arto Huusko:
> ongelma on se, että ajanvarausta luokittelevat kentät on
pakotettu käyttämään koodistopalvelun uudempia luokittelutietoja, sosiaali ja terveyspalvelujen luokitus, palvelunimikkeistö, asiointitapa
mutta (meidän) käyttäjäorganisaatiot eivät noita koodistoja oikeasti hyödynnä toiminnassaan, vaan käyttävät pthavo / hilmo -koodistoja
ja näissä kentissä ei sitten voi tuoda  mitään muita tietoja, kun ne on rajattu 0..* -tyypisestä 1..1 -tyyppisiksi
> 
> Meidän toteutuksessa kenttien käyttöä on laajennettu takaisin alkuperäisen FHIR-pohjamäärittelyn suuntaan niin, että toistuvat luokittelukentät ovat toistuvia, ja niissä voi tulla päällekkäin uusia luokitteluita ja organisaation oikeasti käyttämiä tarkempia luokittelutietoja.

Juha Mykkänen:
> Termeta-tietomallissa on myös kardinaliteettien viimeisimmät versiot ajanvarausasiakirjan näkökulmasta (en tiedä onko kaikki vielä täsmälleen samoin Kanta FHIR määrittelyssä):
https://termeta.thl.fi/termeta/document-definitions/e797daf8-d74e-4249-9eea-332b590e8890/definition


### Viittaus palvelutapahtumaan

Jos ehditään, keskustellaan siitä, kuinka ajanvarauksesta viitataan palvelutapahtumaan.

Arto Huusko:
> Viittaus palvelutapahtumaan (OID, ei resurssiviittaus) on tarpeen. Ratkaistu meillä extensionilla.

Juha Mykkänen:
> Tämä on tärkeä asia pystyä välittämään myös aikojen varauspyyntöjen ja erityisesti varauspyyntöjen vastausten rajapinnoissa. Kanta-määrittelyssä tämä taitaa löytyä provenance resurssista (AppointmentProvenance.ServiceEvent), saattaa olla yksi asioista joihin Mika viittasi Kanta FHIR IG osalta.
https://simplifier.net/kanta-potilastiedon-arkiston-fhir-r4/appointmentprovenance
 

### Tekstiviestiasiointi

Jos aikaa jää tähänkin, keskustellaan siitä, kuinka voidaan merkitä tekstiviestiasiointiin tarkoitettu puhelinnumero ja suostumus.

Arto Huusko:
> Kansalaisten asiointia varten on lisätty extensioneita SMS-tietoja varten: puhelinnumero, suostumus. Mahdollistaa muistutuksiin liittyvän ohjauksen hallinnan portaalissa eikä potilastietojärjestelmässä.


Juha Mykkänen:
> SMS on muistutuksen tapa kentässä ([Viestintäkanava-koodisto](https://koodistopalvelu.kanta.fi/codeserver/pages/classification-view-page.xhtml?classificationKey=2004&versionKey=2264)) yhtenä vaihtoehtona (muistutustapana yleisiä myös esim. kirje, koodistossa muitakin joilla omia ”osoitemuotojaan”). Puhelinnumero tai muistutuksen postiosoite eivät ole mukana Kanta kautta välitettävissä tiedoissa, koska ei ole ajanvarausspesifiä vaan yleistä asiointiasiaa ja varauksia hallinnoivien järjestelmien vastuulla (jossa myös puolesta asiointien huomiointi tärkeää), samoin kuin monenkirjavat sähköisen asioinnin suostumukset (ei koske siis pelkästään sitä saako ajanvarausmuistutuksen lähettää tekstarina). Toki numeron tai muun muistutusosoitteen välittäminen voi olla ajanvarauspyyntöjen prosessissa tarpeen, kannattanee ehkä sijoittaa jonnekin missä liikkuu muitakin asiointitietoja (kannattaa huomioida että ei ole aina asiakkaan oma puhelinnumero tai osoite, myös turvakieltokoukerot jne.).


