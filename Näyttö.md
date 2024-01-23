Tuodaan syksyn harjoituksen aikana kirjoitettu koodi main-haaraan. Sen jälkeen luodaan naytto-haara, johon kirjoitetaan näytön vaatima ohjelmakoodi ja tietokantaobjektien luontiskriptit SQL-kielellä. Ohjelma julkaistaan Githubissa, vaikka harjoittelemme myös Docker-kontin luomisen sovelluksesta. Se ei kuitenkaan kuulu näyttöön.

### Tässä ovat näyttöön liittyvät tehtävät:

1. **Sivu joka ennustaa sähkön hintaa 12 tuntia eteenpäin säätietojen perusteella**, 
   _Jari_

    Säätiedot saadaan olemassa olevan koodin perusteella, mutta tietokantaan tarvitaan lisää tauluja ja näkymiä ennusteen tekemiseen. Kehitystiimi luo ennustamista varten tekoälyä hyödyntävän moduulin, jota käyttämällä ennustetaulukko saadaan luotua ja näytettyä se sovelluksen web-sivulla. Tekoälykirjastona käytetään brain.js-kirjastoa. Suunnitteluvaiheessa voi myös kokeilla ja arvioida ennusteiden luotettavuutta Orange Datamaining-sovelluksen työkaluilla.

    Kirjaston käyttöön tutustumme vuoden vaihteen jälkeen tekemällä erillisen harjoituksen, jossa luodaan jokin ennustemalli ja testataan sen toimintaa.
    
    **Tekoälynä käytetään brain.js-kirjaston neuroverkkoa**, jolle opetusaineistona annetaan seuraavat tiedot:

    * kellon aika
    * viikon päivä
    * lämpötila
    * tuulen nopeus
    * sähkön tuntihinta
    * Lämpö- ja tuulitietojen tulee olla vähintään 4:ltä paikkakunnalta.

2. **Asiakas haluaa, että sovellus hakee lämpötilaennusteet suurimmista kaupungeista:**, _Victoria_ TEHTY

    * Helsinki
    * Turku
    * Tampere
    * Oulu

    Pääosa Suomen väestöstä on keskittynyt suuriin kaupunkeihin ja niiden ympäristöön. Yksi merkittävimmistä sähkön hintaan vaikuttavista tekijöistä on lämmitystarve. Sähkön hintakehityksen kuvaajia tutkimalla nähdään, että sähkön hinnassa ja kulutuksessa on piikkejä, jotka sijoittuvat aamulla 8 - 9 välille ja 16 - 19 väliseen aikaan. Arkipäivisin kulutus on viikonloppuja suurempaa.

3. ⁉️(onko tämä oma tehtävä vai kuuluuko tohon sää juttuun??)⁉️

Pääosa sähkön hintaa laskevasta tuulivoimasta tuotetaan pohjanlahden rannikolla sijaitsevissa tuulivoimaloissa. Ohjelmointitiimi selvittää Tuulivoimayhdistyksen nettisivujen (https://tuulivoimayhdistys.fi/tuulivoima-suomessa/kartta) avulla vähintään 4 sääasemaa, joista saadaan tuulivoiman tärkeimpien tuotantoalueiden tuulitiedot.

4. **Tietoturvan arviointi tehdään tiimiä haastattelemalla.**