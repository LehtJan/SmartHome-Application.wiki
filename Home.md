# Sovelluksen perusarkkitehtuuri


Sovellus koostuu Web-sivustosta, joka näyttää sähkön tuntihinnat seuraavan 24 tunnin ajaksi päivittäin klo 12.00. Lisäksi se hakee Ilmatieteen laitoksen sääennustedataa. Tavoitteena on luoda ennustemalli pidemmän aikavälin sähkön hinnan arviointiin. Sivuston palvelin tallentaa keräämänsä tiedot **SQL**-pohjaiseen tietokantapalvelimeen. Sivusto toteutetaan **MVC**-mallin mukaisesti **Node.js**-palvelimen avulla. Palvelimen hintatietojen perusteella sähkölaitteita voidaan ohjata **Raspberry Pi** -mikrokontollerin avulla.


![Sovelluksen perusarkkitehtuuri](https://github.com/LehtJan/SmartHome/blob/main/docs/SmartHome.drawio.png)