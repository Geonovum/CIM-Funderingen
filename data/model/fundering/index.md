<h2 id="informatiemodel_informatiemodel_funderingen_domein_fundering" data-md-element="d5b79c53-de12-4a23-9958-67fe7bf70ad5" data-md-kind="Domein">Domein Fundering</h2>

<figure data-md-diagram="d6c37e50-97dc-4e50-9450-ba879b5191f6">
<div data-include="data/model/fundering/package-view.svg" data-include-format="html"><img src="data/model/fundering/package-view.png" alt="Domein Fundering" loading="lazy"></div>
<figcaption>Domein Fundering</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand" data-md-element="a38199bc-c88a-4e9a-8bc6-29a45c144251" data-md-kind="Objecttype">
<h4>Pand</h4>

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

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-element="9c0db91c-3fd9-422c-ba0c-461e5758aefc" data-md-kind="Objecttype">
<h4>Funderingsconstructie</h4>

<figure data-md-diagram="1855f934-4721-46c4-9e90-53eeeca6b81e">
<div data-include="data/model/fundering/objecttype/funderingsconstructie.funderingsconstructie-detail.svg" data-include-format="html"><img src="data/model/fundering/objecttype/funderingsconstructie.funderingsconstructie-detail.png" alt="Funderingsconstructie (Detail)" loading="lazy"></div>
<figcaption>Funderingsconstructie (Detail)</figcaption>
</figure>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Funderingsconstructie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Constructie die de belastingen van één of meer panden of delen ervan overdraagt aan de ondergrond, van één funderingstype is en als één samenhangend geheel is gerealiseerd.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een funderingsconstructie wordt als één geheel beschouwd op basis van de wijze waarop deze is gerealiseerd. Bepalend is dat de constructie als één samenhangend geheel tot stand is gebracht. Dit hoeft niet op één tijdstip te zijn gebeurd.
Een funderingsconstructie is van één funderingstype. Een funderingstype is nooit een hybride c.q. een gemengd type. Als een pand op verschillende manieren is gefundeerd, dan is er sprake van meerdere funderingsconstructies, elk van een homogeen type.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/funderingsconstructie">https://definities.geostandaarden.nl/fundering/begrip/funderingsconstructie</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Funderingsconstructie</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_generalisatie_constructie" data-md-element="ec348b98-1130-411f-a9fe-762b4da6656d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_constructie" data-md-ref="50512610-75a0-4946-88ea-260ecf19cdd7">Constructie (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<h5>Overzicht attribuutsoorten van Funderingsconstructie</h5>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_attribuutsoort_aanlegniveau" data-md-ref="191af0b0-d133-42b6-b9a8-2b87089098bd">aanlegniveau</a>
</td>
<td>
Het niveau van de onderkant van het funderingselement ten opzichte van NAP.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Decimal</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_attribuutsoort_bovenkant_fundering" data-md-ref="8affa587-5add-4e7c-b1b8-9cd2a78f0052">bovenkant fundering</a>
</td>
<td>
De hoogte of het niveau ten opzichte van NAP van het hoogste punt of gedeelte van het funderingshout of bovenkant paal/oplanger bij betonbalken.</td>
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
<h5>Overzicht relaties van Funderingsconstructie</h5>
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
Funderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_relatiesoort_draagt" data-md-ref="28fda92e-09de-48b4-a1de-34ed5311c98a">draagt</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand" data-md-ref="a38199bc-c88a-4e9a-8bc6-29a45c144251">Pand</a>
[ 1..* ]
</td>
<td>
De funderingsconstructie draagt de belastingen van het gerelateerde pand over aan de ondergrond.</td>
</tr>
<tr>
<td>
Funderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_relatiesoort_draagt_panden_van" data-md-ref="84b6f96e-a1ea-4f52-ac38-74f441299471">draagt panden van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingseenheid" data-md-ref="7a71519c-3e5f-4b5d-b7af-3a6e16a3b55b">Funderingseenheid</a>
[ 1 ]
</td>
<td>
De funderingsconstructie draagt de belastingen van panden van de gerelateerde funderingseenheid over aan de ondergrond.</td>
</tr>
<tr>
<td>
Funderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_relatiesoort_is_gekoppeld_aan" data-md-ref="8337aa3c-7af6-483b-8a29-450e7138799d">is gekoppeld aan</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a>
[ 0..* ]
</td>
<td>
De funderingsconstructie is constructief verbonden met de gerelateerde funderingsconstructie, waardoor onderling belastingen kunnen worden overgedragen.</td>
</tr>
<tr>
<td>
Funderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_generalisatie_constructie" data-md-ref="ec348b98-1130-411f-a9fe-762b4da6656d">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_constructie" data-md-ref="50512610-75a0-4946-88ea-260ecf19cdd7">Constructie (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Funderingsconstructie</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_attribuutsoort_aanlegniveau" data-md-element="191af0b0-d133-42b6-b9a8-2b87089098bd" data-md-kind="Attribuutsoort">
<h6>aanlegniveau</h6>
<p><strong>Attribuutsoort aanlegniveau van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>aanlegniveau</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Het niveau van de onderkant van het funderingselement ten opzichte van NAP.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/aanlegniveau">https://definities.geostandaarden.nl/fundering/begrip/aanlegniveau</a></td>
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_attribuutsoort_bovenkant_fundering" data-md-element="8affa587-5add-4e7c-b1b8-9cd2a78f0052" data-md-kind="Attribuutsoort">
<h6>bovenkant fundering</h6>
<p><strong>Attribuutsoort bovenkant fundering van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>bovenkant fundering</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De hoogte of het niveau ten opzichte van NAP van het hoogste punt of gedeelte van het funderingshout of bovenkant paal/oplanger bij betonbalken.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/aanleghoogte">https://definities.geostandaarden.nl/fundering/begrip/aanleghoogte</a></td>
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

<section class="notoc">
<h5>Details Relatiesoorten van Funderingsconstructie</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_relatiesoort_draagt" data-md-element="28fda92e-09de-48b4-a1de-34ed5311c98a" data-md-kind="Relatiesoort">
<h6>draagt</h6>
<p><strong>Relatiesoort draagt van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>draagt</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De funderingsconstructie draagt de belastingen van het gerelateerde pand over aan de ondergrond.</td>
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
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..*</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>1..*</td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand" data-md-ref="a38199bc-c88a-4e9a-8bc6-29a45c144251">Pand</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_relatiesoort_draagt_panden_van" data-md-element="84b6f96e-a1ea-4f52-ac38-74f441299471" data-md-kind="Relatiesoort">
<h6>draagt panden van</h6>
<p><strong>Relatiesoort draagt panden van van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>draagt panden van</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De funderingsconstructie draagt de belastingen van panden van de gerelateerde funderingseenheid over aan de ondergrond.</td>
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
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>1</td>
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
<td>Ja</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingseenheid" data-md-ref="7a71519c-3e5f-4b5d-b7af-3a6e16a3b55b">Funderingseenheid</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_relatiesoort_is_gekoppeld_aan" data-md-element="8337aa3c-7af6-483b-8a29-450e7138799d" data-md-kind="Relatiesoort">
<h6>is gekoppeld aan</h6>
<p><strong>Relatiesoort is gekoppeld aan van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>is gekoppeld aan</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De funderingsconstructie is constructief verbonden met de gerelateerde funderingsconstructie, waardoor onderling belastingen kunnen worden overgedragen.</td>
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
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..*</td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_diepe_funderingsconstructie" data-md-element="3c98ec2b-97a3-4b6e-abe7-099da2fdcd29" data-md-kind="Objecttype">
<h5>Diepe funderingsconstructie</h5>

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
<h6>Houten paalfunderingsconstructie</h6>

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

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_amsterdamse_paalfunderingsconstructie" data-md-element="25a3f37a-adbc-43d8-b307-ccdd8a93da39" data-md-kind="Objecttype" class="notoc">
<h6>Amsterdamse paalfunderingsconstructie</h6>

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

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_rotterdamse_paalfunderingsconstructie" data-md-element="af3c29dc-87e1-45a5-94fa-91fc5c06f61b" data-md-kind="Objecttype" class="notoc">
<h6>Rotterdamse paalfunderingsconstructie</h6>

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
<h6>Betonnen paalfunderingsconstructie</h6>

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
<h6>Stalen paalfunderingsconstructie</h6>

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

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie" data-md-element="22eddc3a-cb2d-424e-96d8-57a2847be58f" data-md-kind="Objecttype">
<h5>Ondiepe funderingsconstructie</h5>

<figure data-md-diagram="2c866688-99da-4065-9d20-95746d9901fb">
<div data-include="data/model/fundering/objecttype/ondiepe-funderingsconstructie.ondiepe-funderingsconstructie-detail.svg" data-include-format="html"><img src="data/model/fundering/objecttype/ondiepe-funderingsconstructie.ondiepe-funderingsconstructie-detail.png" alt="Ondiepe funderingsconstructie (Detail)" loading="lazy"></div>
<figcaption>Ondiepe funderingsconstructie (Detail)</figcaption>
</figure>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Ondiepe funderingsconstructie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Funderingsconstructie waarbij de funderingselementen de krachten direct, zonder tussenkomst van palen, overdragen op de ondergrond.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Volgens NEN 9997-1 is sprake van een fundering op staal als de gronddekking ten hoogste vijfmaal de kleinste afmeting in het horizontale vlak op het aanlegniveau bedraagt. Voorbeelden zijn plaat-, strook- en poerfunderingen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/ondiepe_funderingsconstructie">https://definities.geostandaarden.nl/fundering/begrip/ondiepe_funderingsconstructie</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Ondiepe funderingsconstructie</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie_generalisatie_funderingsconstructie" data-md-element="0dcb59ab-3e07-4ab9-aa72-cd95ca8ed86d" data-md-kind="Generalisatie" style="width: 100%">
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
<h5>Overzicht relaties van Ondiepe funderingsconstructie</h5>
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
Ondiepe funderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie_generalisatie_funderingsconstructie" data-md-ref="0dcb59ab-3e07-4ab9-aa72-cd95ca8ed86d">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a>
</td>
<td>
Constructie die de belastingen van één of meer panden of delen ervan overdraagt aan de ondergrond, van één funderingstype is en als één samenhangend geheel is gerealiseerd.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_plaatfunderingsconstructie" data-md-element="1b38b99d-d76c-4f4d-a994-33dc17c4996b" data-md-kind="Objecttype">
<h6>Plaatfunderingsconstructie</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Plaatfunderingsconstructie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Ondiepe funderingsconstructie in de vorm van een doorlopende plaat van gewapend beton die het gehele bouwwerk draagt.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een plaatfunderingsconstructie kan geschikt zijn voor zowel lichte als zwaardere gebouwen, mits de bodem voldoende draagkracht heeft. Op matig draagkrachtige grond kan het een alternatief zijn voor strokenfunderingen. Voor zeer slappe grond is echter meestal een paalfundering nodig.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/plaatfunderingsconstructie">https://definities.geostandaarden.nl/fundering/begrip/plaatfunderingsconstructie</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Plaatfunderingsconstructie</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_plaatfunderingsconstructie_generalisatie_ondiepe_funderingsconstructie" data-md-element="32bd0a5d-862e-4068-9615-206b460fb9b0" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie" data-md-ref="22eddc3a-cb2d-424e-96d8-57a2847be58f">Ondiepe funderingsconstructie</a>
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
<h5>Overzicht attribuutsoorten van Plaatfunderingsconstructie</h5>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_plaatfunderingsconstructie_attribuutsoort_betontype" data-md-ref="8dc425e2-6743-4638-abc9-95450361948c">betontype</a>
</td>
<td>
Classificatie van beton op basis van de aanwezigheid van wapening.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_betontype" data-md-ref="3b4e59b7-8a6e-4cbc-8b6e-4176b5600a13">Betontype</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_plaatfunderingsconstructie_attribuutsoort_vorstrand" data-md-ref="59b50315-27d2-485e-afc5-d61d7cd4cbaf">vorstrand</a>
</td>
<td>
Verdiepte rand van een ondiepe funderingsconstructie waarmee een vorstvrij aanlegniveau wordt bereikt.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Boolean</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Plaatfunderingsconstructie</h5>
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
Plaatfunderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_plaatfunderingsconstructie_generalisatie_ondiepe_funderingsconstructie" data-md-ref="32bd0a5d-862e-4068-9615-206b460fb9b0">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie" data-md-ref="22eddc3a-cb2d-424e-96d8-57a2847be58f">Ondiepe funderingsconstructie</a>
</td>
<td>
Funderingsconstructie waarbij de funderingselementen de krachten direct, zonder tussenkomst van palen, overdragen op de ondergrond.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Plaatfunderingsconstructie</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_plaatfunderingsconstructie_attribuutsoort_betontype" data-md-element="8dc425e2-6743-4638-abc9-95450361948c" data-md-kind="Attribuutsoort">
<h6>betontype</h6>
<p><strong>Attribuutsoort betontype van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_plaatfunderingsconstructie" data-md-ref="1b38b99d-d76c-4f4d-a994-33dc17c4996b">Plaatfunderingsconstructie</a></strong></p><table style="width: 100%">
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_plaatfunderingsconstructie_attribuutsoort_vorstrand" data-md-element="59b50315-27d2-485e-afc5-d61d7cd4cbaf" data-md-kind="Attribuutsoort">
<h6>vorstrand</h6>
<p><strong>Attribuutsoort vorstrand van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_plaatfunderingsconstructie" data-md-ref="1b38b99d-d76c-4f4d-a994-33dc17c4996b">Plaatfunderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>vorstrand</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verdiepte rand van een ondiepe funderingsconstructie waarmee een vorstvrij aanlegniveau wordt bereikt.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een vorstrand reikt meestal tot 60 à 80 cm onder het maaiveld. Hiermee wordt de fundering onder de vorstgrens gebracht, zodat de grond eronder niet kan bevriezen en opvriezen. Bevriezing van vochtige grond kan namelijk leiden tot zettingen en scheurvorming. Soms wordt de vorstrand gecombineerd met isolatie voor extra bescherming.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/vorstrand">https://definities.geostandaarden.nl/fundering/begrip/vorstrand</a></td>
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
</section>

</section>

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_strokenfunderingsconstructie" data-md-element="178c0149-cd6a-4007-9491-50d330e75a48" data-md-kind="Objecttype">
<h6>Strokenfunderingsconstructie</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Strokenfunderingsconstructie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Ondiepe funderingsconstructie in de vorm van strookvormige elementen.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een strokenfundering bestaat uit brede, ongewapende of gewapende betonstroken onder de dragende muren van een gebouw. Deze volgen de contouren van de buitenmuren en vaak ook enkele binnenmuren. Strokenfunderingen worden toegepast op voldoende draagkrachtige ondergronden, zoals stabiel zand of stevige kleigrond, waar weinig zetting wordt verwacht.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/strokenfunderingsconstructie">https://definities.geostandaarden.nl/fundering/begrip/strokenfunderingsconstructie</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Strokenfunderingsconstructie</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_strokenfunderingsconstructie_generalisatie_ondiepe_funderingsconstructie" data-md-element="428eeeb0-772c-43c1-81f0-742921b05f08" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie" data-md-ref="22eddc3a-cb2d-424e-96d8-57a2847be58f">Ondiepe funderingsconstructie</a>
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
<h5>Overzicht attribuutsoorten van Strokenfunderingsconstructie</h5>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_strokenfunderingsconstructie_attribuutsoort_betontype" data-md-ref="655d9d74-b329-4fd4-a31b-31ba350453e1">betontype</a>
</td>
<td>
Classificatie van beton op basis van de aanwezigheid van wapening.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_betontype" data-md-ref="3b4e59b7-8a6e-4cbc-8b6e-4176b5600a13">Betontype</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_strokenfunderingsconstructie_attribuutsoort_vorstrand" data-md-ref="05278eac-c471-45cc-8ef0-5c39c6b526f3">vorstrand</a>
</td>
<td>
Verdiepte rand van een ondiepe funderingsconstructie waarmee een vorstvrij aanlegniveau wordt bereikt.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Boolean</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Strokenfunderingsconstructie</h5>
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
Strokenfunderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_strokenfunderingsconstructie_generalisatie_ondiepe_funderingsconstructie" data-md-ref="428eeeb0-772c-43c1-81f0-742921b05f08">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie" data-md-ref="22eddc3a-cb2d-424e-96d8-57a2847be58f">Ondiepe funderingsconstructie</a>
</td>
<td>
Funderingsconstructie waarbij de funderingselementen de krachten direct, zonder tussenkomst van palen, overdragen op de ondergrond.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Strokenfunderingsconstructie</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_strokenfunderingsconstructie_attribuutsoort_betontype" data-md-element="655d9d74-b329-4fd4-a31b-31ba350453e1" data-md-kind="Attribuutsoort">
<h6>betontype</h6>
<p><strong>Attribuutsoort betontype van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_strokenfunderingsconstructie" data-md-ref="178c0149-cd6a-4007-9491-50d330e75a48">Strokenfunderingsconstructie</a></strong></p><table style="width: 100%">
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
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_strokenfunderingsconstructie_attribuutsoort_vorstrand" data-md-element="05278eac-c471-45cc-8ef0-5c39c6b526f3" data-md-kind="Attribuutsoort">
<h6>vorstrand</h6>
<p><strong>Attribuutsoort vorstrand van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_strokenfunderingsconstructie" data-md-ref="178c0149-cd6a-4007-9491-50d330e75a48">Strokenfunderingsconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>vorstrand</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verdiepte rand van een ondiepe funderingsconstructie waarmee een vorstvrij aanlegniveau wordt bereikt.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een vorstrand reikt meestal tot 60 à 80 cm onder het maaiveld. Hiermee wordt de fundering onder de vorstgrens gebracht, zodat de grond eronder niet kan bevriezen en opvriezen. Bevriezing van vochtige grond kan namelijk leiden tot zettingen en scheurvorming. Soms wordt de vorstrand gecombineerd met isolatie voor extra bescherming.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/vorstrand">https://definities.geostandaarden.nl/fundering/begrip/vorstrand</a></td>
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
</section>

</section>

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_op_slieten" data-md-element="3a81b4dd-440f-43a9-a191-8c3c7d0af3aa" data-md-kind="Objecttype">
<h6>Funderingsconstructie op slieten</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Funderingsconstructie op slieten</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Ondiepe funderingsconstructie waarbij dunne houten stammetjes (slieten) dicht tegen elkaar verticaal in een zachte of drassige grond zijn geslagen om de draagkracht te vergroten.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/funderingsconstructie_op_slieten">https://definities.geostandaarden.nl/fundering/begrip/funderingsconstructie_op_slieten</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Funderingsconstructie op slieten</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_op_slieten_generalisatie_ondiepe_funderingsconstructie" data-md-element="81bc3b07-30fc-454f-9018-5777707a4136" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie" data-md-ref="22eddc3a-cb2d-424e-96d8-57a2847be58f">Ondiepe funderingsconstructie</a>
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
<h5>Overzicht relaties van Funderingsconstructie op slieten</h5>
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
Funderingsconstructie op slieten <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie_op_slieten_generalisatie_ondiepe_funderingsconstructie" data-md-ref="81bc3b07-30fc-454f-9018-5777707a4136">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie" data-md-ref="22eddc3a-cb2d-424e-96d8-57a2847be58f">Ondiepe funderingsconstructie</a>
</td>
<td>
Funderingsconstructie waarbij de funderingselementen de krachten direct, zonder tussenkomst van palen, overdragen op de ondergrond.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_poerenfunderingsconstructie" data-md-element="460b2c6b-7aba-4ab2-bf6e-ea8ebd4f7a39" data-md-kind="Objecttype">
<h6>Poerenfunderingsconstructie</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Poerenfunderingsconstructie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Ondiepe funderingsconstructie waarbij poeren zijn toegepast.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/poerenfundering">https://definities.geostandaarden.nl/fundering/begrip/poerenfundering</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Poerenfunderingsconstructie</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_poerenfunderingsconstructie_generalisatie_ondiepe_funderingsconstructie" data-md-element="bbb4e6fc-a4c3-4734-adeb-161b1afeeb05" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie" data-md-ref="22eddc3a-cb2d-424e-96d8-57a2847be58f">Ondiepe funderingsconstructie</a>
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
<h5>Overzicht attribuutsoorten van Poerenfunderingsconstructie</h5>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_poerenfunderingsconstructie_attribuutsoort_betontype" data-md-ref="2c7fef21-6355-46c1-b2ea-76d3a197d31c">betontype</a>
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
<h5>Overzicht relaties van Poerenfunderingsconstructie</h5>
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
Poerenfunderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_poerenfunderingsconstructie_generalisatie_ondiepe_funderingsconstructie" data-md-ref="bbb4e6fc-a4c3-4734-adeb-161b1afeeb05">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie" data-md-ref="22eddc3a-cb2d-424e-96d8-57a2847be58f">Ondiepe funderingsconstructie</a>
</td>
<td>
Funderingsconstructie waarbij de funderingselementen de krachten direct, zonder tussenkomst van palen, overdragen op de ondergrond.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Poerenfunderingsconstructie</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_poerenfunderingsconstructie_attribuutsoort_betontype" data-md-element="2c7fef21-6355-46c1-b2ea-76d3a197d31c" data-md-kind="Attribuutsoort">
<h6>betontype</h6>
<p><strong>Attribuutsoort betontype van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_poerenfunderingsconstructie" data-md-ref="460b2c6b-7aba-4ab2-bf6e-ea8ebd4f7a39">Poerenfunderingsconstructie</a></strong></p><table style="width: 100%">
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

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_getrapte_funderingsconstructie" data-md-element="1b3420e9-1a56-45e3-a779-233cf8a13bf3" data-md-kind="Objecttype">
<h6>Getrapte funderingsconstructie</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Getrapte funderingsconstructie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Ondiepe funderingsconstructie van metselwerk waarvan de voet trapsgewijs is verbreed.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De verbrede voet bestaat vaak uit baksteen of natuursteen, gemetseld in kalk- of cementmortel. Dit type fundering werd veel toegepast bij oude boerderijen en andere gebouwen van vóór de twintigste eeuw. Door inklinking van de grond of uitspoeling kan verzakking bij dit type fundering relatief vaak voorkomen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/getrapte_funderingsconstructie">https://definities.geostandaarden.nl/fundering/begrip/getrapte_funderingsconstructie</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Getrapte funderingsconstructie</h5>
<table id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_getrapte_funderingsconstructie_generalisatie_ondiepe_funderingsconstructie" data-md-element="be2f251f-c173-4e27-821f-af93009e5bab" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie" data-md-ref="22eddc3a-cb2d-424e-96d8-57a2847be58f">Ondiepe funderingsconstructie</a>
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
<h5>Overzicht relaties van Getrapte funderingsconstructie</h5>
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
Getrapte funderingsconstructie <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_getrapte_funderingsconstructie_generalisatie_ondiepe_funderingsconstructie" data-md-ref="be2f251f-c173-4e27-821f-af93009e5bab">is specialisatie van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_ondiepe_funderingsconstructie" data-md-ref="22eddc3a-cb2d-424e-96d8-57a2847be58f">Ondiepe funderingsconstructie</a>
</td>
<td>
Funderingsconstructie waarbij de funderingselementen de krachten direct, zonder tussenkomst van palen, overdragen op de ondergrond.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
</section>

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingseenheid" data-md-element="7a71519c-3e5f-4b5d-b7af-3a6e16a3b55b" data-md-kind="Objecttype">
<h4>Funderingseenheid</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Funderingseenheid</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een cluster van één of meer panden die als één samenhangend geheel belastingen afdragen.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een funderingseenheid bestaat in een eenvoudige situatie uit één pand. Als het cluster uit meerdere panden bestaat, worden belastingen van panden in het cluster via andere panden in het cluster afgedragen. Panden kunnen tot hetzelfde cluster behoren doordat ze funderingsconstructies of draagconstructies delen, of doordat ze zonder dilatatie tegen elkaar zijn gebouwd.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/funderingseenheid">https://definities.geostandaarden.nl/fundering/begrip/funderingseenheid</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht attribuutsoorten van Funderingseenheid</h5>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingseenheid_attribuutsoort_naam" data-md-ref="42a5b199-06d6-40b2-8ee0-dcccd2a9abf2">naam</a>
</td>
<td>
</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Funderingseenheid</h5>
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
Funderingseenheid <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingseenheid_relatiesoort_omvat" data-md-ref="27cd30aa-7d4f-4b87-8fd6-126d0a428fa0">omvat</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand" data-md-ref="a38199bc-c88a-4e9a-8bc6-29a45c144251">Pand</a>
[ 1..* ]
</td>
<td>
De funderingseenheid omvat het gerelateerde pand als onderdeel van een eenheid voor belastingafdracht naar de ondergrond.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Funderingseenheid</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingseenheid_attribuutsoort_naam" data-md-element="42a5b199-06d6-40b2-8ee0-dcccd2a9abf2" data-md-kind="Attribuutsoort">
<h6>naam</h6>
<p><strong>Attribuutsoort naam van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingseenheid" data-md-ref="7a71519c-3e5f-4b5d-b7af-3a6e16a3b55b">Funderingseenheid</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>naam</td>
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
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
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

<section class="notoc">
<h5>Details Relatiesoorten van Funderingseenheid</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingseenheid_relatiesoort_omvat" data-md-element="27cd30aa-7d4f-4b87-8fd6-126d0a428fa0" data-md-kind="Relatiesoort">
<h6>omvat</h6>
<p><strong>Relatiesoort omvat van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingseenheid" data-md-ref="7a71519c-3e5f-4b5d-b7af-3a6e16a3b55b">Funderingseenheid</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>omvat</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De funderingseenheid omvat het gerelateerde pand als onderdeel van een eenheid voor belastingafdracht naar de ondergrond.</td>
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
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..*</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>1</td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingseenheid" data-md-ref="7a71519c-3e5f-4b5d-b7af-3a6e16a3b55b">Funderingseenheid</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand" data-md-ref="a38199bc-c88a-4e9a-8bc6-29a45c144251">Pand</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_fundering" data-md-element="102c1b87-b802-4bba-a997-756bcd4edf58" data-md-kind="Objecttype">
<h4>Fundering</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Fundering</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Het geheel van funderingsconstructies en delen van funderingsconstructies dat bij een pand hoort, waarbij de horizontale begrenzing van het pand op maaiveldniveau als uitgangspunt voor de afbakening geldt.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Voor de afbakening van de fundering wordt uitgegaan van de horizontale begrenzing van het pand op maaiveldniveau. Het verschil tussen een fundering en een funderingsconstructie is dat een fundering per definitie bij één pand hoort en een funderingsconstructie bij meerdere panden kan horen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/fundering">https://definities.geostandaarden.nl/fundering/begrip/fundering</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht relaties van Fundering</h5>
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
Fundering <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_fundering_relatiesoort_hoort_bij" data-md-ref="802e980e-6a2a-4165-b41d-3a743dc78ec4">hoort bij</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand" data-md-ref="a38199bc-c88a-4e9a-8bc6-29a45c144251">Pand</a>
[ 1 ]
</td>
<td>
De fundering bestaat uit de funderingsconstructies en delen daarvan die belastingen van het gerelateerde pand overdragen aan de ondergrond.</td>
</tr>
<tr>
<td>
Fundering <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_fundering_relatiesoort_omvat_geheel_of_deel_van" data-md-ref="51e7d110-efec-4d50-b4f2-8b0c44e68c10">omvat geheel of deel van</a>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a>
[ 1..* ]
</td>
<td>
De fundering heeft de gerelateerde funderingsconstructie geheel of gedeeltelijk als bestanddeel.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Fundering</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_fundering_relatiesoort_hoort_bij" data-md-element="802e980e-6a2a-4165-b41d-3a743dc78ec4" data-md-kind="Relatiesoort">
<h6>hoort bij</h6>
<p><strong>Relatiesoort hoort bij van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_fundering" data-md-ref="102c1b87-b802-4bba-a997-756bcd4edf58">Fundering</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>hoort bij</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De fundering bestaat uit de funderingsconstructies en delen daarvan die belastingen van het gerelateerde pand overdragen aan de ondergrond.</td>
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
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>1</td>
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
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_fundering" data-md-ref="102c1b87-b802-4bba-a997-756bcd4edf58">Fundering</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand" data-md-ref="a38199bc-c88a-4e9a-8bc6-29a45c144251">Pand</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_fundering_relatiesoort_omvat_geheel_of_deel_van" data-md-element="51e7d110-efec-4d50-b4f2-8b0c44e68c10" data-md-kind="Relatiesoort">
<h6>omvat geheel of deel van</h6>
<p><strong>Relatiesoort omvat geheel of deel van van <a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_fundering" data-md-ref="102c1b87-b802-4bba-a997-756bcd4edf58">Fundering</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>omvat geheel of deel van</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De fundering heeft de gerelateerde funderingsconstructie geheel of gedeeltelijk als bestanddeel.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Deze relatie wordt afgeleid uit andere relaties en geometrische gegevens van het pand waarbij de fundering hoort. Dit gebeurt als volgt. Eerst wordt aan de hand van de relatie &#39;Funderingsconstructie draagt Pand&#39; bepaald welke funderingsconstructies (één of meer) het pand dragen. Dit kunnen funderingsconstructies zijn die alleen het betreffende pand dragen, of die ook andere panden dragen. Als een funderingsconstructie uitsluitend dat pand draagt, maakt de hele funderingsconstructie deel uit van de fundering van dat pand. Als een funderingsconstructie ook andere panden draagt, maakt alleen het deel van de funderingsconstructie dat binnen de horizontale begrenzing van het pand op maaiveld ligt, deel uit van de fundering.

Met deze relatie wordt alleen aangegeven dát een funderingsconstructie geheel of gedeeltelijk deel uitmaakt van een fundering, en niet wélk gedeelte dat is. Geometrische gegevens van de funderingsconstructie zijn daarom voor het afleiden van deze relatie niet nodig.</td>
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
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..*</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>1..*</td>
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
<td>Ja</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_fundering" data-md-ref="102c1b87-b802-4bba-a997-756bcd4edf58">Fundering</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_funderingsconstructie" data-md-ref="9c0db91c-3fd9-422c-ba0c-461e5758aefc">Funderingsconstructie</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

### Enumeraties

<h4 id="informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_pandtype" data-md-element="694f096f-e4bd-43e0-84dc-e557170e086c" data-md-kind="Enumeratie">Pandtype</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Pandtype</td>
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
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van Pandtype</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_pandtype_enumeratiewaarde_alleenstaand_pand" data-md-element="da3c36f2-619f-44b0-92e0-f6ba9cc9bc86" data-md-kind="Enumeratiewaarde">
<td>
alleenstaand pand</td>
<td>
Een pand met maximaal drie bouwlagen dat geen wanden of daken gemeenschappelijk heeft met naastgelegen panden en daarom constructief en functioneel gescheiden is van andere panden.</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_pandtype_enumeratiewaarde_niet_seriematig_rijtjespand" data-md-element="89cc7d0e-6236-441e-940f-3eaf05030f7d" data-md-kind="Enumeratiewaarde">
<td>
niet-seriematig rijtjespand</td>
<td>
Een pand dat deel uitmaakt van een aaneengesloten rij panden waarvan de bouwkundige kenmerken niet grotendeels uniform zijn, maar waarbij sprake is van samenhang met andere panden in de rij die impact kunnen hebben op de fundering.</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_pandtype_enumeratiewaarde_seriematig_rijtjespand" data-md-element="24038209-a8b0-47d8-b1f8-f285b009c15f" data-md-kind="Enumeratiewaarde">
<td>
seriematig rijtjespand</td>
<td>
Een pand dat deel uitmaakt van een aaneengesloten rij panden waarbij naastgelegen panden dragende wanden delen en waarvan de bouwkundige kenmerken grotendeels uniform zijn.</td>
</tr>
</tbody>
</table>

</section>

<h4 id="informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_houtsoort" data-md-element="b546aa73-c542-4620-809d-3b8a36c401a0" data-md-kind="Enumeratie">Houtsoort</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Houtsoort</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van Houtsoort</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_houtsoort_enumeratiewaarde_vuren" data-md-element="079e1ee3-6f61-42c8-abb0-30ca3dd98813" data-md-kind="Enumeratiewaarde">
<td>
vuren</td>
<td>
Hout dat afkomstig is van sparren (Picea).</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_houtsoort_enumeratiewaarde_grenen" data-md-element="e9473f82-022f-48df-9046-225b2e0f731e" data-md-kind="Enumeratiewaarde">
<td>
grenen</td>
<td>
Hout dat afkomstig is van pijnbomen (Pinus).</td>
</tr>
</tbody>
</table>

</section>

<h4 id="informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_betontype" data-md-element="3b4e59b7-8a6e-4cbc-8b6e-4176b5600a13" data-md-kind="Enumeratie">Betontype</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Betontype</td>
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
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van Betontype</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_betontype_enumeratiewaarde_gewapend_beton" data-md-element="9b8dee35-e9c0-43ef-9cff-0a3bcf4a02eb" data-md-kind="Enumeratiewaarde">
<td>
gewapend beton</td>
<td>
Beton waarin een wapening is aangebracht om trekspanningen op te nemen.</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_domein_fundering_enumeratie_betontype_enumeratiewaarde_ongewapend_beton" data-md-element="89367a68-467b-4e65-98c3-2856b58d1a54" data-md-kind="Enumeratiewaarde">
<td>
ongewapend beton</td>
<td>
Beton zonder wapening.</td>
</tr>
</tbody>
</table>

</section>

### Codelijsten

<h4 id="informatiemodel_informatiemodel_funderingen_domein_fundering_codelijst_materiaal" data-md-element="188b116d-ac8a-4d0f-afc4-cfb1ec5df051" data-md-kind="Codelijst">Materiaal</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Materiaal</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Zuivere stof, chemische verbinding of mengsel waaruit reële objecten zijn gemaakt.</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Voorbeelden zijn hout, beton en staal.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/fundering/begrip/materiaal">https://definities.geostandaarden.nl/fundering/begrip/materiaal</a></td>
</tr>
<tbody>
</tbody>
</table>
