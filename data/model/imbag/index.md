<h2 id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag" data-md-element="9d7a768a-2ebc-41ce-a426-35103ccf60d4" data-md-kind="View">View IMBAG</h2>

<figure data-md-diagram="37c9a44d-7788-4647-9c99-d7181703279a">
<div data-include="data/model/imbag/package-view.svg" data-include-format="html"><img src="data/model/imbag/package-view.png" alt="View IMBAG" loading="lazy"></div>
<figcaption>View IMBAG</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-element="e053648f-defa-4625-b090-f63609603f40" data-md-kind="Objecttype">
<h4>Pand</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Pand</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een Pand is de kleinste, bij de totstandkoming functioneel en bouwkundig-constructief zelfstandige eenheid die direct en duurzaam met de aarde is verbonden en betreedbaar en afsluitbaar is.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Zie paragraaf 10.6 Catalogus BAG 2018 voor de interpretatie van de definitie van het objecttype Pand.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Pand">http://bag.basisregistraties.overheid.nl/id/concept/Pand</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht attribuutsoorten van Pand</h5>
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
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_identificatie" data-md-ref="64ffbd4e-32e0-431d-ab1e-cb862562704f">identificatie</a>
</td>
<td>
De unieke aanduiding van een pand.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_geometrie" data-md-ref="74ef49f9-4e10-41e6-a6d5-9a063eda6a7e">geometrie</a>
</td>
<td>
De minimaal tweedimensionale geometrische representatie van het bovenzicht van de omtrekken van een pand.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_oorspronkelijk_bouwjaar" data-md-ref="56ff89e0-d87e-4957-835d-933caa5f864a">oorspronkelijk bouwjaar</a>
</td>
<td>
De aanduiding van het jaar waarin een pand oorspronkelijk als bouwkundig gereed is of zal worden opgeleverd.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Year</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_status" data-md-ref="5167cf01-55b4-4c4b-a52b-0077fbc66d46">status</a>
</td>
<td>
De fase van de levenscyclus van een pand, waarin het
betreffende pand zich bevindt.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand" data-md-ref="68e2add5-5683-498d-9967-cc7cda852411">StatusPand</a>
</td>
<td>
1..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Pand</h5>
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_identificatie" data-md-element="64ffbd4e-32e0-431d-ab1e-cb862562704f" data-md-kind="Attribuutsoort">
<h6>identificatie</h6>
<p><strong>Attribuutsoort identificatie van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>identificatie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De unieke aanduiding van een pand.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Identificatie">http://bag.basisregistraties.overheid.nl/id/concept/Identificatie</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_geometrie" data-md-element="74ef49f9-4e10-41e6-a6d5-9a063eda6a7e" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>geometrie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De minimaal tweedimensionale geometrische representatie van het bovenzicht van de omtrekken van een pand.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Geometrie">http://bag.basisregistraties.overheid.nl/id/concept/Geometrie</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_oorspronkelijk_bouwjaar" data-md-element="56ff89e0-d87e-4957-835d-933caa5f864a" data-md-kind="Attribuutsoort">
<h6>oorspronkelijk bouwjaar</h6>
<p><strong>Attribuutsoort oorspronkelijk bouwjaar van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>oorspronkelijk bouwjaar</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De aanduiding van het jaar waarin een pand oorspronkelijk als bouwkundig gereed is of zal worden opgeleverd.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Bij het initieel opvoeren van een PAND wordt door de gemeente een reële inschatting gemaakt van het waarschijnlijke bouwjaar van het PAND. Bij het bouwkundig gereed opleveren van het PAND wordt deze waarde in voorkomende gevallen aangepast. Indien in latere jaren wijzigingen aan een pand worden aangebracht, leidt dit niet tot wijziging van het bouwjaar.

Funderingspecifieke informatie:

Ten aanzien van de nauwkeurigheid van bouwjaren worden tolerantiegrenzen gehanteerd. Zie hiervoor de Catalogus Basisregistratie Adressen en Gebouwen. Vooral bij zeer oude panden kan het onmogelijk zijn om het bouwjaar binnen die tolerantiegrenzen te bepalen. In die gevallen wordt het bouwjaar zo goed mogelijk geschat.

In de meeste gevallen weerspiegelt het bouwjaar van het pand de leeftijd van de funderingsconstructie(s) ervan. Het kan echter voorkomen dat een pand wordt gesloopt en dat op de funderingsconstructie(s) ervan een nieuw pand wordt gerealiseerd. In zo&#39;n geval zegt het bouwjaar bij het pand niets over de leeftijd van de funderingsconstructie(s).</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/OorspronkelijkBouwjaar">http://bag.basisregistraties.overheid.nl/id/concept/OorspronkelijkBouwjaar</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Year</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_status" data-md-element="5167cf01-55b4-4c4b-a52b-0077fbc66d46" data-md-kind="Attribuutsoort">
<h6>status</h6>
<p><strong>Attribuutsoort status van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>status</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De fase van de levenscyclus van een pand, waarin het
betreffende pand zich bevindt.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De basisregistratie adressen en gebouwen bevat gegevens over zowel daadwerkelijk aanwezige panden, als nog tot stand te brengen en verdwenen panden. Om het onderscheid tussen de stadia in de levenscyclus van het pand te kunnen maken, wordt gebruik gemaakt van dit statusgegeven.

Funderingspecifieke informatie:

De status van een pand is mede bepalend of een pand relevant is in het kader van bijvoorbeeld risicomodellering of funderingsonderzoek. Onder andere panden in de status &#39;Bouwvergunning verleend&#39; en &#39;Pand gesloopt&#39; vallen buiten scope. Zie de Catalogus Basisregistratie Adressen en Gebouwen voor de lijst met pandstatussen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Status">http://bag.basisregistraties.overheid.nl/id/concept/Status</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand" data-md-ref="68e2add5-5683-498d-9967-cc7cda852411">StatusPand</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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

<section id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats" data-md-element="641c5804-6a95-4525-9187-d3ffcf4a6e08" data-md-kind="Objecttype">
<h4>Woonplaats</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Woonplaats</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een Woonplaats is een door het bevoegde gemeentelijke orgaan als zodanig aangewezen en van een naam voorzien gedeelte van het grondgebied van de gemeente.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Zie paragraaf 10.4 Catalogus BAG 2018 voor de interpretatie van de definitie van het objecttype Woonplaats.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Woonplaats">http://bag.basisregistraties.overheid.nl/id/concept/Woonplaats</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>De basisregistratie adressen en gebouwen bevat alle officieel als zodanig vastgestelde woonplaatsen op het Nederlandse grondgebied. Nieuwe woonplaatsen worden in de basisregistratie adressen en gebouwen opgenomen op basis van daartoe aangewezen brondocumenten waarin het ontstaan van de woonplaats als zodanig is vastgelegd. Daarnaast bevat de basisregistratie adressen en gebouwen alle geconstateerde woonplaatsen in de zin van artikel 2, tweede lid, onderdeel b, sub 3 van de wet. De gegevens over woonplaatsen blijven in de basisregistratie aanwezig, ook indien de woonplaats als zodanig wordt opgeheven. De basisregistratie bevat in principe geen gegevens over woonplaatsen die voor 1 juli 2009 zijn opgeheven.</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht attribuutsoorten van Woonplaats</h5>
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
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats_attribuutsoort_identificatie" data-md-ref="8ac84ea5-b21f-466d-bcbb-0479896cffba">identificatie</a>
</td>
<td>
De unieke aanduiding van een woonplaats, zoals opgenomen in de landelijke woonplaatsentabel.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats_attribuutsoort_naam" data-md-ref="0d2fc339-3fcc-4c86-8600-e4228c35df07">naam</a>
</td>
<td>
De benaming van een door het gemeentebestuur
aangewezen woonplaats.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
1..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Woonplaats</h5>
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats_attribuutsoort_identificatie" data-md-element="8ac84ea5-b21f-466d-bcbb-0479896cffba" data-md-kind="Attribuutsoort">
<h6>identificatie</h6>
<p><strong>Attribuutsoort identificatie van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats" data-md-ref="641c5804-6a95-4525-9187-d3ffcf4a6e08">Woonplaats</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>identificatie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De unieke aanduiding van een woonplaats, zoals opgenomen in de landelijke woonplaatsentabel.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Identificatie">http://bag.basisregistraties.overheid.nl/id/concept/Identificatie</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats_attribuutsoort_naam" data-md-element="0d2fc339-3fcc-4c86-8600-e4228c35df07" data-md-kind="Attribuutsoort">
<h6>naam</h6>
<p><strong>Attribuutsoort naam van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats" data-md-ref="641c5804-6a95-4525-9187-d3ffcf4a6e08">Woonplaats</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>naam</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De benaming van een door het gemeentebestuur
aangewezen woonplaats.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het maximale aantal te gebruiken tekens voor een benaming is tachtig. Het verdient aanbeveling te streven naar korte benamingen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Naam">http://bag.basisregistraties.overheid.nl/id/concept/Naam</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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

<section id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte" data-md-element="d2be4838-67d8-41ca-a92e-4948d0593865" data-md-kind="Objecttype">
<h4>Openbare ruimte</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Openbare ruimte</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een Openbare ruimte is een door het bevoegde gemeentelijke orgaan als zodanig aangewezen en van een naam voorziene buitenruimte die binnen één woonplaats is gelegen.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Als openbare ruimte worden onder meer aangemerkt wegen, water, spoorbanen en landschappelijke gebieden. Zie paragraaf 10.3 Catalogus BAG 2018 voor de interpretatie van de definitie van het objecttype Openbare ruimte.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/OpenbareRuimte">http://bag.basisregistraties.overheid.nl/id/concept/OpenbareRuimte</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>De basisregistratie adressen en gebouwen bevat alle officieel als zodanig aangewezen openbare ruimten op het Nederlands grondgebied. Nieuwe openbare ruimten worden in de basisregistratie adressen en gebouwen opgenomen op basis van daartoe aangewezen brondocumenten waarin het ontstaan van de openbare ruimte als zodanig is vastgelegd. Daarnaast bevat de basisregistratie adressen en gebouwen alle geconstateerde openbare ruimten in de zin van artikel 2, tweede lid, onderdeel b, sub 4 van de wet. De gegevens over openbare ruimten blijven in de basisregistratie adressen en gebouwen aanwezig, ook indien de openbare ruimte als zodanig wordt ingetrokken. De basisregistratie adressen en gebouwen bevat in principe geen gegevens over openbare ruimten die voor 1 juli 2009 zijn ingetrokken.</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht attribuutsoorten van Openbare ruimte</h5>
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
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte_attribuutsoort_identificatie" data-md-ref="28cd01fa-bc88-4479-8a4a-5c912ce81edf">identificatie</a>
</td>
<td>
De unieke aanduiding van een openbare ruimte.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte_attribuutsoort_naam" data-md-ref="3c031247-55be-43dd-903d-92a74f050f0c">naam</a>
</td>
<td>
Een naam die aan een openbare ruimte is toegekend in een daartoe strekkend formeel gemeentelijk besluit.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
1..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Openbare ruimte</h5>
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
Openbare ruimte <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte_relatiesoort_ligt_in" data-md-ref="0094ea86-9f7b-45fa-90b0-8ea4eadaac3e">ligt in</a>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats" data-md-ref="641c5804-6a95-4525-9187-d3ffcf4a6e08">Woonplaats</a>
[ 1 ]
</td>
<td>
Een openbare ruimte ligt in een woonplaats.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Openbare ruimte</h5>
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte_attribuutsoort_identificatie" data-md-element="28cd01fa-bc88-4479-8a4a-5c912ce81edf" data-md-kind="Attribuutsoort">
<h6>identificatie</h6>
<p><strong>Attribuutsoort identificatie van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte" data-md-ref="d2be4838-67d8-41ca-a92e-4948d0593865">Openbare ruimte</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>identificatie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De unieke aanduiding van een openbare ruimte.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Identificatie">http://bag.basisregistraties.overheid.nl/id/concept/Identificatie</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte_attribuutsoort_naam" data-md-element="3c031247-55be-43dd-903d-92a74f050f0c" data-md-kind="Attribuutsoort">
<h6>naam</h6>
<p><strong>Attribuutsoort naam van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte" data-md-ref="d2be4838-67d8-41ca-a92e-4948d0593865">Openbare ruimte</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>naam</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een naam die aan een openbare ruimte is toegekend in een daartoe strekkend formeel gemeentelijk besluit.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Naam">http://bag.basisregistraties.overheid.nl/id/concept/Naam</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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

<section class="notoc">
<h5>Details Relatiesoorten van Openbare ruimte</h5>
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte_relatiesoort_ligt_in" data-md-element="0094ea86-9f7b-45fa-90b0-8ea4eadaac3e" data-md-kind="Relatiesoort">
<h6>ligt in</h6>
<p><strong>Relatiesoort ligt in van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte" data-md-ref="d2be4838-67d8-41ca-a92e-4948d0593865">Openbare ruimte</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligt in</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een openbare ruimte ligt in een woonplaats.</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..*</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte" data-md-ref="d2be4838-67d8-41ca-a92e-4948d0593865">Openbare ruimte</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats" data-md-ref="641c5804-6a95-4525-9187-d3ffcf4a6e08">Woonplaats</a>
</td>
</tr>
<tbody>
</tbody>
</table>
<table style="width: 100%">
<caption>Constraints van ligt in</caption>
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Naam</th>
  <th>Specificatie</th>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte_relatiesoort_ligt_in_constraint_c1" data-md-element="550f37ae-1426-4fd1-8b2c-76b30ed26cc6" data-md-kind="Constraint">
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte_relatiesoort_ligt_in_constraint_c1" data-md-ref="550f37ae-1426-4fd1-8b2c-76b30ed26cc6">C1</a>
</td>
<td>
Dit gegeven dient te worden opgenomen op het moment dat een object is gelegen in een andere woonplaats dan de openbare ruimte waaraan de nummeraanduiding is gerelateerd.</td>
</tr>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-element="622791f0-309f-4757-bd97-57d1331f0d44" data-md-kind="Objecttype">
<h4>Nummeraanduiding</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Nummeraanduiding</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een Nummeraanduiding is een door het bevoegde gemeentelijke orgaan als zodanig toegekende aanduiding van een verblijfsobject, een standplaats of een ligplaats.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Nummeraanduidingen kunnen alleen worden toegekend aan als zodanig aangewezen adresseerbare objecttypen. De thans aangewezen adresseerbare objecttypen zijn verblijfsobjecten, standplaatsen en ligplaatsen. Zie paragraaf 10.2 Catalogus BAG 2018 voor de interpretatie van de definitie van het objecttype Nummeraanduiding.

Funderingspecifieke informatie:

Ieder verblijfsobject heeft een adres. Een adres in de BAG is een combinatie van een woonplaats, een openbare ruimte (bijv. een bepaalde straat) en een nummeraanduiding (bijv. het huisnummer 11b).

Ieder verblijfsobject heeft één hoofdadres en kan één of meer nevenadressen hebben.

Welke panden bij een adres (nummeraanduiding) horen, kan worden bepaald door na te gaan aan welke verblijfsobjecten (= adresseerbare objecten) een adres is gekoppeld, en van welke panden die verblijfsobjecten deel uitmaken.

Welke adressen bij een pand horen, kan worden bepaald door na te gaan welke verblijfsobjecten (= adresseerbare objecten) deel uitmaken van dat pand, en welke adressen (nummeraanduidingen) gekoppeld zijn aan die verblijfsobjecten.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Nummeraanduiding">http://bag.basisregistraties.overheid.nl/id/concept/Nummeraanduiding</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>De basisregistratie adressen en gebouwen bevat alle officieel als zodanig toegekende nummeraanduidingen op het Nederlandse grondgebied. Nieuwe nummeraanduidingen worden in de basisregistratie adressen en gebouwen opgenomen op basis van daartoe aangewezen brondocumenten waarin het ontstaan van de nummeraanduiding als zodanig is vastgelegd. Daarnaast bevat de basisregistratie adressen en gebouwen alle geconstateerde nummeraanduidingen in de zin van artikel 2, tweede lid, onderdeel b, sub 5 van de wet. De gegevens over nummeraanduidingen blijven in de basisregistratie adressen en gebouwen aanwezig, ook indien de nummeraanduiding als zodanig wordt ingetrokken. De basisregistratie adressen en gebouwen bevat in principe geen gegevens over nummeraanduidingen die voor 1 juli 2009 zijn ingetrokken.</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht attribuutsoorten van Nummeraanduiding</h5>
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
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_identificatie" data-md-ref="ec6d248c-68bb-45e6-a99f-9b750a591874">identificatie</a>
</td>
<td>
De unieke aanduiding van een nummeraanduiding.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_huisnummer" data-md-ref="081cb806-502f-4906-9788-329c808b8ba2">huisnummer</a>
</td>
<td>
Een door of namens het gemeentebestuur ten aanzien
van een adresseerbaar object toegekende nummering.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Integer</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_huisletter" data-md-ref="4c9ac52c-a255-4be8-b208-8716aa6070d6">huisletter</a>
</td>
<td>
Een door of namens het gemeentebestuur ten aanzien
van een adresseerbaar object toegekende toevoeging
aan een huisnummer in de vorm van een alfanumeriek
teken.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_huisnummertoevoeging" data-md-ref="06fe007e-6385-4b58-8d07-ad60d00fd0d5">huisnummertoevoeging</a>
</td>
<td>
Een door of namens het gemeentebestuur ten aanzien
van een adresseerbaar object toegekende nadere
toevoeging aan een huisnummer of een combinatie van
huisnummer en huisletter.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_postcode" data-md-ref="e0d305ec-cdd2-4990-bf5e-f55a9c2bd707">postcode</a>
</td>
<td>
De door PostNL vastgestelde code behorende bij een
bepaalde combinatie van een straatnaam en een
huisnummer.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_status" data-md-ref="2c9614f3-8caf-42f0-8411-a70b56cbbab3">status</a>
</td>
<td>
De fase van de levenscyclus van een nummeraanduiding, waarin de betreffende nummeraanduiding zich bevindt.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_naamgeving" data-md-ref="eac4d24b-3a17-4f78-bbfd-88586bb149fb">StatusNaamgeving</a>
</td>
<td>
1..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Nummeraanduiding</h5>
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
Nummeraanduiding <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_relatiesoort_ligt_in" data-md-ref="9501cede-8066-40fb-87ca-2e727da3e12a">ligt in</a>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats" data-md-ref="641c5804-6a95-4525-9187-d3ffcf4a6e08">Woonplaats</a>
[ 0..1 ]
</td>
<td>
Een adresseerbaar object ligt in een woonplaats.</td>
</tr>
<tr>
<td>
Nummeraanduiding <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_relatiesoort_ligt_aan" data-md-ref="13c0a10f-4afb-42df-8d37-6a048065763b">ligt aan</a>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte" data-md-ref="d2be4838-67d8-41ca-a92e-4948d0593865">Openbare ruimte</a>
[ 1 ]
</td>
<td>
Een adresseerbaar object ligt aan een openbare ruimte.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Nummeraanduiding</h5>
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_identificatie" data-md-element="ec6d248c-68bb-45e6-a99f-9b750a591874" data-md-kind="Attribuutsoort">
<h6>identificatie</h6>
<p><strong>Attribuutsoort identificatie van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>identificatie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De unieke aanduiding van een nummeraanduiding.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Elke nummeraanduiding waarvan gegevens zijn opgenomen in de basisregistratie adressen en gebouwen, wordt uniek aangeduid door middel van een identificatiecode.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Identificatie">http://bag.basisregistraties.overheid.nl/id/concept/Identificatie</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_huisnummer" data-md-element="081cb806-502f-4906-9788-329c808b8ba2" data-md-kind="Attribuutsoort">
<h6>huisnummer</h6>
<p><strong>Attribuutsoort huisnummer van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>huisnummer</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een door of namens het gemeentebestuur ten aanzien
van een adresseerbaar object toegekende nummering.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Huisnummer">http://bag.basisregistraties.overheid.nl/id/concept/Huisnummer</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Integer</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_huisletter" data-md-element="4c9ac52c-a255-4be8-b208-8716aa6070d6" data-md-kind="Attribuutsoort">
<h6>huisletter</h6>
<p><strong>Attribuutsoort huisletter van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>huisletter</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een door of namens het gemeentebestuur ten aanzien
van een adresseerbaar object toegekende toevoeging
aan een huisnummer in de vorm van een alfanumeriek
teken.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Huisletter">http://bag.basisregistraties.overheid.nl/id/concept/Huisletter</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_huisnummertoevoeging" data-md-element="06fe007e-6385-4b58-8d07-ad60d00fd0d5" data-md-kind="Attribuutsoort">
<h6>huisnummertoevoeging</h6>
<p><strong>Attribuutsoort huisnummertoevoeging van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>huisnummertoevoeging</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een door of namens het gemeentebestuur ten aanzien
van een adresseerbaar object toegekende nadere
toevoeging aan een huisnummer of een combinatie van
huisnummer en huisletter.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Huisnummertoevoeging">http://bag.basisregistraties.overheid.nl/id/concept/Huisnummertoevoeging</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_postcode" data-md-element="e0d305ec-cdd2-4990-bf5e-f55a9c2bd707" data-md-kind="Attribuutsoort">
<h6>postcode</h6>
<p><strong>Attribuutsoort postcode van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>postcode</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De door PostNL vastgestelde code behorende bij een
bepaalde combinatie van een straatnaam en een
huisnummer.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Postcode">http://bag.basisregistraties.overheid.nl/id/concept/Postcode</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_status" data-md-element="2c9614f3-8caf-42f0-8411-a70b56cbbab3" data-md-kind="Attribuutsoort">
<h6>status</h6>
<p><strong>Attribuutsoort status van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>status</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De fase van de levenscyclus van een nummeraanduiding, waarin de betreffende nummeraanduiding zich bevindt.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De basisregistratie adressen en gebouwen bevat gegevens over zowel bestaande nummeraanduidingen als ingetrokken nummeraanduidingen. Om het onderscheid tussen de stadia in de levenscyclus van de nummeraanduiding te kunnen maken, wordt gebruik gemaakt van dit statusgegeven.

Funderingspecifieke informatie:

De nummeraanduiding van een pand kan in gebruik zijn of kan ingetrokken zijn.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Status">http://bag.basisregistraties.overheid.nl/id/concept/Status</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_naamgeving" data-md-ref="eac4d24b-3a17-4f78-bbfd-88586bb149fb">StatusNaamgeving</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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

<section class="notoc">
<h5>Details Relatiesoorten van Nummeraanduiding</h5>
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_relatiesoort_ligt_in" data-md-element="9501cede-8066-40fb-87ca-2e727da3e12a" data-md-kind="Relatiesoort">
<h6>ligt in</h6>
<p><strong>Relatiesoort ligt in van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligt in</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een adresseerbaar object ligt in een woonplaats.</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..*</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats" data-md-ref="641c5804-6a95-4525-9187-d3ffcf4a6e08">Woonplaats</a>
</td>
</tr>
<tbody>
</tbody>
</table>
<table style="width: 100%">
<caption>Constraints van ligt in</caption>
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Naam</th>
  <th>Specificatie</th>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_relatiesoort_ligt_in_constraint_c1" data-md-element="cd618d98-e2ed-4d97-8bca-c53c363e8c40" data-md-kind="Constraint">
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_relatiesoort_ligt_in_constraint_c1" data-md-ref="cd618d98-e2ed-4d97-8bca-c53c363e8c40">C1</a>
</td>
<td>
Dit gegeven dient te worden opgenomen op het moment dat een object is gelegen in een andere woonplaats dan de openbare ruimte waaraan de nummeraanduiding is gerelateerd.</td>
</tr>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_relatiesoort_ligt_aan" data-md-element="13c0a10f-4afb-42df-8d37-6a048065763b" data-md-kind="Relatiesoort">
<h6>ligt aan</h6>
<p><strong>Relatiesoort ligt aan van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligt aan</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een adresseerbaar object ligt aan een openbare ruimte.</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..*</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte" data-md-ref="d2be4838-67d8-41ca-a92e-4948d0593865">Openbare ruimte</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-element="639d8900-ff45-42fa-8af3-36e3a3076156" data-md-kind="Objecttype">
<h4>Adresseerbaar object</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Adresseerbaar object</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een Adresseerbaar object is een (abstract) object waaraan adressen kunnen worden toegekend</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Funderingspecifieke informatie:

Een adresseerbaar object is in de BAG een verblijfsobject, een standplaats of een ligplaats. Voor de funderingsaanpak, en daarmee ook voor het Informatiemodel Funderingen, zijn standplaatsen en ligplaatsen buiten scope.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/AdresseerbaarObject">http://bag.basisregistraties.overheid.nl/id/concept/AdresseerbaarObject</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht relaties van Adresseerbaar object</h5>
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
Adresseerbaar object <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object_relatiesoort_heeft_als_nevenadres" data-md-ref="2ec8c6b4-02cf-4aa3-9774-ce0fd48b2f18">heeft als nevenadres</a>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a>
[ 0..* ]
</td>
<td>
Een adresseerbaar object heeft als nevenadres een nummeraanduiding.</td>
</tr>
<tr>
<td>
Adresseerbaar object <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object_relatiesoort_heeft_als_hoofdadres" data-md-ref="a4aae8c2-e195-420f-9042-a95f811ca773">heeft als hoofdadres</a>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a>
[ 1 ]
</td>
<td>
Een adresseerbaar object heeft als hoofadres een nummeraanduiding.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Adresseerbaar object</h5>
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object_relatiesoort_heeft_als_nevenadres" data-md-element="2ec8c6b4-02cf-4aa3-9774-ce0fd48b2f18" data-md-kind="Relatiesoort">
<h6>heeft als nevenadres</h6>
<p><strong>Relatiesoort heeft als nevenadres van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-ref="639d8900-ff45-42fa-8af3-36e3a3076156">Adresseerbaar object</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeft als nevenadres</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een adresseerbaar object heeft als nevenadres een nummeraanduiding.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Nevenadres">http://bag.basisregistraties.overheid.nl/id/concept/Nevenadres</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..*</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-ref="639d8900-ff45-42fa-8af3-36e3a3076156">Adresseerbaar object</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object_relatiesoort_heeft_als_hoofdadres" data-md-element="a4aae8c2-e195-420f-9042-a95f811ca773" data-md-kind="Relatiesoort">
<h6>heeft als hoofdadres</h6>
<p><strong>Relatiesoort heeft als hoofdadres van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-ref="639d8900-ff45-42fa-8af3-36e3a3076156">Adresseerbaar object</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeft als hoofdadres</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een adresseerbaar object heeft als hoofadres een nummeraanduiding.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Hoofdadres">http://bag.basisregistraties.overheid.nl/id/concept/Hoofdadres</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-ref="639d8900-ff45-42fa-8af3-36e3a3076156">Adresseerbaar object</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject" data-md-element="e12cd374-487f-4560-aa1a-a010d3b59345" data-md-kind="Objecttype">
<h5>Verblijfsobject</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Verblijfsobject</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een Verblijfsobject is de kleinste binnen één of meerdere panden gelegen en voor woon -, bedrijfsmatige - of recreatieve doeleinden geschikte eenheid van gebruik, die ontsloten wordt via een eigen toegang vanaf de openbare weg, een erf of een gedeelde verkeersruimte en die onderwerp kan zijn van rechtshandelingen.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Zie paragraaf 10.8 Catalogus BAG 2018 voor de interpretatie van de definitie van het objecttype Verblijfsobject.

Funderingspecifieke informatie:

In de BAG zijn adressen niet aan een pand gekoppeld, maar aan verblijfsobjecten die weer aan panden zijn gerelateerd. Een verblijfsobject is een zelfstandig bruikbare eenheid, met een eigen toegang.

Een pand omvat één of meer verblijfsobjecten. Als bijvoorbeeld een pand één woonhuis is, dan heeft het pand één verblijfsobject. Als bijvoorbeeld een pand op de begane grond een winkel heeft en twee appartementen erboven met elk een eigen toegang, dan heeft het pand drie verblijfsobjecten. Een verblijfsobject hoort meestal bij één pand maar kan deel uitmaken van meerdere panden.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Verblijfsobject">http://bag.basisregistraties.overheid.nl/id/concept/Verblijfsobject</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>De basisregistratie adressen en gebouwen omvat gegevens over alle verblijfsobjecten op het Nederlands grondgebied die voldoen aan bovenstaande objectdefinitie. Gegevens over een nieuw verblijfsobject worden in de basisregistratie adressen en gebouwen opgenomen bij verlening van de voor het realiseren van het verblijfsobject benodigde toestemming of het opmaken van een in artikel 10, onderdeel b van de wet genoemd document van constatering. De gegevens over verblijfsobjecten blijven in de basisregistratie adressen en gebouwen aanwezig, ook indien het verblijfsobject als zodanig niet meer aanwezig is. De basisregistratie adressen en gebouwen bevat in principe geen gegevens over verblijfsobjecten die op 1 juli 2009 niet meer als zodanig aanwezig waren.</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verblijfsobject</h5>
<table id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_generalisatie_adresseerbaar_object" data-md-element="4ff4c0b2-24b5-431a-8ab3-da36eb4cf612" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-ref="639d8900-ff45-42fa-8af3-36e3a3076156">Adresseerbaar object</a>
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
<h5>Overzicht attribuutsoorten van Verblijfsobject</h5>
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
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_attribuutsoort_identificatie" data-md-ref="a594cef4-dd50-4b99-8175-420b3f2f302d">identificatie</a>
</td>
<td>
De unieke aanduiding van een verblijfsobject.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_attribuutsoort_gebruiksdoel" data-md-ref="9a0937ef-ed99-4eb7-82bf-8f04e35c4db1">gebruiksdoel</a>
</td>
<td>
Een categorisering van de gebruiksdoelen van het betreffende verblijfsobject, zoals dit formeel door de overheid als zodanig is toegestaan.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel" data-md-ref="e19e70f1-a800-4d32-ac21-062c0d5c8b2a">Gebruiksdoel</a>
</td>
<td>
1..*</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_attribuutsoort_status" data-md-ref="e9071796-da8f-4573-b354-15fd3e8873ca">status</a>
</td>
<td>
De fase van de levenscyclus van een verblijfsobject, waarin het betreffende verblijfsobject zich bevindt.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject" data-md-ref="f9f1e64f-3e3b-4c86-9302-85bba51231d5">StatusVerblijfsobject</a>
</td>
<td>
1..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Verblijfsobject</h5>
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
Verblijfsobject <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_relatiesoort_maakt_deel_uit_van" data-md-ref="6af1d944-176e-47e9-a78d-a8b1568253ff">maakt deel uit van</a>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a>
[ 1..* ]
</td>
<td>
Een verblijfsobject maakt onderdeel uit van een pand.</td>
</tr>
<tr>
<td>
Verblijfsobject <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_generalisatie_adresseerbaar_object" data-md-ref="4ff4c0b2-24b5-431a-8ab3-da36eb4cf612">is specialisatie van</a>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-ref="639d8900-ff45-42fa-8af3-36e3a3076156">Adresseerbaar object</a>
</td>
<td>
Een Adresseerbaar object is een (abstract) object waaraan adressen kunnen worden toegekend</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Verblijfsobject</h5>
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_attribuutsoort_identificatie" data-md-element="a594cef4-dd50-4b99-8175-420b3f2f302d" data-md-kind="Attribuutsoort">
<h6>identificatie</h6>
<p><strong>Attribuutsoort identificatie van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject" data-md-ref="e12cd374-487f-4560-aa1a-a010d3b59345">Verblijfsobject</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>identificatie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De unieke aanduiding van een verblijfsobject.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Elk verblijfsobject waarvan gegevens zijn opgenomen in de basisregistratie gebouwen wordt uniek aangeduid door middel van een identificatiecode.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Identificatie">http://bag.basisregistraties.overheid.nl/id/concept/Identificatie</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_attribuutsoort_gebruiksdoel" data-md-element="9a0937ef-ed99-4eb7-82bf-8f04e35c4db1" data-md-kind="Attribuutsoort">
<h6>gebruiksdoel</h6>
<p><strong>Attribuutsoort gebruiksdoel van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject" data-md-ref="e12cd374-487f-4560-aa1a-a010d3b59345">Verblijfsobject</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>gebruiksdoel</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een categorisering van de gebruiksdoelen van het betreffende verblijfsobject, zoals dit formeel door de overheid als zodanig is toegestaan.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het gebruiksdoel zal initieel worden afgeleid uit de bouwkundige gebruiksfunctie conform de categorisering van het Bouwbesluit 2012 zoals deze in de bouwvergunning als zodanig is aangemerkt. Het gebruiksdoel dient niet te worden verward met de planologische bestemming en het feitelijk gebruik.

Funderingspecifieke informatie:

Voorbeelden van gebruiksdoelen zijn woonfunctie, kantoorfunctie, winkelfunctie. Als bijvoorbeeld een pand een winkel en twee appartementen omvat, dan heeft één verblijfsobject een winkelfunctie en de andere twee een woonfunctie.

In de BAG wordt het oorspronkelijke gebruiksdoel geregistreerd. Er is geen verplichting om iedere wijziging te registreren. Zie voor details hierover de Catalogus Basisregistratie Adressen en Gebouwen.

De scope van het Informatiemodel Funderingen zijn woningen. In termen van de BAG houdt dat in: panden die minimaal één verblijfsobject omvatten dat het gebruiksdoel &#39;woonfunctie&#39; heeft.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Gebruiksdoel">http://bag.basisregistraties.overheid.nl/id/concept/Gebruiksdoel</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel" data-md-ref="e19e70f1-a800-4d32-ac21-062c0d5c8b2a">Gebruiksdoel</a>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_attribuutsoort_status" data-md-element="e9071796-da8f-4573-b354-15fd3e8873ca" data-md-kind="Attribuutsoort">
<h6>status</h6>
<p><strong>Attribuutsoort status van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject" data-md-ref="e12cd374-487f-4560-aa1a-a010d3b59345">Verblijfsobject</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>status</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De fase van de levenscyclus van een verblijfsobject, waarin het betreffende verblijfsobject zich bevindt.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De BAG bevat gegevens over zowel daadwerkelijk aanwezige verblijfsobjecten, als nog tot stand te brengen en verdwenen verblijfsobjecten. Om het onderscheid tussen de stadia in de levenscyclus van het verblijfsobject te kunnen maken, wordt gebruik gemaakt van dit statusgegeven.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Status">http://bag.basisregistraties.overheid.nl/id/concept/Status</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject" data-md-ref="f9f1e64f-3e3b-4c86-9302-85bba51231d5">StatusVerblijfsobject</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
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

<section class="notoc">
<h5>Details Relatiesoorten van Verblijfsobject</h5>
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_relatiesoort_maakt_deel_uit_van" data-md-element="6af1d944-176e-47e9-a78d-a8b1568253ff" data-md-kind="Relatiesoort">
<h6>maakt deel uit van</h6>
<p><strong>Relatiesoort maakt deel uit van van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject" data-md-ref="e12cd374-487f-4560-aa1a-a010d3b59345">Verblijfsobject</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>maakt deel uit van</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een verblijfsobject maakt onderdeel uit van een pand.</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..*</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..*</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject" data-md-ref="e12cd374-487f-4560-aa1a-a010d3b59345">Verblijfsobject</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
</section>

### Keuzen tussen datatypen

<h4 id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_keuze_datatype__punt_of_vlak" data-md-element="bb057c38-ac72-424a-a245-d58318c7a187" data-md-kind="Keuze[Datatype]">PuntOfVlak</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>PuntOfVlak</td>
</tr>
<tbody>
</tbody>
</table>

<h4 id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_keuze_datatype__vlak_of_multivlak" data-md-element="cb48c522-315a-4abf-953d-8c4ec25b338a" data-md-kind="Keuze[Datatype]">VlakOfMultivlak</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>VlakOfMultivlak</td>
</tr>
<tbody>
</tbody>
</table>

### Primitieve datatypen

<h4 id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-element="2102c5fa-bbbc-4708-913b-3a802d9e644c" data-md-kind="Primitief datatype">AN</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>AN</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Datatype met een eigen naam, analoog aan CharacterString. De minimale lengte is tenminste een teken en de eerste positie mag geen spatie bevatten. Alle 335 tekens uit de gestandaardiseerde deelverzameling MES-1 van Unicode zijn toegestaan</td>
</tr>
<tbody>
</tbody>
</table>

### Enumeraties

<h4 id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand" data-md-element="68e2add5-5683-498d-9967-cc7cda852411" data-md-kind="Enumeratie">StatusPand</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>StatusPand</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een codering van de verschillende waarden die de status
van een pand kan aannemen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Status">http://bag.basisregistraties.overheid.nl/id/concept/Status</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van StatusPand</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_bouwvergunning_verleend" data-md-element="8b4d9d7d-dccc-4ecc-83e0-39185dcbaaaa" data-md-kind="Enumeratiewaarde">
<td>
Bouwvergunning verleend</td>
<td>
Een nieuw pand dat nog niet is gebouwd maar waarvoor wel een bouwvergunning is verleend.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_niet_gerealiseerd_pand" data-md-element="1a197c43-ed26-4e87-9c30-ca77e26e4346" data-md-kind="Enumeratiewaarde">
<td>
Niet gerealiseerd pand</td>
<td>
Een pand waarvoor een bouwvergunning was verleend, maar waarvan in een schriftelijke verklaring van een daartoe bevoegd ambtenaar is vastgesteld dat wordt afgezien van de bouw of waarvan de bouwvergunning is ingetrokken.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_bouw_gestart" data-md-element="be19a466-421a-4be2-9afb-cca62c7d810e" data-md-kind="Enumeratiewaarde">
<td>
Bouw gestart</td>
<td>
Een pand waarvan de aanvrager van de bouwvergunning heeft gemeld dat de bouw is gestart of waarvan in een schriftelijke verklaring van een daartoe bevoegd ambtenaar is vastgesteld dat de feitelijke bouw is aangevangen door minimaal de aanleg van de fundering (waartoe niet het bouwrijp maken van een terrein wordt gerekend).</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_pand_in_gebruik_niet_ingemeten_" data-md-element="cb82ec66-a1cb-4370-a1df-8f7d703dbee9" data-md-kind="Enumeratiewaarde">
<td>
Pand in gebruik (niet ingemeten)</td>
<td>
Een pand waarvan de aanvrager van de bouwvergunning heeft gemeld dat de bouw is voltooid of waarvan in een schriftelijke verklaring van een daartoe bevoegd ambtenaar is vastgesteld dat het pand feitelijk in gebruik is genomen voor bijvoorbeeld bewoning dan wel bedrijfsuitoefening of dat het weliswaar (nog) niet in gebruik is genomen maar naar het oordeel van de gemeente wel gebruiksgereed is.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_pand_in_gebruik" data-md-element="43baa6f4-b51b-4b44-917d-37c83f8f95bd" data-md-kind="Enumeratiewaarde">
<td>
Pand in gebruik</td>
<td>
Een pand dat feitelijk de status &quot;Pand in gebruik (niet ingemeten)&quot; had en waarvan de definitieve geometrie is ingemeten.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_verbouwing_pand" data-md-element="0cd84e03-236d-475a-bdfd-d7cde2f88723" data-md-kind="Enumeratiewaarde">
<td>
Verbouwing pand</td>
<td>
Een pand dat verbouwd wordt of waarvoor een vergunning tot verbouw is verleend.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_sloopvergunning_verleend" data-md-element="f6cd910c-1044-4543-a8d1-9174943ac425" data-md-kind="Enumeratiewaarde">
<td>
Sloopvergunning verleend</td>
<td>
Een pand waarvoor een sloopvergunning is verleend.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_pand_gesloopt" data-md-element="2c7dbbac-24ed-460d-84e0-13b5d93f5f3a" data-md-kind="Enumeratiewaarde">
<td>
Pand gesloopt</td>
<td>
Een pand waarvan de aanvrager van de sloopvergunning heeft gemeld dat de sloop is voltooid of in een schriftelijke verklaring van een daartoe bevoegd ambtenaar is vastgesteld dat het pand is gesloopt.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_pand_buiten_gebruik" data-md-element="4f756ec8-aa5e-4e69-ace3-73dbf4136ccc" data-md-kind="Enumeratiewaarde">
<td>
Pand buiten gebruik</td>
<td>
Een pand dat in dusdanige bouwkundige staat is dat niet te verwachten is dat het pand zal worden hersteld en weer in gebruik zal worden genomen.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_pand_ten_onrechte_opgevoerd" data-md-element="e9f40314-6f4a-4257-9f68-b778bf3587d4" data-md-kind="Enumeratiewaarde">
<td>
Pand ten onrechte opgevoerd</td>
<td>
</td>
</tr>
</tbody>
</table>

</section>

<h4 id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel" data-md-element="e19e70f1-a800-4d32-ac21-062c0d5c8b2a" data-md-kind="Enumeratie">Gebruiksdoel</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Gebruiksdoel</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een categorisering waarmee het gebruiksdoel van een object kan worden verbijzonderd.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Gebruiksdoel">http://bag.basisregistraties.overheid.nl/id/concept/Gebruiksdoel</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van Gebruiksdoel</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel_enumeratiewaarde_woonfunctie" data-md-element="bb2d387e-546b-4c44-81db-fd769b70c172" data-md-kind="Enumeratiewaarde">
<td>
woonfunctie</td>
<td>
Gebruiksfunctie voor het wonen.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel_enumeratiewaarde_bijeenkomstfunctie" data-md-element="f6115da7-ca7e-4d1a-8f20-5314962390c3" data-md-kind="Enumeratiewaarde">
<td>
bijeenkomstfunctie</td>
<td>
Gebruiksfunctie voor het samenkomen van mensen voor kunst, cultuur, godsdienst, communicatie, kinderopvang, het verstrekken van consumpties voor het gebruik ter plaatse en het aanschouwen van sport.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel_enumeratiewaarde_celfunctie" data-md-element="70851f13-6f33-41c9-8a60-edcf93bbe66d" data-md-kind="Enumeratiewaarde">
<td>
celfunctie</td>
<td>
Gebruiksfunctie voor dwangverblijf van mensen.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel_enumeratiewaarde_gezondheidszorgfunctie" data-md-element="bb488e8d-29f2-4e6b-8da1-a129b537b16f" data-md-kind="Enumeratiewaarde">
<td>
gezondheidszorgfunctie</td>
<td>
Gebruiksfunctie voor medisch onderzoek, verpleging, verzorging of behandeling.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel_enumeratiewaarde_industriefunctie" data-md-element="6b918832-b7ee-4da5-8566-140a7dd985db" data-md-kind="Enumeratiewaarde">
<td>
industriefunctie</td>
<td>
Gebruiksfunctie voor het bedrijfsmatig bewerken of opslaan van materialen en goederen, of voor agrarische doeleinden.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel_enumeratiewaarde_kantoorfunctie" data-md-element="53924edb-1dfb-4fec-b0ff-f0729966015e" data-md-kind="Enumeratiewaarde">
<td>
kantoorfunctie</td>
<td>
Gebruiksfunctie voor administratie.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel_enumeratiewaarde_logiesfunctie" data-md-element="543f60b9-28de-427b-a192-46c4a547b401" data-md-kind="Enumeratiewaarde">
<td>
logiesfunctie</td>
<td>
Gebruiksfunctie voor het bieden van recreatief verblijf of tijdelijk onderdak aan mensen.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel_enumeratiewaarde_onderwijsfunctie" data-md-element="52b079da-07df-404a-a662-d57f7806096a" data-md-kind="Enumeratiewaarde">
<td>
onderwijsfunctie</td>
<td>
Gebruiksfunctie voor het geven van onderwijs.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel_enumeratiewaarde_sportfunctie" data-md-element="f0a0d954-ea76-4b3e-a1ec-90d0dd32f0ee" data-md-kind="Enumeratiewaarde">
<td>
sportfunctie</td>
<td>
Gebruiksfunctie voor het beoefenen van sport.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel_enumeratiewaarde_winkelfunctie" data-md-element="e0d4b487-9f29-4c1e-a708-24a032c862da" data-md-kind="Enumeratiewaarde">
<td>
winkelfunctie</td>
<td>
Gebruiksfunctie voor het verhandelen van materialen, goederen of diensten.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel_enumeratiewaarde_overige_gebruiksfunctie" data-md-element="bb17bb30-2280-4344-96b7-3fcd6cbaa689" data-md-kind="Enumeratiewaarde">
<td>
overige gebruiksfunctie</td>
<td>
Niet in dit lid benoemde gebruiksfunctie voor activiteiten waarbij het verblijven van mensen een ondergeschikte rol speelt.</td>
</tr>
</tbody>
</table>

</section>

<h4 id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_naamgeving" data-md-element="eac4d24b-3a17-4f78-bbfd-88586bb149fb" data-md-kind="Enumeratie">StatusNaamgeving</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>StatusNaamgeving</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een aanduiding van alle waarden die de status van een openbare ruimte of een nummeraanduiding kan aannemen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Status">http://bag.basisregistraties.overheid.nl/id/concept/Status</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van StatusNaamgeving</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_naamgeving_enumeratiewaarde_naamgeving_uitgegeven" data-md-element="8af669fa-eb30-4785-ba7f-66579a101218" data-md-kind="Enumeratiewaarde">
<td>
Naamgeving uitgegeven</td>
<td>
Naam is uitgegeven door bevoegd gezag.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_naamgeving_enumeratiewaarde_naamgeving_ingetrokken" data-md-element="92be1f51-a039-44b4-bfaa-7fe69fd7f1c3" data-md-kind="Enumeratiewaarde">
<td>
Naamgeving ingetrokken</td>
<td>
Naam is ingetrokken door bevoegd gezag.</td>
</tr>
</tbody>
</table>

</section>

<h4 id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject" data-md-element="f9f1e64f-3e3b-4c86-9302-85bba51231d5" data-md-kind="Enumeratie">StatusVerblijfsobject</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>StatusVerblijfsobject</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een aanduiding van alle waarden die de status van een
verblijfsobject kan aannemen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Status">http://bag.basisregistraties.overheid.nl/id/concept/Status</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van StatusVerblijfsobject</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject_enumeratiewaarde_verblijfsobject_gevormd" data-md-element="5fba815e-e5c2-4485-be76-59c485103a51" data-md-kind="Enumeratiewaarde">
<td>
Verblijfsobject gevormd</td>
<td>
Een nieuw verblijfsobject dat deel gaat uitmaken van een nog niet gebouwd pand waarvoor een bouwvergunning is verleend of dat wordt gerealiseerd in een reeds bestaand pand.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject_enumeratiewaarde_niet_gerealiseerd_verblijfsobject" data-md-element="49812709-cb7e-4e3f-a747-015e36bd7e03" data-md-kind="Enumeratiewaarde">
<td>
Niet gerealiseerd verblijfsobject</td>
<td>
Een verblijfsobject in een pand waarvoor een bouwvergunning was verleend of dat gerealiseerd zou worden in een reeds bestaand pand, maar waarvan in een schriftelijke verklaring van een daartoe bevoegd ambtenaar is vastgesteld dat wordt afgezien van de bouw of waarvan de bouwvergunning is ingetrokken.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject_enumeratiewaarde_verblijfsobject_in_gebruik_niet_ingemeten_" data-md-element="e9a47bf2-a43a-4f0e-b82d-2dfa70c9566e" data-md-kind="Enumeratiewaarde">
<td>
Verblijfsobject in gebruik (niet ingemeten)</td>
<td>
Een verblijfsobject waarvan de aanvrager van de bouwvergunning heeft gemeld
dat de bouw is voltooid of waarvan in een schriftelijke verklaring van een daartoe bevoegd ambtenaar is vastgesteld dat het verblijfsobject feitelijk in gebruik is genomen voor bijvoorbeeld bewoning dan wel bedrijfsuitoefening of dat het weliswaar (nog) niet in gebruik is genomen maar naar het oordeel van de gemeente wel gebruiksgereed is.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject_enumeratiewaarde_verblijfsobject_in_gebruik" data-md-element="a470afba-cd6a-40b7-978a-fe9118854c13" data-md-kind="Enumeratiewaarde">
<td>
Verblijfsobject in gebruik</td>
<td>
Een verblijfsobject dat feitelijk de status &quot;Verblijfsobject in gebruik (niet ingemeten)&quot; had en
waarvan de definitieve geometrie is ingemeten.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject_enumeratiewaarde_verbouwing_verblijfsobject" data-md-element="813fde56-ce67-46e1-b51e-dc0b049dd5c7" data-md-kind="Enumeratiewaarde">
<td>
Verbouwing verblijfsobject</td>
<td>
Een verblijfsobject dat verbouwd wordt of waarvoor een vergunning tot verbouw is verleend.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject_enumeratiewaarde_verblijfsobject_ingetrokken" data-md-element="b5f774de-8751-4884-ad75-78cab48437f4" data-md-kind="Enumeratiewaarde">
<td>
Verblijfsobject ingetrokken</td>
<td>
Een verblijfsobject dat als zodanig opgehouden heeft te bestaan omdat de aanvrager van een sloopvergunning heeft gemeld dat de sloop is voltooid of in een schriftelijke verklaring van een daartoe bevoegd ambtenaar is vastgesteld dat het verblijfsobject als zodanig niet meer bestaat.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject_enumeratiewaarde_verblijfsobject_buiten_gebruik" data-md-element="0551fc83-8141-4beb-9155-378fa7a9aaff" data-md-kind="Enumeratiewaarde">
<td>
Verblijfsobject buiten gebruik</td>
<td>
Een verblijfsobject dat onderdeel uitmaakt van een pand dat in dusdanige bouwkundige staat is dat niet te verwachten is dat het pand zal worden hersteld en weer in gebruik zal worden genomen.</td>
</tr>
<tr id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject_enumeratiewaarde_verblijfsobject_ten_onrechte_opgevoerd" data-md-element="d55f68d1-c0d6-4ec2-aab3-8b6149c07ef5" data-md-kind="Enumeratiewaarde">
<td>
Verblijfsobject ten onrechte opgevoerd</td>
<td>
</td>
</tr>
</tbody>
</table>

</section>
