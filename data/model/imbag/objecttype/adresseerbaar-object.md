<section id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-element="639d8900-ff45-42fa-8af3-36e3a3076156" data-md-kind="Objecttype">
<h2>Adresseerbaar object</h2>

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
Adresseerbaar object <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object_relatiesoort_heeft_als_nevenadres" data-md-ref="2ec8c6b4-02cf-4aa3-9774-ce0fd48b2f18">heeft als nevenadres</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a>
[ 0..* ]
</td>
<td>
Een adresseerbaar object heeft als nevenadres een nummeraanduiding.</td>
</tr>
<tr>
<td>
Adresseerbaar object <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object_relatiesoort_heeft_als_hoofdadres" data-md-ref="a4aae8c2-e195-420f-9042-a95f811ca773">heeft als hoofdadres</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a>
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object_relatiesoort_heeft_als_nevenadres" data-md-element="2ec8c6b4-02cf-4aa3-9774-ce0fd48b2f18" data-md-kind="Relatiesoort">
<h6>heeft als nevenadres</h6>
<p><strong>Relatiesoort heeft als nevenadres van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-ref="639d8900-ff45-42fa-8af3-36e3a3076156">Adresseerbaar object</a></strong></p><table style="width: 100%">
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
<td>0..*</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..1</td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-ref="639d8900-ff45-42fa-8af3-36e3a3076156">Adresseerbaar object</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object_relatiesoort_heeft_als_hoofdadres" data-md-element="a4aae8c2-e195-420f-9042-a95f811ca773" data-md-kind="Relatiesoort">
<h6>heeft als hoofdadres</h6>
<p><strong>Relatiesoort heeft als hoofdadres van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-ref="639d8900-ff45-42fa-8af3-36e3a3076156">Adresseerbaar object</a></strong></p><table style="width: 100%">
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
<td>0..1</td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-ref="639d8900-ff45-42fa-8af3-36e3a3076156">Adresseerbaar object</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_nummeraanduiding" data-md-ref="622791f0-309f-4757-bd97-57d1331f0d44">Nummeraanduiding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject" data-md-element="e12cd374-487f-4560-aa1a-a010d3b59345" data-md-kind="Objecttype">
<h3>Verblijfsobject</h3>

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
<tr data-md-field="populatie">
<th>Populatie</th>
<td>De basisregistratie adressen en gebouwen omvat gegevens over alle verblijfsobjecten op het Nederlands grondgebied die voldoen aan bovenstaande objectdefinitie. Gegevens over een nieuw verblijfsobject worden in de basisregistratie adressen en gebouwen opgenomen bij verlening van de voor het realiseren van het verblijfsobject benodigde toestemming of het opmaken van een in artikel 10, onderdeel b van de wet genoemd document van constatering. De gegevens over verblijfsobjecten blijven in de basisregistratie adressen en gebouwen aanwezig, ook indien het verblijfsobject als zodanig niet meer aanwezig is. De basisregistratie adressen en gebouwen bevat in principe geen gegevens over verblijfsobjecten die op 1 juli 2009 niet meer als zodanig aanwezig waren.</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verblijfsobject</h5>
<table id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_generalisatie_adresseerbaar_object" data-md-element="4ff4c0b2-24b5-431a-8ab3-da36eb4cf612" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-ref="639d8900-ff45-42fa-8af3-36e3a3076156">Adresseerbaar object</a>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_attribuutsoort_identificatie" data-md-ref="a594cef4-dd50-4b99-8175-420b3f2f302d">identificatie</a>
</td>
<td>
De unieke aanduiding van een verblijfsobject.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_attribuutsoort_gebruiksdoel" data-md-ref="9a0937ef-ed99-4eb7-82bf-8f04e35c4db1">gebruiksdoel</a>
</td>
<td>
Een categorisering van de gebruiksdoelen van het betreffende verblijfsobject, zoals dit formeel door de overheid als zodanig is toegestaan.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel" data-md-ref="e19e70f1-a800-4d32-ac21-062c0d5c8b2a">Gebruiksdoel</a>
</td>
<td>
1..*</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_attribuutsoort_status" data-md-ref="e9071796-da8f-4573-b354-15fd3e8873ca">status</a>
</td>
<td>
De fase van de levenscyclus van een verblijfsobject, waarin het betreffende verblijfsobject zich bevindt.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject" data-md-ref="f9f1e64f-3e3b-4c86-9302-85bba51231d5">StatusVerblijfsobject</a>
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
Verblijfsobject <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_relatiesoort_maakt_deel_uit_van" data-md-ref="6af1d944-176e-47e9-a78d-a8b1568253ff">maakt deel uit van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a>
[ 1..* ]
</td>
<td>
Een verblijfsobject maakt onderdeel uit van een pand.</td>
</tr>
<tr>
<td>
Verblijfsobject <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_generalisatie_adresseerbaar_object" data-md-ref="4ff4c0b2-24b5-431a-8ab3-da36eb4cf612">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_adresseerbaar_object" data-md-ref="639d8900-ff45-42fa-8af3-36e3a3076156">Adresseerbaar object</a>
</td>
<td>
Een Adresseerbaar object is een (abstract) object waaraan adressen kunnen worden toegekend</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Verblijfsobject</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_attribuutsoort_identificatie" data-md-element="a594cef4-dd50-4b99-8175-420b3f2f302d" data-md-kind="Attribuutsoort">
<h6>identificatie</h6>
<p><strong>Attribuutsoort identificatie van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject" data-md-ref="e12cd374-487f-4560-aa1a-a010d3b59345">Verblijfsobject</a></strong></p><table style="width: 100%">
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_attribuutsoort_gebruiksdoel" data-md-element="9a0937ef-ed99-4eb7-82bf-8f04e35c4db1" data-md-kind="Attribuutsoort">
<h6>gebruiksdoel</h6>
<p><strong>Attribuutsoort gebruiksdoel van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject" data-md-ref="e12cd374-487f-4560-aa1a-a010d3b59345">Verblijfsobject</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_gebruiksdoel" data-md-ref="e19e70f1-a800-4d32-ac21-062c0d5c8b2a">Gebruiksdoel</a>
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_attribuutsoort_status" data-md-element="e9071796-da8f-4573-b354-15fd3e8873ca" data-md-kind="Attribuutsoort">
<h6>status</h6>
<p><strong>Attribuutsoort status van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject" data-md-ref="e12cd374-487f-4560-aa1a-a010d3b59345">Verblijfsobject</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_verblijfsobject" data-md-ref="f9f1e64f-3e3b-4c86-9302-85bba51231d5">StatusVerblijfsobject</a>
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject_relatiesoort_maakt_deel_uit_van" data-md-element="6af1d944-176e-47e9-a78d-a8b1568253ff" data-md-kind="Relatiesoort">
<h6>maakt deel uit van</h6>
<p><strong>Relatiesoort maakt deel uit van van <a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject" data-md-ref="e12cd374-487f-4560-aa1a-a010d3b59345">Verblijfsobject</a></strong></p><table style="width: 100%">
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
<td>1..*</td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_verblijfsobject" data-md-ref="e12cd374-487f-4560-aa1a-a010d3b59345">Verblijfsobject</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
</section>
