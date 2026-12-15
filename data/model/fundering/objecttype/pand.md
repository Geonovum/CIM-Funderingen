<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand" data-md-element="a38199bc-c88a-4e9a-8bc6-29a45c144251" data-md-kind="Objecttype">
<h2>Pand</h2>

<figure data-md-diagram="0bdf254d-bdc6-4063-8167-15c9d0e4b174">
<div data-include="data/model/fundering/objecttype/pand.pand-detail.svg" data-include-format="html"><img src="data/model/fundering/objecttype/pand.pand-detail.png" alt="Pand (Detail)" loading="lazy"></div>
<figcaption>Pand (Detail)</figcaption>
</figure>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Pand</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een pand is een kleinste bij de totstandkoming functioneel en bouwkundig-constructief zelfstandige eenheid die direct en duurzaam met de aarde is verbonden en betreedbaar en afsluitbaar is.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/pand">https://definities.geostandaarden.nl/fundering/begrip/pand</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Pand</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand_generalisatie_pand" data-md-element="f6d496ce-acd2-44e9-8b2b-157405cb1b7e" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand_attribuutsoort_bouwtekening" data-md-ref="52eedaba-ac63-40a4-a53b-5645b5a591e3">bouwtekening</a>
</td>
<td>
Tekening waarop is vastgelegd hoe een bouwwerk of een onderdeel daarvan is of wordt uitgevoerd.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/geonovum-datatypen/#global_class_datatypenoverig_URL"> URL</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand_attribuutsoort_pandtype" data-md-ref="12678a15-5fab-4b4e-bba3-9513667dd27f">pandtype</a>
</td>
<td>
Classificatie van een pand op basis van de bouwkundige verschijningsvorm en de constructieve samenhang met omliggende panden.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_pandtype" data-md-ref="694f096f-e4bd-43e0-84dc-e557170e086c">Pandtype</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Pand</h5>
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
Pand <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand_generalisatie_pand" data-md-ref="f6d496ce-acd2-44e9-8b2b-157405cb1b7e">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a>
</td>
<td>
Een Pand is de kleinste, bij de totstandkoming functioneel en bouwkundig-constructief zelfstandige eenheid die direct en duurzaam met de aarde is verbonden en betreedbaar en afsluitbaar is.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Pand</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand_attribuutsoort_bouwtekening" data-md-element="52eedaba-ac63-40a4-a53b-5645b5a591e3" data-md-kind="Attribuutsoort">
<h6>bouwtekening</h6>
<p><strong>Attribuutsoort bouwtekening van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand" data-md-ref="a38199bc-c88a-4e9a-8bc6-29a45c144251">Pand</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>bouwtekening</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Tekening waarop is vastgelegd hoe een bouwwerk of een onderdeel daarvan is of wordt uitgevoerd.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een bouwtekening van een pand kan informatie bevatten over het type, de afmetingen en de diepte van de funderingsconstructie.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/bouwtekening">https://definities.geostandaarden.nl/fundering/begrip/bouwtekening</a></td>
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
<a class="external-link" href="https://geonovum.github.io/geonovum-datatypen/#global_class_datatypenoverig_URL"> URL</a>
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand_attribuutsoort_pandtype" data-md-element="12678a15-5fab-4b4e-bba3-9513667dd27f" data-md-kind="Attribuutsoort">
<h6>pandtype</h6>
<p><strong>Attribuutsoort pandtype van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand" data-md-ref="a38199bc-c88a-4e9a-8bc6-29a45c144251">Pand</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>pandtype</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Classificatie van een pand op basis van de bouwkundige verschijningsvorm en de constructieve samenhang met omliggende panden.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een pandtype wordt gebruikt om panden in categorieën in te delen die relevant zijn voor funderingsonderzoek en risicomodellering. Ieder pand wordt geclassificeerd in één pandtype. Voorbeelden zijn alleenstaand pand, seriematig rijtjespand, niet-seriematig rijtjespand.
De classificatie van een pand als seriematig of niet-seriematig rijtjespand geeft een indicatie van de mogelijke onderlinge beïnvloeding van funderingen. Uit deze classificatie kan niet worden afgeleid of en in welke mate panden daadwerkelijk elkaars fundering beïnvloeden.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/pandtype">https://definities.geostandaarden.nl/fundering/begrip/pandtype</a></td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_pandtype" data-md-ref="694f096f-e4bd-43e0-84dc-e557170e086c">Pandtype</a>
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
<td>Ja</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
