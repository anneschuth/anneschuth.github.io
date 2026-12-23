---
title: "Kan sporen van AI bevatten"
date: '2026-12-01T22:00:00+01:00'
author: Anne
layout: post
published: false
lang: nl
translation: /en/2026/12/01/may-contain-traces-of-ai/
redirect_from:
  - /2026/12/01/model-of-output.html
tags:
  - '2026'
  - 'ai'
---

Op het congres AI & Overheid van iBestuur, op 12 november, zei de Autoriteit Persoonsgegevens iets opvallends over code. Software die grotendeels met AI-tools zoals Claude Code is geschreven "kan zelf als AI-systeem gelden", [schrijft iBestuur](https://ibestuur.nl/data-en-ai/toepassingen/ap-meer-systemen-vallen-onder-de-ai-verordening) over de presentatie. Ook als het gewoon een webformulier is. Leunt je IT-afdeling op zulke tools, dan is volgens de AP bijna alles wat eruit komt al snel AI.

Mijn eerste reactie was dat dit een categorisatiefout is. Een snelweg die met een asfalteermachine is aangelegd is geen voertuig, en de A2 hoeft niet naar de APK. Maar zo makkelijk kom ik er niet vanaf. [Arnoud Engelfriet](https://lnkd.in/p/eQWnxSE3), techjurist bij ICTRecht, vindt de conclusie in strijd met de geest van de verordening en schreef erbij: "cannot find legal reasoning". Dus hier een poging van een niet-jurist. Ik begin waar volgens mij de verwarring begint.

## Waar de verwarring begint

Trainen is in data naar een patroon zoeken. Wat daaruit komt heet een model: een beslisboom met drempelwaarden bijvoorbeeld, of een taalmodel. Output is wat het model oplevert als je het daarna gebruikt: er gaat input in en er komt een beslissing uit, of een tekst, of een stuk code.

<figure class="mo-fig">
<style>
.mo-fig{margin:1.5rem 0}
.mo-fig svg{display:block;width:100%;height:auto;background:var(--code-bg);border:1px solid var(--border-color)}
.mo-t,.mo-m{font-family:inherit;dominant-baseline:central}
.mo-t{fill:var(--text-color);font-size:14px}
.mo-m{fill:var(--text-muted);font-size:12px}
.mo-a{fill:var(--accent-color)}
.mo-l{fill:none;stroke:var(--border-strong);stroke-width:1}
.mo-b{fill:none;stroke:var(--border-strong);stroke-width:1}
.mo-ba{fill:none;stroke:var(--accent-color);stroke-width:1}
.mo-bd{fill:none;stroke:var(--border-strong);stroke-width:1;stroke-dasharray:4 3}
.mo-h{fill:var(--text-muted)}
.mo-p{fill:none;stroke:var(--text-muted);stroke-width:1}
.mo-s{font-size:13px}
</style>
<svg viewBox="0 0 760 334" role="img" aria-label="Twee rijen. Boven: data gaat door de stap trainen en wordt een beslisboom; de stap gebruiken maakt van die beslisboom en een nieuw geval als input een beslissing. Onder: data gaat door de stap trainen en wordt een taalmodel; de stap gebruiken maakt van dat taalmodel en een prompt als input code. Het model in gebruik is het AI-systeem. De beslissing en de code zijn output en geen AI-systeem.">
<defs><marker id="mo-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="mo-h" d="M0 0L10 5L0 10z"/></marker></defs>
<text class="mo-m" x="325" y="22" text-anchor="middle">model</text>
<text class="mo-m" x="660" y="22" text-anchor="middle">output</text>
<rect class="mo-b" x="20" y="102" width="70" height="36"/><text class="mo-t" x="55" y="120" text-anchor="middle">data</text>
<line class="mo-l" x1="90" y1="120" x2="127" y2="120" marker-end="url(#mo-arr)"/>
<rect class="mo-p" x="130" y="104" width="90" height="32" rx="16"/><text class="mo-m mo-s" x="175" y="120" text-anchor="middle">trainen</text>
<line class="mo-l" x1="220" y1="120" x2="257" y2="120" marker-end="url(#mo-arr)"/>
<rect class="mo-ba" x="260" y="102" width="130" height="36"/><text class="mo-t" x="325" y="120" text-anchor="middle">beslisboom</text>
<line class="mo-l" x1="390" y1="120" x2="427" y2="120" marker-end="url(#mo-arr)"/>
<rect class="mo-p" x="430" y="104" width="110" height="32" rx="16"/><text class="mo-m mo-s" x="485" y="120" text-anchor="middle">gebruiken</text>
<line class="mo-l" x1="540" y1="120" x2="577" y2="120" marker-end="url(#mo-arr)"/>
<rect class="mo-bd" x="580" y="102" width="160" height="36"/><text class="mo-t" x="660" y="120" text-anchor="middle">beslissing</text>
<rect class="mo-b" x="385" y="42" width="200" height="30"/><text class="mo-t" x="485" y="57" text-anchor="middle">input: een nieuw geval</text>
<line class="mo-l" x1="485" y1="72" x2="485" y2="101" marker-end="url(#mo-arr)"/>
<rect class="mo-b" x="20" y="232" width="70" height="36"/><text class="mo-t" x="55" y="250" text-anchor="middle">data</text>
<line class="mo-l" x1="90" y1="250" x2="127" y2="250" marker-end="url(#mo-arr)"/>
<rect class="mo-p" x="130" y="234" width="90" height="32" rx="16"/><text class="mo-m mo-s" x="175" y="250" text-anchor="middle">trainen</text>
<line class="mo-l" x1="220" y1="250" x2="257" y2="250" marker-end="url(#mo-arr)"/>
<rect class="mo-ba" x="260" y="232" width="130" height="36"/><text class="mo-t" x="325" y="250" text-anchor="middle">taalmodel</text>
<line class="mo-l" x1="390" y1="250" x2="427" y2="250" marker-end="url(#mo-arr)"/>
<rect class="mo-p" x="430" y="234" width="110" height="32" rx="16"/><text class="mo-m mo-s" x="485" y="250" text-anchor="middle">gebruiken</text>
<line class="mo-l" x1="540" y1="250" x2="577" y2="250" marker-end="url(#mo-arr)"/>
<rect class="mo-bd" x="580" y="232" width="160" height="36"/><text class="mo-t" x="660" y="250" text-anchor="middle">code</text>
<rect class="mo-b" x="385" y="172" width="200" height="30"/><text class="mo-t" x="485" y="187" text-anchor="middle">input: een prompt</text>
<line class="mo-l" x1="485" y1="202" x2="485" y2="231" marker-end="url(#mo-arr)"/>
<path class="mo-ba" d="M260 282v7H540v-7"/>
<text class="mo-t mo-a" x="400" y="310" text-anchor="middle">AI-systeem: een model in gebruik</text>
<path class="mo-bd" d="M580 282v7H740v-7"/>
<text class="mo-t" x="660" y="310" text-anchor="middle" style="fill:var(--text-muted)">geen AI-systeem</text>
</svg>
</figure>

Er zijn dus twee stappen. Technici noemen alleen de tweede stap inferentie. Overweging 12 van de verordening rekent ze allebei tot het "inferentievermogen": het verkrijgen van output, en het afleiden van modellen of algoritmen uit data. Daar begint de verwarring.

## Wat de verordening zegt

Een AI-systeem is volgens artikel 3 van de [AI-verordening](https://eur-lex.europa.eu/legal-content/NL/TXT/HTML/?uri=OJ:L_202401689) een systeem dat uit de ontvangen input "afleidt hoe output te genereren zoals voorspellingen, inhoud, aanbevelingen of beslissingen". Dat is een model in gebruik: er gaat input in en het systeem leidt af wat eruit moet komen. Output staat dus in de definitie zelf, als iets wat een AI-systeem maakt. Dat wat eruit komt ook een AI-systeem is, staat er niet.

Overweging 12 zegt dat de definitie AI moet onderscheiden van eenvoudigere traditionele software, en dat ze niet mag gaan over systemen met regels die "uitsluitend door natuurlijke personen zijn vastgesteld". Die uitzondering is dus geformuleerd aan de hand van wie de regels vaststelde, en niet aan de hand van wat het systeem doet. Dat wreekt zich verderop.

## De beslisboom

Het voorbeeld van de AP is een beslisboom die op historische data is getraind. In productie is dat een rijtje if-statements dat niets meer leert. Toch valt het onder de verordening, zegt de AP.

Dat klopt. De boom is een model, het midden van de bovenste rij. Zet je hem in, dan heb je een model in gebruik: er gaat een nieuw geval in en er komt een beslissing uit. Dat hij niet meer bijleert doet er niet toe. Volgens de definitie "kan" een AI-systeem aanpassingsvermogen vertonen, het hoeft niet.

## Output is geen model

Dan de stap naar code. Volgens de AP kwalificeert een systeem dat "met behulp van data-inferentie is ontwikkeld" als AI-systeem. Code uit een AI-tool is in die lezing zo ontwikkeld, dus is het product ook een AI-systeem.

Daar gaat het mis. De AP ziet dat er bij het maken van de code iets is afgeleid en behandelt dat als de eerste stap, trainen. Het was de tweede stap, gebruiken. Het taalmodel was al getraind. Het kreeg een prompt en gaf output.

Kijk naar de twee rijen. De code staat rechts, op dezelfde plek als de beslissing van een beslisboom. Niemand noemt die beslissing een AI-systeem. Een brief uit een chatbot is het ook niet, en een gegenereerd plaatje evenmin. Code valt in de definitie onder inhoud: iets wat een AI-systeem genereert.

Maar code draait, en een brief niet. Dat klopt, en dan moet die code zelf aan de definitie voldoen. Is het een model in gebruik? Een webformulier is dat niet. Het voert uit wat er staat. Wie of wat de code heeft getypt verandert daar niets aan.

## De uitzondering omgedraaid

De AP zei er volgens iBestuur bij: "Alleen regels die volledig door mensen zijn opgesteld, vallen erbuiten." Dat draait overweging 12 om. Daar staat dat systemen met mensenregels geen AI-systeem zijn. Dat al het andere het wel is, staat er niet. Wat buiten een uitzondering valt, moet nog steeds zelf aan de definitie voldoen.

En om de verwarring compleet te maken: lineaire en logistische regressie. Dat zijn modellen, en volgens de AP vallen ze "in principe" ook onder de verordening. De [richtsnoeren van de Europese Commissie](https://ai-act-service-desk.ec.europa.eu/sites/default/files/2025-08/commission_guidelines_on_the_definition_of_an_artificial_intelligence_system_established_by_regulation_eu_20241689_ai_actenglish_nf2skcqfrtjdfggjavcodopcwz4_112455.PDF) noemen ze juist als voorbeeld van wat erbuiten valt.

## Twee beslisbomen

Omdat het met een beslisboom begon, hier zijn er twee.

<figure class="mo-fig">
<svg viewBox="0 0 760 322" role="img" aria-label="Beslisboom volgens de AP. Is het met behulp van data-inferentie ontwikkeld? Ja: AI-systeem. Nee: zijn alle regels volledig door mensen opgesteld? Nee: AI-systeem. Ja: weet je dat zeker? Ja: geen AI-systeem. Nee: AI-systeem.">
<text class="mo-m" x="20" y="28">Volgens de AP</text>
<text class="mo-t" x="20" y="70">Is het met behulp van data-inferentie ontwikkeld?</text>
<path class="mo-l" d="M30 84V138"/>
<path class="mo-l" d="M30 104H52"/><text class="mo-m" x="58" y="104">ja</text>
<path class="mo-l" d="M30 138H52"/><text class="mo-m" x="58" y="138">nee</text>
<rect class="mo-ba" x="100" y="92" width="104" height="24" rx="3"/><text class="mo-t mo-a" x="152" y="104" text-anchor="middle">AI-systeem</text>
<text class="mo-t" x="100" y="138">Zijn alle regels volledig door mensen opgesteld?</text>
<path class="mo-l" d="M110 152V298"/>
<path class="mo-l" d="M110 172H132"/><text class="mo-m" x="138" y="172">ja</text>
<path class="mo-l" d="M110 298H132"/><text class="mo-m" x="138" y="298">nee</text>
<text class="mo-t" x="180" y="172">Weet je dat zeker?</text>
<text class="mo-m" x="180" y="194">(autocomplete, Stack Overflow, de collega die alles aan ChatGPT vraagt)</text>
<path class="mo-l" d="M190 208V264"/>
<path class="mo-l" d="M190 230H212"/><text class="mo-m" x="218" y="230">ja</text>
<path class="mo-l" d="M190 264H212"/><text class="mo-m" x="218" y="264">nee</text>
<rect class="mo-b" x="260" y="218" width="146" height="24" rx="3"/><text class="mo-t" x="333" y="230" text-anchor="middle">geen AI-systeem</text>
<rect class="mo-ba" x="260" y="252" width="104" height="24" rx="3"/><text class="mo-t mo-a" x="312" y="264" text-anchor="middle">AI-systeem</text>
<rect class="mo-ba" x="180" y="286" width="104" height="24" rx="3"/><text class="mo-t mo-a" x="232" y="298" text-anchor="middle">AI-systeem</text>
</svg>
</figure>

<figure class="mo-fig">
<svg viewBox="0 0 760 258" role="img" aria-label="Beslisboom volgens mij. Is het met behulp van data-inferentie ontwikkeld? Nee: geen AI-systeem, test het toch maar. Ja: zet je het model in, of de output van dat model? Het model: AI-systeem, tenzij het regressie is, dan volgens de Commissie niet en volgens de AP wel. De output: geen AI-systeem, tenzij er zelf weer een model in draait.">
<text class="mo-m" x="20" y="28">Volgens mij</text>
<text class="mo-t" x="20" y="70">Is het met behulp van data-inferentie ontwikkeld?</text>
<path class="mo-l" d="M30 84V230"/>
<path class="mo-l" d="M30 104H52"/><text class="mo-m" x="58" y="104">ja</text>
<path class="mo-l" d="M30 230H52"/><text class="mo-m" x="58" y="230">nee</text>
<text class="mo-t" x="100" y="104">Zet je het model in, of de output van dat model?</text>
<path class="mo-l" d="M110 118V186"/>
<path class="mo-l" d="M110 142H132"/><text class="mo-m" x="138" y="142">model</text>
<path class="mo-l" d="M110 186H132"/><text class="mo-m" x="138" y="186">output</text>
<rect class="mo-ba" x="196" y="130" width="104" height="24" rx="3"/><text class="mo-t mo-a" x="248" y="142" text-anchor="middle">AI-systeem</text>
<text class="mo-m" x="314" y="135">tenzij het regressie is: volgens de</text>
<text class="mo-m" x="314" y="151">Commissie niet, volgens de AP wel</text>
<rect class="mo-b" x="196" y="174" width="146" height="24" rx="3"/><text class="mo-t" x="269" y="186" text-anchor="middle">geen AI-systeem</text>
<text class="mo-m" x="356" y="186">tenzij er zelf weer een model in draait</text>
<rect class="mo-b" x="100" y="218" width="146" height="24" rx="3"/><text class="mo-t" x="173" y="230" text-anchor="middle">geen AI-systeem</text>
<text class="mo-m" x="260" y="230">test het toch maar</text>
</svg>
</figure>

Deze beslisbomen zijn niet op data getraind. Ze zijn wel door een taalmodel uitgetypt, dus volgens de eerste boom is dit blog nu een AI-systeem.

## Hetzelfde formulier

De AP geeft zelf een voorbeeld: een formulier dat mede bepaalt welke patiënten worden toegelaten of hoe lang ze moeten wachten. Met AI-tools gebouwd zou dat hoog risico zijn. Typt een collega dezelfde code met de hand, dan is het in die lezing gewone software. Het formulier doet in beide gevallen precies hetzelfde, en de patiënt merkt het verschil niet. Andersom werkt het net zo: een beslisboom die je met pen en papier traint en daarna in code zet, blijft een model.

De zorg erachter deel ik. De AP zegt dat juist in dit soort applicaties makkelijk fouten sluipen die ten koste gaan van mensen. Dat is waar, en daar helpen tests en review tegen. Het is ook waar voor het formulier dat iemand op vrijdagmiddag met de hand in elkaar zet.

## Conclusie

Een AI-systeem is een model in gebruik: er gaat input in en het model leidt af wat de output moet zijn. Een beslisboom die gevallen beoordeelt is dat. Een AI-tool die code schrijft ook. De code die eruit komt is output. Die is pas zelf een AI-systeem als er weer een model in draait, en in een webformulier draait geen model.

De AP heeft gelijk over de beslisboom en trekt die lijn één stap te ver door. Of iets een AI-systeem is hangt af van wat de software doet, en niet van wie of wat haar heeft geschreven.

Vanaf december 2027 gelden de verplichtingen voor hoog-risico-AI. Het zou helpen als voor die tijd vaststaat dat ze over modellen gaan, en niet over alles wat een model ooit heeft uitgetypt.
