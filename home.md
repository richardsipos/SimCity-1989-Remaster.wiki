<h1>Játék rövid leírása</h1>
<p></p>
A játékos egy jól körülhatárolt területet kap, amely négyzet alakú mezőkből áll. Ezen a területen
építheti fel a játékos a saját városát és menedzselheti azt egy széles jogkörökkel bíró
polgármesterként. A város leegyszerűsítve a különböző típusú zónákból (amelyeken a lakók
automatikusan építkeznek), a játékos által külön megépítendő kiszolgáló épületekből és az ezeket
összekötő utakból áll. A játékos célja, hogy virágzó várost fejlesszen, ahol a polgárok boldogok és a
költségvetés kiegyensúlyozott.

### Megvalósított részfeledatok:

* Oktatás (1 pont)
* Nyugdíj (0.5 pont)
* Perzisztencia (0.5 pont)
* Áramellátás (1 pont)
* Metropolisz (0.5 pont)

<p>
<details>
<summary><h3>Követelmény elemzés és tervezés</h3></summary>

### Funkcionális követelmények:
### Játék előtt:
- Betöltés
- Új játékot indítani
- Nevet adni a városnak
- Credits
- Kilépés

### Játék közben:
- Zónák kijelölése
- Épületek építése
- Utak építése
- Épületek lebontása, zónák törlése/módosítása
- Villanypózna építés
- Bevétel/kiadás-t megnézni
- Boldogság szintet megnézni
- Idő sebességét módosítani
- Játék mentése

### Játék végén:
- Statisztikát megnézni
- Új játékot indítani/kilépni

### Nem funkcionális:
- Stabil futás, megfelelő sebességgel
- Egyszerű kezelhetőség (nem igényel szaktudást a felhasználó részéről)
- Hordozhatóság (nem igényel telepítést)
- OOP elv, Java programnyelv, NetBeans és IntelliJ fejlesztői környezetek

### Wireframe mockup
![wireframee](uploads/750761764cc1f19c58a52bd9892b09bb/wireframee.png)

### Képek a játékból

## Splash menü
![screen1](uploads/f02d269120678b9875290a1697f42217/screen1.png)

## Új játék indítása után
![screen2](uploads/be607ba823482b3360f7de81dcd73f0f/screen2.png)

## Alakuló kisváros
![screen3](uploads/9771ca9e7857eca84d804a9cd73954b8/screen3.png)

## Különböző oldalmenük
![screen4combined](uploads/5dd671aabca114803327862f43c8eab5/screen4combined.png)

## Haladó kisváros és egy adott zóna statisztikái
![screen5](uploads/810591d72e2f50238732d6fa7f30afeb/screen5.png)

</details>
</p>
<p>
<details>
<summary><h3>Felhasználói történetek</h3></summary>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>új játékot indítani</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>nincs játék folyamatban</td>
</tr>
<tr>
<th>WHEN
</th>
<td>új játék menüpontot választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>a program megkérdezi a város nevét és elindítja a játékot</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>játék folyamatban</td>
</tr>
<tr>
<th>WHEN</th>
<td>új játék menüpontot választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>a program megkérdezi, biztosan befejezzük a játékot</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>játékot betölteni</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>nincs játék folyamatban</td>
</tr>
<tr>
<th>WHEN</th>
<td>betöltés menüpontot választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>a program elindítja a játékot</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>megnézni a készítők nevét</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>-</td>
</tr>
<tr>
<th>WHEN</th>
<td>készítők menüpontot választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>a készítők nevét látom</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>zónát kijelölni</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>játék folyamatban, rákattintottam egy úttal összekötött általános területre</td>
</tr>
<tr>
<th>WHEN</th>
<td>zónák menüpontból választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az adott zóna ki lesz jelölve</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>játék folyamatban, egy már meglévő zónára kattintottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>zónák menüpontból választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az adott zóna nem lesz kijelölve</td>
</tr>
<tr>
<th rowspan="3">3</th>
<th>GIVEN</th>
<td>játék folyamatban, úttal nem összekötött általános helyre kattintok</td>
</tr>
<tr>
<th>WHEN</th>
<td>zónák menüpontból választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>zóna felépül, lakosok nem tudják használni</td>
</tr>
</tbody>
</table>


<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>zóna tulajdonságait megtudni</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>játék folyamatban</td>
</tr>
<tr>
<th>WHEN</th>
<td>zónára kattintottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az adott zóna információi meg lesznek jelenítve</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>kiszolgáló épületet építeni</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>játék folyamatban, rákattintottam egy úttal összekötött általános területre</td>
</tr>
<tr>
<th>WHEN</th>
<td>épületek menüpontból adott épületet választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az adott épület fel lesz építve</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>játék folyamatban, egy már meglévő zónára kattintottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>épületek menüpontból adott épületet választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az adott épület nem lesz felépítve</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>utat építeni</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>játék folyamatban, rákattintottam egy út mellé kattintottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>épületek menüpontból utat választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az út felépül</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>játék folyamatban, nem meglévő út mellé kattintottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>épületek menüpontból utat választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az út nem épül fel</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>utat bontani</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>játék folyamatban, meglévő út mellé kattintottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>bontás menüpontot választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>nem történik semmi</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>játék folyamatban, meglévő útra kattintottam, összeköttetések nem sérülnek</td>
</tr>
<tr>
<th>WHEN</th>
<td>bontás menüpontot választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az út eltűnik</td>
</tr>
<tr>
<th rowspan="3">3</th>
<th>GIVEN</th>
<td>játék folyamatban, meglévő útra kattintottam, összeköttetések sérülnek</td>
</tr>
<tr>
<th>WHEN</th>
<td>bontás menüpontot választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>nem történik semmi</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>megtudni a statisztikáim</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>játék folaymatban</td>
</tr>
<tr>
<th>WHEN</th>
<td>statisztikák menüre kattintottam</td>
</tr>
<tr>
<th>THEN</th>
<td>a statisztikák meg lesznek jelenítve</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>elmenteni a játékot</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>játék folyamatban</td>
</tr>
<tr>
<th>WHEN</th>
<td>a mentés menüpontra kattintottam</td>
</tr>
<tr>
<th>THEN</th>
<td>a játék állapota mentésre kerül</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>kilépni a játékból</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>nincs játék folyamatban</td>
</tr>
<tr>
<th>WHEN</th>
<td>a kilépés menüpontot választottam</td>
</tr>
<tr>
<th>THEN</th>
<td>a program bezáródik</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>időt állítani</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>játék folyamatban</td>
</tr>
<tr>
<th>WHEN</th>
<td>az idő módosító gombra kattintottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az idő telése a következő fokozatra ugrik</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>játék folyamatban</td>
</tr>
<tr>
<th>WHEN</th>
<td>az idő megállító gombra nyomtam</td>
</tr>
<tr>
<th>THEN</th>
<td>a játék megáll</td>
</tr>
</tbody>
</table>


<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>zónát visszaminősíteni</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>nincs épület a zónán</td>
</tr>
<tr>
<th>WHEN</th>
<td>zónát kiválasztottam</td>
</tr>
<tr>
<th>THEN</th>
<td>a felugró ablakban visszaminősítem a zónát, visszakapok pénzt</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>van épület a zónán</td>
</tr>
<tr>
<th>WHEN</th>
<td>zónát kiválasztottam</td>
</tr>
<tr>
<th>THEN</th>
<td>nem történik semmi</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>villanyvezetéket/póznát építeni</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>kiválasztottam az építési menüből a vezetéket/póznát</td>
</tr>
<tr>
<th>WHEN</th>
<td>árammal ellátott és ellátatlan területek közé építem</td>
</tr>
<tr>
<th>THEN</th>
<td>a vezeték/pózna megépül, az áram tovább terjed</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>kiválasztottam az építési menüből a vezetéket/póznát</td>
</tr>
<tr>
<th>WHEN</th>
<td>van épület a zónán, ahova építeni szeretném</td>
</tr>
<tr>
<th>THEN</th>
<td>a vezeték nem épül fel</td>
</tr>
</tbody>
</table>


<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>stadiont építeni</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>kiválasztottam az építési menüből a stadiont</td>
</tr>
<tr>
<th>WHEN</th>
<td>általános területre építem</td>
</tr>
<tr>
<th>THEN</th>
<td>megépül, a lakosok elégedettek lesznek a hatókörében</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>kiválasztottam az építési menüből a stadiont</td>
</tr>
<tr>
<th>WHEN</th>
<td>már beépített/zóna területre kattintok</td>
</tr>
<tr>
<th>THEN</th>
<td>nem épül fel</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">As A</th>
<td>játékos</td>
</tr>
</thead>
<tbody>
<tr>
<th colspan="2">I WANT TO</th>
<td>rendőrséget építeni</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>kiválasztottam az építési menüből a rendőrséget</td>
</tr>
<tr>
<th>WHEN</th>
<td>általános területre építem</td>
</tr>
<tr>
<th>THEN</th>
<td>megépül, a lakosok elégedettek lesznek a hatókörében</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>kiválasztottam az építési menüből a rendőrséget</td>
</tr>
<tr>
<th>WHEN</th>
<td>már beépített/zóna területre kattintok</td>
</tr>
<tr>
<th>THEN</th>
<td>nem épül fel</td>
</tr>
</tbody>
</table>

</details>
</p>
<p>
<details>
<summary><h3>Használati eset diagram</h3></summary>
![](![use_case_final](https://github.com/richardsipos/SimCity-1989-Remaster/assets/91522250/e6d1fe8d-79d1-4a1d-a318-13749f54cd07))
</details>
</p>
<p>
<details>
<summary><h3>Osztálydiagram</h3></summary>
![UML_diagram_Start](https://github.com/richardsipos/SimCity-1989-Remaster/assets/91522250/a03e7220-fea7-497b-a020-493b4f258b9c)
Végleges osztálydiagram
![](![UML_Class_Diagram_final](https://github.com/richardsipos/SimCity-1989-Remaster/assets/91522250/cfda352d-ca19-4a40-b072-f0f5a323b295))
</details>
</p>
