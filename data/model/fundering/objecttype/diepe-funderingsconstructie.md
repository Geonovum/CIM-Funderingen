<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie" data-md-element="3c98ec2b-97a3-4b6e-abe7-099da2fdcd29" data-md-kind="Objecttype">
<h2>Diepe funderingsconstructie</h2>

<figure data-md-diagram="ff0403b6-f55c-47ad-8a72-86dba97b029d">
<div data-include="data/model/fundering/objecttype/diepe-funderingsconstructie.diepe-funderingsconstructie-detail.svg" data-include-format="html"><img src="data/model/fundering/objecttype/diepe-funderingsconstructie.diepe-funderingsconstructie-detail.png" alt="Diepe funderingsconstructie (Detail)" loading="lazy"></div>
<figcaption>Diepe funderingsconstructie (Detail)</figcaption>
</figure>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Diepe funderingsconstructie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Funderingsconstructie die de belasting via palen overbrengt in diepere lagen.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een diepe funderingsconstructie ontleent draagkracht aan wrijving langs de schacht van de palen en weerstand van de paalpunten.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/diepe_funderingsconstructie">https://definities.geostandaarden.nl/fundering/begrip/diepe_funderingsconstructie</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Diepe funderingsconstructie</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie_generalisatie_funderingsconstructie" data-md-element="604f13be-dc28-4c17-8a0b-7e6a3f9f2490" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a>
</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht attribuutsoorten van Diepe funderingsconstructie</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 18%"></colgroup>
<colgroup style="width: 7%"></colgroup>
<tbody>
<tr>
  <th>Naam</th>
  <th>Definitie</th>
  <th>Type</th>
  <th>Kard</th>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie_attribuutsoort_diepte_paalvoeten" data-md-ref="a2eb2076-2e19-483e-a47a-457e7eb14c8b">diepte paalvoeten</a>
</td>
<td>
</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Decimal</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie_attribuutsoort_aantal_palen" data-md-ref="ef429346-835e-4af8-b41d-3e25545d7b3d">aantal palen</a>
</td>
<td>
Het totale aantal funderingspalen dat deel uitmaakt van de diepe funderingsconstructie. </td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Integer</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie_attribuutsoort_bovenkant_paalkoppen" data-md-ref="6a8016ac-c89a-4d18-b45e-ee6401872849">bovenkant paalkoppen</a>
</td>
<td>
Niveau van de paalkop ten opzichte van NAP.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Decimal</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Diepe funderingsconstructie</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
Diepe funderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie_generalisatie_funderingsconstructie" data-md-ref="604f13be-dc28-4c17-8a0b-7e6a3f9f2490">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a>
</td>
<td>
Constructie die de belastingen van één of meer panden of delen ervan overdraagt aan de ondergrond, van één funderingstype is en als één samenhangend geheel is gerealiseerd.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Diepe funderingsconstructie</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie_attribuutsoort_diepte_paalvoeten" data-md-element="a2eb2076-2e19-483e-a47a-457e7eb14c8b" data-md-kind="Attribuutsoort">
<h6>diepte paalvoeten</h6>
<p><strong>Attribuutsoort diepte paalvoeten van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie" data-md-ref="3c98ec2b-97a3-4b6e-abe7-099da2fdcd29">Diepe funderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>diepte paalvoeten</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Decimal</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie_attribuutsoort_aantal_palen" data-md-element="ef429346-835e-4af8-b41d-3e25545d7b3d" data-md-kind="Attribuutsoort">
<h6>aantal palen</h6>
<p><strong>Attribuutsoort aantal palen van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie" data-md-ref="3c98ec2b-97a3-4b6e-abe7-099da2fdcd29">Diepe funderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>aantal palen</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Het totale aantal funderingspalen dat deel uitmaakt van de diepe funderingsconstructie. </td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het aantal betreft alle palen die constructief deel uitmaken van de funderingsconstructie. Een houten paal met oplanger wordt als één funderingspaal geteld. Later toegevoegde herstelpalen worden meegeteld wanneer zij onderdeel zijn van de beschouwde funderingsconstructie. </td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/funderingspaal">https://definities.geostandaarden.nl/fundering/begrip/funderingspaal</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Integer</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie_attribuutsoort_bovenkant_paalkoppen" data-md-element="6a8016ac-c89a-4d18-b45e-ee6401872849" data-md-kind="Attribuutsoort">
<h6>bovenkant paalkoppen</h6>
<p><strong>Attribuutsoort bovenkant paalkoppen van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie" data-md-ref="3c98ec2b-97a3-4b6e-abe7-099da2fdcd29">Diepe funderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>bovenkant paalkoppen</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Niveau van de paalkop ten opzichte van NAP.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/paalkopniveau">https://definities.geostandaarden.nl/fundering/begrip/paalkopniveau</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Decimal</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-element="9081da8e-8784-4b3f-9c5e-e158f51ce8cf" data-md-kind="Objecttype">
<h3>Houten paalfunderingsconstructie</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Houten paalfunderingsconstructie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Diepe funderingsconstructie waarbij de funderingspalen van hout zijn.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Houten funderingspalen zijn in de woningbouw gebruikt tot ongeveer 1970. Houten palen zijn gevoelig voor aantasting onder meer door een te lage grondwaterstand.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/houten_paalfunderingsconstructie">https://definities.geostandaarden.nl/fundering/begrip/houten_paalfunderingsconstructie</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Houten paalfunderingsconstructie</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_generalisatie_diepe_funderingsconstructie" data-md-element="78ddceac-f03b-4585-8ee6-11f7f921dcd2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie" data-md-ref="3c98ec2b-97a3-4b6e-abe7-099da2fdcd29">Diepe funderingsconstructie</a>
</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht attribuutsoorten van Houten paalfunderingsconstructie</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 18%"></colgroup>
<colgroup style="width: 7%"></colgroup>
<tbody>
<tr>
  <th>Naam</th>
  <th>Definitie</th>
  <th>Type</th>
  <th>Kard</th>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_bovenkant_funderingshout" data-md-ref="d992911e-ca26-4939-baae-e4807b5e8256">bovenkant funderingshout</a>
</td>
<td>
Hoogste punt van het funderingshout meestal aangegeven ten opzichte van NAP. Het bovenste funderingshout is bij de Amsterdamse en de Rotterdamse fundering bovenkant schuifhout. Het hoogste punt van het funderingshout bij houten palen waarop een betonbalk rust, een aantal cm boven onderkant balk. De paal steekt een aantal centimeters in het beton. Normaal 30 tot 50 mm.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Decimal</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_houtsoort" data-md-ref="77610092-cb30-4026-86e9-eb6fd7d6cbe2">houtsoort</a>
</td>
<td>
De houtsoort van de houten funderingspalen die deel uitmaken van de houten paalfunderingsconstructie.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_houtsoort" data-md-ref="b546aa73-c542-4620-809d-3b8a36c401a0">Houtsoort</a>
</td>
<td>
1..*</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_oplanger" data-md-ref="7ef4c72a-2646-41c0-b412-5314e4f1fd67">oplanger</a>
</td>
<td>
Opzetstuk op een houten funderingspaal.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Boolean</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_materiaal_oplanger" data-md-ref="35a22d39-7ff0-4067-8524-ec2d441402c0">materiaal oplanger</a>
</td>
<td>
</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_betontype" data-md-ref="3b4e59b7-8a6e-4cbc-8b6e-4176b5600a13">Betontype</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_lengte_oplanger" data-md-ref="44ecd98f-ad96-46b3-b5a2-1daa81894630">lengte oplanger</a>
</td>
<td>
</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Decimal</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_materiaal_kesp" data-md-ref="4d926ba9-273c-48f8-8391-5b9352f65ec0">materiaal kesp</a>
</td>
<td>
Het materiaal waaruit de kesp van de paalfunderingsconstructie bestaat. </td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_codelijst_materiaal" data-md-ref="188b116d-ac8a-4d0f-afc4-cfb1ec5df051">Materiaal</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_materiaal_schuifhout" data-md-ref="f1e0bc00-d2c1-4cdc-b491-0bc915a9cbb7">materiaal schuifhout</a>
</td>
<td>
Het materiaal van het balkje op het langshout bij een Amsterdamse of Rotterdamse houten paalfundering. Bedoeld om het metselwerk op zijn plaats te houden.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_codelijst_materiaal" data-md-ref="188b116d-ac8a-4d0f-afc4-cfb1ec5df051">Materiaal</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_materiaal_langshout" data-md-ref="23ff14fe-3fab-46de-a521-27dabc4ad8d2">materiaal langshout</a>
</td>
<td>
Het materiaal van de balk, veelal gelegen onder een draagmuur, welke het gewicht van de constructie (het bouwwerk) overbrengt op de palen of paaljukken. Langshout komt voor bij de Amsterdamse en de Rotterdamse fundering.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_codelijst_materiaal" data-md-ref="188b116d-ac8a-4d0f-afc4-cfb1ec5df051">Materiaal</a>
</td>
<td>
0..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Houten paalfunderingsconstructie</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
Houten paalfunderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_generalisatie_diepe_funderingsconstructie" data-md-ref="78ddceac-f03b-4585-8ee6-11f7f921dcd2">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie" data-md-ref="3c98ec2b-97a3-4b6e-abe7-099da2fdcd29">Diepe funderingsconstructie</a>
</td>
<td>
Funderingsconstructie die de belasting via palen overbrengt in diepere lagen.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Houten paalfunderingsconstructie</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_bovenkant_funderingshout" data-md-element="d992911e-ca26-4939-baae-e4807b5e8256" data-md-kind="Attribuutsoort">
<h6>bovenkant funderingshout</h6>
<p><strong>Attribuutsoort bovenkant funderingshout van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-ref="9081da8e-8784-4b3f-9c5e-e158f51ce8cf">Houten paalfunderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>bovenkant funderingshout</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Hoogste punt van het funderingshout meestal aangegeven ten opzichte van NAP. Het bovenste funderingshout is bij de Amsterdamse en de Rotterdamse fundering bovenkant schuifhout. Het hoogste punt van het funderingshout bij houten palen waarop een betonbalk rust, een aantal cm boven onderkant balk. De paal steekt een aantal centimeters in het beton. Normaal 30 tot 50 mm.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td> Het bovenste funderingshout is bij de Amsterdamse en de Rotterdamse fundering bovenkant schuifhout. Het hoogste punt van het funderingshout bij houten palen waarop een betonbalk rust, een aantal cm boven onderkant balk. De paal steekt een aantal centimeters in het beton. Normaal 30 tot 50 mm.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/bovenkant_funderingshout">https://definities.geostandaarden.nl/fundering/begrip/bovenkant_funderingshout</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Decimal</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_houtsoort" data-md-element="77610092-cb30-4026-86e9-eb6fd7d6cbe2" data-md-kind="Attribuutsoort">
<h6>houtsoort</h6>
<p><strong>Attribuutsoort houtsoort van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-ref="9081da8e-8784-4b3f-9c5e-e158f51ce8cf">Houten paalfunderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>houtsoort</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De houtsoort van de houten funderingspalen die deel uitmaken van de houten paalfunderingsconstructie.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het attribuut heeft uitsluitend betrekking op het hout van de funderingspalen. Het heeft geen betrekking op kespen, langshout, schuifhout of andere houten onderdelen. Wanneer binnen één funderingsconstructie palen met verschillende houttypen voorkomen, worden alle aanwezige houttypen vastgelegd. </td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_houtsoort" data-md-ref="b546aa73-c542-4620-809d-3b8a36c401a0">Houtsoort</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..*</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_oplanger" data-md-element="7ef4c72a-2646-41c0-b412-5314e4f1fd67" data-md-kind="Attribuutsoort">
<h6>oplanger</h6>
<p><strong>Attribuutsoort oplanger van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-ref="9081da8e-8784-4b3f-9c5e-e158f51ce8cf">Houten paalfunderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>oplanger</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Opzetstuk op een houten funderingspaal.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Door de oplanger ligt de kop van de houten paal dieper onder de grondwaterstand. Een oplanger is doorgaans van beton en wordt dan betonoplanger genoemd.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/oplanger">https://definities.geostandaarden.nl/fundering/begrip/oplanger</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Boolean</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_materiaal_oplanger" data-md-element="35a22d39-7ff0-4067-8524-ec2d441402c0" data-md-kind="Attribuutsoort">
<h6>materiaal oplanger</h6>
<p><strong>Attribuutsoort materiaal oplanger van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-ref="9081da8e-8784-4b3f-9c5e-e158f51ce8cf">Houten paalfunderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>materiaal oplanger</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_betontype" data-md-ref="3b4e59b7-8a6e-4cbc-8b6e-4176b5600a13">Betontype</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_lengte_oplanger" data-md-element="44ecd98f-ad96-46b3-b5a2-1daa81894630" data-md-kind="Attribuutsoort">
<h6>lengte oplanger</h6>
<p><strong>Attribuutsoort lengte oplanger van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-ref="9081da8e-8784-4b3f-9c5e-e158f51ce8cf">Houten paalfunderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>lengte oplanger</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Decimal</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_materiaal_kesp" data-md-element="4d926ba9-273c-48f8-8391-5b9352f65ec0" data-md-kind="Attribuutsoort">
<h6>materiaal kesp</h6>
<p><strong>Attribuutsoort materiaal kesp van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-ref="9081da8e-8784-4b3f-9c5e-e158f51ce8cf">Houten paalfunderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>materiaal kesp</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Het materiaal waaruit de kesp van de paalfunderingsconstructie bestaat. </td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De attribuutsoort legt alleen het hoofdmateriaal van de kesp vast en niet een nadere materiaalsoort, kwaliteit of houtsoort. </td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_codelijst_materiaal" data-md-ref="188b116d-ac8a-4d0f-afc4-cfb1ec5df051">Materiaal</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_materiaal_schuifhout" data-md-element="f1e0bc00-d2c1-4cdc-b491-0bc915a9cbb7" data-md-kind="Attribuutsoort">
<h6>materiaal schuifhout</h6>
<p><strong>Attribuutsoort materiaal schuifhout van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-ref="9081da8e-8784-4b3f-9c5e-e158f51ce8cf">Houten paalfunderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>materiaal schuifhout</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Het materiaal van het balkje op het langshout bij een Amsterdamse of Rotterdamse houten paalfundering. Bedoeld om het metselwerk op zijn plaats te houden.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Schuifhout is over het algemeen van hout, maar bij herstel kan het voorkomen dat het schuifhout van een ander materiaal is.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/schuifhout">https://definities.geostandaarden.nl/fundering/begrip/schuifhout</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_codelijst_materiaal" data-md-ref="188b116d-ac8a-4d0f-afc4-cfb1ec5df051">Materiaal</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie_attribuutsoort_materiaal_langshout" data-md-element="23ff14fe-3fab-46de-a521-27dabc4ad8d2" data-md-kind="Attribuutsoort">
<h6>materiaal langshout</h6>
<p><strong>Attribuutsoort materiaal langshout van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-ref="9081da8e-8784-4b3f-9c5e-e158f51ce8cf">Houten paalfunderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>materiaal langshout</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Het materiaal van de balk, veelal gelegen onder een draagmuur, welke het gewicht van de constructie (het bouwwerk) overbrengt op de palen of paaljukken. Langshout komt voor bij de Amsterdamse en de Rotterdamse fundering.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Langshout is over het algemeen van hout, door funderingsherstel kan het voorkomen dat er een ander materiaal gebruikt is.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/langshout">https://definities.geostandaarden.nl/fundering/begrip/langshout</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_codelijst_materiaal" data-md-ref="188b116d-ac8a-4d0f-afc4-cfb1ec5df051">Materiaal</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_amsterdamse_paalfunderingsconstructie" data-md-element="25a3f37a-adbc-43d8-b307-ccdd8a93da39" data-md-kind="Objecttype">
<h4>Amsterdamse paalfunderingsconstructie</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Amsterdamse paalfunderingsconstructie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Houten paalfunderingsconstructie bestaande uit een gemetselde muur met versnijdingen, waaronder langshout en kespen. Onder een kesp staan steeds twee houten palen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/amsterdamse_paalfunderingsconstructie">https://definities.geostandaarden.nl/fundering/begrip/amsterdamse_paalfunderingsconstructie</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Amsterdamse paalfunderingsconstructie</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_amsterdamse_paalfunderingsconstructie_generalisatie_houten_paalfunderingsconstructie" data-md-element="6d75b4cf-713c-46ee-8fa8-5d61ad9f1bac" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-ref="9081da8e-8784-4b3f-9c5e-e158f51ce8cf">Houten paalfunderingsconstructie</a>
</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Amsterdamse paalfunderingsconstructie</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
Amsterdamse paalfunderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_amsterdamse_paalfunderingsconstructie_generalisatie_houten_paalfunderingsconstructie" data-md-ref="6d75b4cf-713c-46ee-8fa8-5d61ad9f1bac">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-ref="9081da8e-8784-4b3f-9c5e-e158f51ce8cf">Houten paalfunderingsconstructie</a>
</td>
<td>
Diepe funderingsconstructie waarbij de funderingspalen van hout zijn.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_rotterdamse_paalfunderingsconstructie" data-md-element="af3c29dc-87e1-45a5-94fa-91fc5c06f61b" data-md-kind="Objecttype">
<h4>Rotterdamse paalfunderingsconstructie</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Rotterdamse paalfunderingsconstructie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Houten paalfunderingsconstructie bestaande uit een gemetselde muur, gewoonlijk zonder versnijdingen, waaronder langshout bestaande uit een plaat (hier ook wel kesp genoemd) met in het midden daarop een balkje (schuifhout) en een enkele rij houten palen er onder.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/rotterdamse_paalfunderingsconstructie">https://definities.geostandaarden.nl/fundering/begrip/rotterdamse_paalfunderingsconstructie</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Rotterdamse paalfunderingsconstructie</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_rotterdamse_paalfunderingsconstructie_generalisatie_houten_paalfunderingsconstructie" data-md-element="55276de7-1afd-4c2c-a0b6-63340a7deb07" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-ref="9081da8e-8784-4b3f-9c5e-e158f51ce8cf">Houten paalfunderingsconstructie</a>
</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Rotterdamse paalfunderingsconstructie</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
Rotterdamse paalfunderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_rotterdamse_paalfunderingsconstructie_generalisatie_houten_paalfunderingsconstructie" data-md-ref="55276de7-1afd-4c2c-a0b6-63340a7deb07">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_houten_paalfunderingsconstructie" data-md-ref="9081da8e-8784-4b3f-9c5e-e158f51ce8cf">Houten paalfunderingsconstructie</a>
</td>
<td>
Diepe funderingsconstructie waarbij de funderingspalen van hout zijn.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_betonnen_paalfunderingsconstructie" data-md-element="8f012a75-b461-44c0-afd4-63ce4d2de6f1" data-md-kind="Objecttype">
<h3>Betonnen paalfunderingsconstructie</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Betonnen paalfunderingsconstructie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Diepe funderingsconstructie waarbij de funderingspalen van beton zijn.​</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Vanaf 1970 zijn in de woningbouw betonnen palen gebruikt. Funderingsproblemen bij betonpalen komen relatief weinig voor, maar als deze er zijn heeft dat meestal te maken met een tekort aan draagvermogen veroorzaakt door constructieve problemen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/betonnen_paalfunderingsconstructie">https://definities.geostandaarden.nl/fundering/begrip/betonnen_paalfunderingsconstructie</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Betonnen paalfunderingsconstructie</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_betonnen_paalfunderingsconstructie_generalisatie_diepe_funderingsconstructie" data-md-element="a9eda16e-9135-4f7c-8c17-d7953c3be04e" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie" data-md-ref="3c98ec2b-97a3-4b6e-abe7-099da2fdcd29">Diepe funderingsconstructie</a>
</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht attribuutsoorten van Betonnen paalfunderingsconstructie</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 18%"></colgroup>
<colgroup style="width: 7%"></colgroup>
<tbody>
<tr>
  <th>Naam</th>
  <th>Definitie</th>
  <th>Type</th>
  <th>Kard</th>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_betonnen_paalfunderingsconstructie_attribuutsoort_betontype" data-md-ref="496f1f91-fabb-42f2-8e75-74da1c14660d">betontype</a>
</td>
<td>
Classificatie van beton op basis van de aanwezigheid van wapening.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_betontype" data-md-ref="3b4e59b7-8a6e-4cbc-8b6e-4176b5600a13">Betontype</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Betonnen paalfunderingsconstructie</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
Betonnen paalfunderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_betonnen_paalfunderingsconstructie_generalisatie_diepe_funderingsconstructie" data-md-ref="a9eda16e-9135-4f7c-8c17-d7953c3be04e">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie" data-md-ref="3c98ec2b-97a3-4b6e-abe7-099da2fdcd29">Diepe funderingsconstructie</a>
</td>
<td>
Funderingsconstructie die de belasting via palen overbrengt in diepere lagen.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Betonnen paalfunderingsconstructie</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_betonnen_paalfunderingsconstructie_attribuutsoort_betontype" data-md-element="496f1f91-fabb-42f2-8e75-74da1c14660d" data-md-kind="Attribuutsoort">
<h6>betontype</h6>
<p><strong>Attribuutsoort betontype van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_betonnen_paalfunderingsconstructie" data-md-ref="8f012a75-b461-44c0-afd4-63ce4d2de6f1">Betonnen paalfunderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>betontype</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Classificatie van beton op basis van de aanwezigheid van wapening.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Voorbeelden zijn gewapend beton en ongewapend beton.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/betontype">https://definities.geostandaarden.nl/fundering/begrip/betontype</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_betontype" data-md-ref="3b4e59b7-8a6e-4cbc-8b6e-4176b5600a13">Betontype</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_stalen_paalfunderingsconstructie" data-md-element="2a7fdbf7-8a96-4e50-9004-d725cb116695" data-md-kind="Objecttype">
<h3>Stalen paalfunderingsconstructie</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Stalen paalfunderingsconstructie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Diepe funderingsconstructie waarbij stalen buispalen zijn toegepast.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Stalen buispalen worden gebruikt om bij gebleken funderingsproblemen een nieuwe fundering onder een bestaande woning aan te brengen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/stalen_buispaalfunderingsconstructie">https://definities.geostandaarden.nl/fundering/begrip/stalen_buispaalfunderingsconstructie</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Stalen paalfunderingsconstructie</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_stalen_paalfunderingsconstructie_generalisatie_diepe_funderingsconstructie" data-md-element="7a9c0014-6e06-4cf5-bfa6-a43a598148db" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie" data-md-ref="3c98ec2b-97a3-4b6e-abe7-099da2fdcd29">Diepe funderingsconstructie</a>
</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Stalen paalfunderingsconstructie</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
Stalen paalfunderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_stalen_paalfunderingsconstructie_generalisatie_diepe_funderingsconstructie" data-md-ref="7a9c0014-6e06-4cf5-bfa6-a43a598148db">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie" data-md-ref="3c98ec2b-97a3-4b6e-abe7-099da2fdcd29">Diepe funderingsconstructie</a>
</td>
<td>
Funderingsconstructie die de belasting via palen overbrengt in diepere lagen.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
