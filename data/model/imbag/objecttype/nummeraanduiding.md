<section id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-element="622791f0-309f-4757-bd97-57d1331f0d44" data-md-kind="Objecttype">
<h2>Nummeraanduiding</h2>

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
<td>Nummeraanduidingen kunnen alleen worden toegekend aan als zodanig aangewezen adresseerbare objecttypen. De thans aangewezen adresseerbare objecttypen zijn verblijfsobjecten, standplaatsen en ligplaatsen. Zie paragraaf 10.2 Catalogus BAG 2018 voor de interpretatie van de definitie van het objecttype Nummeraanduiding.</td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_identificatie" data-md-ref="ec6d248c-68bb-45e6-a99f-9b750a591874">identificatie</a>
</td>
<td>
De unieke aanduiding van een nummeraanduiding.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_huisnummer" data-md-ref="081cb806-502f-4906-9788-329c808b8ba2">huisnummer</a>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_huisletter" data-md-ref="4c9ac52c-a255-4be8-b208-8716aa6070d6">huisletter</a>
</td>
<td>
Een door of namens het gemeentebestuur ten aanzien
van een adresseerbaar object toegekende toevoeging
aan een huisnummer in de vorm van een alfanumeriek
teken.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_huisnummertoevoeging" data-md-ref="06fe007e-6385-4b58-8d07-ad60d00fd0d5">huisnummertoevoeging</a>
</td>
<td>
Een door of namens het gemeentebestuur ten aanzien
van een adresseerbaar object toegekende nadere
toevoeging aan een huisnummer of een combinatie van
huisnummer en huisletter.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_postcode" data-md-ref="e0d305ec-cdd2-4990-bf5e-f55a9c2bd707">postcode</a>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_status" data-md-ref="2c9614f3-8caf-42f0-8411-a70b56cbbab3">status</a>
</td>
<td>
De fase van de levenscyclus van een nummeraanduiding, waarin de betreffende nummeraanduiding zich bevindt.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_naamgeving" data-md-ref="eac4d24b-3a17-4f78-bbfd-88586bb149fb">StatusNaamgeving</a>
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
Nummeraanduiding <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_relatiesoort_ligt_in" data-md-ref="9501cede-8066-40fb-87ca-2e727da3e12a">ligt in</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats" data-md-ref="641c5804-6a95-4525-9187-d3ffcf4a6e08">Woonplaats</a>
[ 0..1 ]
</td>
<td>
Een adresseerbaar object ligt in een woonplaats.</td>
</tr>
<tr>
<td>
Nummeraanduiding <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_relatiesoort_ligt_aan" data-md-ref="13c0a10f-4afb-42df-8d37-6a048065763b">ligt aan</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte" data-md-ref="d2be4838-67d8-41ca-a92e-4948d0593865">Openbare ruimte</a>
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_identificatie" data-md-element="ec6d248c-68bb-45e6-a99f-9b750a591874" data-md-kind="Attribuutsoort">
<h6>identificatie</h6>
<p><strong>Attribuutsoort identificatie van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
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
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Ja</td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_huisnummer" data-md-element="081cb806-502f-4906-9788-329c808b8ba2" data-md-kind="Attribuutsoort">
<h6>huisnummer</h6>
<p><strong>Attribuutsoort huisnummer van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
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
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Ja</td>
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_huisletter" data-md-element="4c9ac52c-a255-4be8-b208-8716aa6070d6" data-md-kind="Attribuutsoort">
<h6>huisletter</h6>
<p><strong>Attribuutsoort huisletter van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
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
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Ja</td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_huisnummertoevoeging" data-md-element="06fe007e-6385-4b58-8d07-ad60d00fd0d5" data-md-kind="Attribuutsoort">
<h6>huisnummertoevoeging</h6>
<p><strong>Attribuutsoort huisnummertoevoeging van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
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
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Ja</td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_postcode" data-md-element="e0d305ec-cdd2-4990-bf5e-f55a9c2bd707" data-md-kind="Attribuutsoort">
<h6>postcode</h6>
<p><strong>Attribuutsoort postcode van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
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
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Ja</td>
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_attribuutsoort_status" data-md-element="2c9614f3-8caf-42f0-8411-a70b56cbbab3" data-md-kind="Attribuutsoort">
<h6>status</h6>
<p><strong>Attribuutsoort status van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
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
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Ja</td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_naamgeving" data-md-ref="eac4d24b-3a17-4f78-bbfd-88586bb149fb">StatusNaamgeving</a>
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_relatiesoort_ligt_in" data-md-element="9501cede-8066-40fb-87ca-2e727da3e12a" data-md-kind="Relatiesoort">
<h6>ligt in</h6>
<p><strong>Relatiesoort ligt in van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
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
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Funderingspecifieke informatie:

Ieder verblijfsobject heeft een adres. Een adres in de BAG is een combinatie van een woonplaats, een openbare ruimte (bijv. een bepaalde straat) en een nummeraanduiding (bijv. het huisnummer 11b).

Ieder verblijfsobject heeft één hoofdadres en kan één of meer nevenadressen hebben.

Welke panden bij een adres (nummeraanduiding) horen, kan worden bepaald door na te gaan aan welke verblijfsobjecten (= adresseerbare objecten) een adres is gekoppeld, en van welke panden die verblijfsobjecten deel uitmaken.

Welke adressen bij een pand horen, kan worden bepaald door na te gaan welke verblijfsobjecten (= adresseerbare objecten) deel uitmaken van dat pand, en welke adressen (nummeraanduidingen) gekoppeld zijn aan die verblijfsobjecten.</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..*</td>
</tr>
<tr data-md-field="unidirectioneel">
<th>Unidirectioneel</th>
<td>Ja</td>
</tr>
<tr data-md-field="aggregatietype">
<th>Aggregatietype</th>
<td>Geen</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_woonplaats" data-md-ref="641c5804-6a95-4525-9187-d3ffcf4a6e08">Woonplaats</a>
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
<tr id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_relatiesoort_ligt_in_constraint_c1" data-md-element="cd618d98-e2ed-4d97-8bca-c53c363e8c40" data-md-kind="Constraint">
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_relatiesoort_ligt_in_constraint_c1" data-md-ref="cd618d98-e2ed-4d97-8bca-c53c363e8c40">C1</a>
</td>
<td>
Dit gegeven dient te worden opgenomen op het moment dat een object is gelegen in een andere woonplaats dan de openbare ruimte waaraan de nummeraanduiding is gerelateerd.</td>
</tr>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding_relatiesoort_ligt_aan" data-md-element="13c0a10f-4afb-42df-8d37-6a048065763b" data-md-kind="Relatiesoort">
<h6>ligt aan</h6>
<p><strong>Relatiesoort ligt aan van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a></strong></p><table style="width: 100%">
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
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Nee</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..*</td>
</tr>
<tr data-md-field="unidirectioneel">
<th>Unidirectioneel</th>
<td>Ja</td>
</tr>
<tr data-md-field="aggregatietype">
<th>Aggregatietype</th>
<td>Geen</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_openbare_ruimte" data-md-ref="d2be4838-67d8-41ca-a92e-4948d0593865">Openbare ruimte</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
