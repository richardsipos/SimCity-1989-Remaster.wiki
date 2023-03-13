<h1>Játék rövid leírása</h1>
<p></p>
A játékos egy jól körülhatárolt területet kap, amely négyzet alakú mezőkből áll. Ezen a területen
építheti fel a játékos a saját városát és menedzselheti azt egy széles jogkörökkel bíró
polgármesterként. A város leegyszerűsítve a különböző típusú zónákból (amelyeken a lakók
automatikusan építkeznek), a játékos által külön megépítendő kiszolgáló épületekből és az ezeket
összekötő utakból áll. A játékos célja, hogy virágzó várost fejlesszen, ahol a polgárok boldogok és a
költségvetés kiegyensúlyozott.


<p>
<details>
<summary><h1>Követelmény elemzés és tervezés</h1></summary>
![wireframe_base](uploads/4b94a0ebf6d287a73dac6aaeb22b5546/wireframe_base.png)

</details>
</p>
<p>
<details>
<summary><h1>Használati esetek</h1></summary>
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
<td>új játék menüpontot választottam</td>
</tr>
<tr>
<th>WHEN
</th>
<td>nincs játék folyamatban</td>
</tr>
<tr>
<th>THEN</th>
<td>a program megkérdezi a város nevét és elindítja a játékot</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>új játék menüpontot választottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>játék folyamatban</td>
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
<td>betöltés menüpontot választottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>nincs játék folyamatban</td>
</tr>
<tr>
<th>THEN</th>
<td>a program elindítja a játékot</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>betöltés menüpontot választottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>játék folyamatban</td>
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
<td>megnézni a készítők nevét</td>
</tr>
<tr>
<th rowspan="3">1</th>
<th>GIVEN</th>
<td>készítők menüpontot választottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>-</td>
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
<td>zónák menüpontból választottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>játék folyamatban, rákattintottam egy úttal összekötött általános területre</td>
</tr>
<tr>
<th>THEN</th>
<td>az adott zóna ki lesz jelölve</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>zónák menüpontból választottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>játék folyamatban, egy már meglévő zónára kattintottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az adott zóna nem lesz kijelölve</td>
</tr>
<tr>
<th rowspan="3">3</th>
<th>GIVEN</th>
<td>zónák menüpontból választottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>játék folyamatban, úttal nem összekötött általános helyre kattintok</td>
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
<td>zónára kattintottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>játék folyamatban</td>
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
<td>épületek menüpontból választottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>játék folyamatban, rákattintottam egy úttal összekötött általános területre</td>
</tr>
<tr>
<th>THEN</th>
<td>az adott épület fel lesz építve</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>épületek menüpontból választottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>játék folyamatban, egy már meglévő zónára kattintottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az adott épület nem lesz felépítve</td>
</tr>
<tr>
<th rowspan="3">3</th>
<th>GIVEN</th>
<td>épületek menüpontból választottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>játék folyamatban, rákattintottam egy úttal nem összekötött általános területre</td>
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
<td>épületek menüpontból választottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>játék folyamatban, meglévő út mellé kattintottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az út felépül</td>
</tr>
<tr>
<th rowspan="3">2</th>
<th>GIVEN</th>
<td>épületek menüpontból választottam</td>
</tr>
<tr>
<th>WHEN</th>
<td>játék folyamatban, nem meglévő út mellé kattintottam</td>
</tr>
<tr>
<th>THEN</th>
<td>az út felépül</td>
</tr>
</tbody>
</table>


</details>
</p>
<p>
<details>
<summary><h1>Felhasználói történetek diagram</h1></summary>
</details>
</p>
<p>
<details>
<summary><h1>Osztálydiagram</h1></summary>
</details>
</p>