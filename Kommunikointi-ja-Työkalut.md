
# Kommunikointi

Käytetään kommunikoinnissa Slackkiä:
[Slack Team 6 kanavan suora linkki](https://join.slack.com/t/smarthomeappl-xcv1185/shared_invite/zt-21g9qk6jq-edpfZzPRbZJfkeZFWLQFZg)

Discord-kanava on tehty mutta discordin sijaan käytämme slackkiä.
[Linkki discord-kanavalle voimassa 30pv](https://discord.gg/K8XCpD62)

# Työkalut

Suunnitteluvaiheessa käytämme työkaluna Figmaa.
Figman saat ladattua [täältä](https://www.figma.com/)
Jotta voit käyttää Figmaa tulee sinun rekisteröityä käyttäjätunnuksia varten.

jatkuu myöhemmin

### Chart-kirjasto 📊
Olemme päättäneet käyttää Chart.js -työkalua, koska se on helppokäyttöinen ja näyttää hyvältä. Vaikka saatamme vielä vaihtaa sitä myöhemmin...

### Versionhallinta
Versionhallintaan käytetään Github-repositoriota. Paikallisesti versiointiin käytetään Github Desktop-sovellusta ja Visual Studio Coden työkaluja. Ne edellyttävät Git:n asentamisen.

### API-testaus
Postman

### SQL-tietokannat
SQL PowerArchitect, dBeaver, PostgreSQL, PGAdmin

### Tekoäly
Orange

### nodejs scheduler-kirjasto ⌚
Valittiin kirjasto **Cron**.

Cron tarjoaa monia hyödyllisiä ominaisuuksia ja etuja verrattuna muihin vaihtoehtoihin.

<table>
  <tr>
    <th> </th>
    <td>Cron</td>
    <td>Node-cron</td>
    <td>Node-scheduler</td>
  </tr>
  <tr>
    <th>Github tähdet ⭐</th>
    <td>7.9k</td>
    <td> 2.7k </td>
    <td>8.8k</td>
  </tr>
  <tr>
  <tr>
    <th>Viikoittaiset lataukset ⏬</th>
    <td>1,252,014</td>
    <td> 455,438</td>
    <td>1,111,061</td>
  </tr>
  <tr>
    <th>Versioita julkaistu </th>
    <td>43</td>
    <td> 21</td>
    <td>45</td>
  </tr>
  <tr>
    <th>"Publish bundle size"</th>
    <td>45.1KB</td>
    <td> 66.8KB</td>
    <td>34.1KB</td>
  </tr>
  <tr>
    <th>Minified + gzipped bundle size</th>
    <td>25.1KB</td>
    <td> 5.7KB</td>
    <td>29.2KB</td>
  </tr>
</table>

Linkki toiseen vertailuun https://npmcompare.com/compare/cron,node-cron,node-schedule, jossa Cronilla oli eniten pisteitä.