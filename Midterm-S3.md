## 1. Methodisch handelen
 
### 3.1.1 Richt in overleg projecten in volgens de development-lifecycle
 
In S13 heb ik een [**projectboard**](https://github.com/users/SebBastiaans/projects/9/views/2) opgezet met een [**roadmap-view**](https://github.com/users/SebBastiaans/projects/9/views/2) en een [**board-view**](https://github.com/users/SebBastiaans/projects/9/views/4), zodat we taken konden plannen. Vanuit een **EPIC** heb ik [**user stories**](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/1) opgesteld en die [**opgeknipt in sub-issues**](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/3) met concrete taken.
 
In de tweede **code & design review** hebben we **feedback op ons board** ontvangen en verwerkt ([1](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/22), [2](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/30), [3](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/24)) en zelf [**feedback gegeven**](https://github.com/WebTins/your-tribe-for-life-squad-page/issues/34).
 
Bij Toolgankelijk stapten we in een **bestaand project**: we hebben eerst het [**projectboard**](https://github.com/orgs/fdnd-agency/projects/8/views/3) en de [**CONTRIBUTING.md**](https://github.com/fdnd-agency/toolgankelijk/blob/dev/docs/CONTRIBUTING.md) doorgenomen en een **extra meeting met de opdrachtgever** ingepland om te **prioriteren**. Daarna hebben we de [**teamafspraken**](https://github.com/fdnd-agency/toolgankelijk/blob/dev/docs/CONTRIBUTING.md#team-afspraken) aangepast aan ons team.
 
In S14 heb ik de **projectinrichting van andere teams gereviewd**: bij [Buurtcampus](https://github.com/fdnd-agency/buurtcampuskrant/issues/194#issuecomment-5982344305) ontbraken nog een [**eigen design**](https://github.com/fdnd-agency/buurtcampuskrant/issues/195) en **CONTRIBUTING.md**, bij Nebula nog een [**datamodel**](https://github.com/fdnd-agency/nebulaxplorer/issues/505). Die feedback is [**serieus opgepakt**](https://github.com/fdnd-agency/nebulaxplorer/issues/505#issuecomment-5869153016).
 
### 3.1.2 Past onderbouwd richtlijnen, standaarden en best practices toe voor een werkende oplossing
 
Ik pas **DRY** toe met een **SvelteKit-[layout](https://github.com/SebBastiaans/your-tribe-for-life-profile-card/blob/9a4939556edfd17186da213936ba8b46229a0b0e/src/routes/%2Blayout.svelte#L13-L25)**: elementen die op elke pagina terugkomen staan daar.
 
Op basis van [**MDN**](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API) en [deze video](https://www.youtube.com/watch?v=qcgGJ0J3yOA) heb ik [**view-transitions geïmplementeerd**](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/26): als je [op een persoon klikt](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/blob/403af48cf3a028d92cf4e606c5670d14645dffc7/src/routes/%2Bpage.svelte#L45), volgt een [transition](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/blob/403af48cf3a028d92cf4e606c5670d14645dffc7/src/app.css#L81-L84) naar het [detailcomponent](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/blob/403af48cf3a028d92cf4e606c5670d14645dffc7/src/lib/PersonDetail.svelte#L11) van [die persoon](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/blob/403af48cf3a028d92cf4e606c5670d14645dffc7/src/routes/%2Bpage.svelte#L18-L24).
 
In de **styleguide** heb ik drie [**dark-mode varianten**](https://www.figma.com/design/MRdYHm15GQyh823jqNpBjk/Team-Canvas?node-id=39-2&t=sr4Zm6wMqrjJU4AU-1) gemaakt door **saturation en lightness** te variëren zonder de **merkidentiteit** te verliezen. Met [**typescale.com**](https://typescale.com/) heb ik [**typografische schalen vergeleken**](https://www.figma.com/design/MRdYHm15GQyh823jqNpBjk/Team-Canvas?node-id=171-768&t=c35DSCAgPotSy0Fn-1) en gekozen voor een **kleinere schaal** die beter werkt over viewports.
 
Met mijn [**PE-onderzoek**](https://github.com/fdnd-agency/toolgankelijk/issues/315) ontdekte ik dat de filter **client-side** werkte en **zonder JS kapot** ging; de onderbouwde oplossing is **server-side filteren met een GET-formulier**.
 
Bij **atomic design** zagen we dat componenten op het **verkeerde niveau** stonden: een atom stond als [molecule](https://github.com/fdnd-agency/toolgankelijk/blob/dev/src/lib/components/molecules/navButton.svelte), een organism als [template](https://github.com/fdnd-agency/toolgankelijk/blob/dev/src/lib/components/templates/sidebar.svelte). We passen dit **stapsgewijs** aan door het [**in de scope van elke user story**](https://github.com/fdnd-agency/toolgankelijk/issues/340) op te nemen, zoals [in deze PR](https://github.com/fdnd-agency/toolgankelijk/pull/358/changes/847088590ca59989df0863cce5ab83706d22fc77).
 
### 3.1.3 Houdt rekening met belangen van eindgebruikers, valideert door middel van testen en verwerkt testresultaten
 
De filters heb ik **progressive enhanced** gemaakt, zodat ze altijd **server-side** werken. In [**mijn pull request**](https://github.com/fdnd-agency/toolgankelijk/pull/330) heb ik **PE, responsive design, devices en browsers getest** en mijn **teamleden gevraagd ook te testen**. Zij vonden [meerdere](https://github.com/fdnd-agency/toolgankelijk/pull/330#pullrequestreview-5411333077) [probleempjes](https://github.com/fdnd-agency/toolgankelijk/pull/330#pullrequestreview-5420365155), die ik [**heb opgelost**](https://github.com/fdnd-agency/toolgankelijk/pull/330#issuecomment-6022217149) en [**uitgelegd**](https://github.com/fdnd-agency/toolgankelijk/pull/330#issuecomment-6043734922) vóór de merge naar dev. **Leerpunt:** zelf grondiger testen voordat ik anderen laat testen.
 
In de S13 **code & design review** hebben we feedback ontvangen en **verwerkt in issues** ([1](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/24), [2](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/23), [3](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/13)).
 
## 2. Samenwerken
 
### 3.2.1 Organiseert samenwerking en signaleert verbeterpunten op gebied van efficiëntie en effectiviteit
 
Bij elk nieuw team leggen we afspraken vast in een **teamcanvas** en [**CONTRIBUTING.md**](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/blob/main/CONTRIBUTING.md).
 
In S14 hebben we de [**scrumrollen verdeeld**](https://github.com/fdnd-agency/toolgankelijk/blob/dev/docs/CONTRIBUTING.md#team-afspraken); ik was de eerste sprint **scrum master** en die rol **rouleert**. Met **stand-ups** en **Teams** houden we grip op het project.
 
De samenwerking evalueren we met een [**kampvuursessie**](https://github.com/fdnd-task/your-tribe-for-life-squad-page/wiki/Wrap%E2%80%90up#3-kampvuursessie) en **retrospectives met Retromat** ([S14](https://github.com/fdnd-agency/toolgankelijk/wiki/Retrospect-2026%E2%80%902027), [S15](https://github.com/fdnd-agency/toolgankelijk/wiki/Retrospect-2026%E2%80%902027#30-october-2026)). Daaruit kwamen concrete [**acties**](https://github.com/fdnd-agency/toolgankelijk/wiki/Retrospect-2026%E2%80%902027#decide-what-to-do---maximize-follow-through-117): het **projectboard beter bijhouden**, **taken beter inschatten** en een **nieuwe conventie voor atomic design**. De [**inzichten**](https://github.com/fdnd-agency/toolgankelijk/wiki/Retrospect-2026%E2%80%902027#generate-insights---remember-the-future-37) staan in de wiki, de afspraken in de [**bijgewerkte CONTRIBUTING.md**](https://github.com/fdnd-agency/toolgankelijk/blob/dev/docs/CONTRIBUTING.md).
 
### 3.2.2 Draagt verantwoording voor eigen resultaten, benoemt teamresultaten en informeert belanghebbenden over de voortgang
 
**Ontvangen feedback koppel ik aan het issue** waarin ik het verwerk ([1](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/24), [2](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/23), [3](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/13)), en we **geven zelf feedback aan andere teams** ([1](https://github.com/meemo99/your-tribe-for-life-squad-page/issues/10), [2](https://github.com/meemo99/your-tribe-for-life-squad-page/issues/11), [3](https://github.com/meemo99/your-tribe-for-life-squad-page/issues/13)).
 
Bij de [**design critique**](https://github.com/fdnd-agency/toolgankelijk/issues/326) heb ik het bestaande ontwerp **gepresenteerd** en de feedback, een **ontbrekend label** bij het verwijder-icoon en geen **empty, loading, error en success states**, **teruggenomen naar het team**.
 
In de **sprint review** laten we **per persoon** zien wat we hebben opgeleverd. Vooraf maakten we een [**agenda**](https://docs.google.com/document/d/1k_rSTGfryonBM1Xn07k3TMtz1OUYmUmY-UdqWKtk9AY/edit?tab=t.eb8gbam6dm3s), het besprokene staat in een [**documentatie-issue**](https://github.com/fdnd-agency/toolgankelijk/issues/337) en is vertaald naar een [**task**](https://github.com/fdnd-agency/toolgankelijk/issues/341) en een [**user story**](https://github.com/fdnd-agency/toolgankelijk/issues/340). De **product owner** was **positief verrast** door de resultaten.
 
### 3.2.3 Kan omgaan met diversiteit binnen teams en handelt respectvol naar anderen
 
Als **mentor** heb ik **eerstejaars** geholpen met vragen en opdrachten, in week twee verdeeld over **drie tafels**. Bij de [**wrap-up**](https://github.com/SebBastiaans/mentor/wiki/Mentor-feedback-wrap%E2%80%90up#mentor-feedback) heb ik ingeschat **hoe ik het zelf deed**, **hoe de mentees het ervoeren** en **wat ik volgende keer anders doe**. **Leerpunt:** mijn aandacht eerlijker verdelen over mentees met verschillende behoeften.
 
Ook in de retrospectives staan **diversiteit en respect** centraal. In de oefening [**‘You and me’**](https://github.com/fdnd-agency/toolgankelijk/wiki/Retrospect-2026%E2%80%902027#close-the-retrospective---you-and-me-102) benoemen we **wat ieder teamlid inbrengt** en spreken we ons **respect naar elkaar** uit. Daarnaast schrijven we **alle documentatie in het Engels**, zodat teams die het project later overnemen, **ongeacht hun achtergrond**, alles kunnen lezen en begrijpen.
 
## 3. Communiceren
 
### 3.3.1 Luistert, vat samen, verifieert en vraagt door tot een boodschap helder is
 
Voor de **sprint review** in S14 hebben we **rollen verdeeld** en **vooraf vragen opgesteld** in een [**agenda**](https://docs.google.com/document/d/1k_rSTGfryonBM1Xn07k3TMtz1OUYmUmY-UdqWKtk9AY/edit?tab=t.eb8gbam6dm3s). Omdat er stakeholders met een **CMD-achtergrond** bij waren, konden we **doorvragen op technische punten** tot het helder was. Alles is genoteerd in een [**documentatie-issue**](https://github.com/fdnd-agency/toolgankelijk/issues/337), dat ik daarna heb **vertaald naar losse [taken](https://github.com/fdnd-agency/toolgankelijk/issues/341) en [user stories](https://github.com/fdnd-agency/toolgankelijk/issues/340)**.
 
Bij de **DRY-sessie** hebben we **geluisterd** naar de [**feedback van het andere team**](https://github.com/fdnd-agency/toolgankelijk/wiki/Wrap%E2%80%90up-28%E2%80%9010): **states in een component** stond al in een [issue](https://github.com/fdnd-agency/toolgankelijk/issues/366), en het **opsplitsen van meerdere e-mails met JS** staat nu als [**nieuwe user story**](https://github.com/fdnd-agency/toolgankelijk/issues/368) op het board.
 
In de S15 sprint review was **alleen de projectmanager** aanwezig; we hebben daarom een **extra feedbackmoment** afgesproken en het besprokene **gemaild naar de inhoudelijke stakeholders**. Het verloop staat in het [**sprint review-verslag**](https://github.com/fdnd-agency/toolgankelijk/blob/dev/docs/sprint-reviews/sprint15-29-10-2026.md).
 
### 3.3.2 Kan ontwerpkeuzes, eigen ideeën en producten overtuigend overbrengen aan belanghebbenden
 
Bij de [**design critique**](https://github.com/fdnd-agency/toolgankelijk/issues/326) heb ik het ontwerp gepresenteerd **in de volgorde van de user flow**, zodat de **keuzes logisch te volgen** waren.
 
In de **sprint reviews** presenteerden we het opgeleverde werk aan de **opdrachtgever** ([S14](https://github.com/fdnd-agency/toolgankelijk/issues/337), [S15](https://github.com/fdnd-agency/toolgankelijk/blob/dev/docs/sprint-reviews/sprint15-29-10-2026.md)); de product owner was **positief verrast** en in S15 **tevreden over hoe we eerdere feedback hadden verwerkt**.
 
Bij de [**DRY-sessie**](https://github.com/fdnd-agency/toolgankelijk/wiki/Wrap%E2%80%90up-28%E2%80%9010) heb ik aan een ander team **uitgelegd en met voorbeelden laten zien** hoe wij DRY in ons project toepassen. **Leerpunt:** meer context over het project geven, zodat de ander gerichter feedback kan geven.
 
### 3.3.3 Documenteert op professionele wijze en bespreekt voortgang binnen het team
 
**Feedback leg ik vast in issues** ([1](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/24), [2](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/23), [3](https://github.com/SebBastiaans/your-tribe-for-life-squad-page/issues/13)) en **koppel ik aan commits**. Afspraken staan in [**CONTRIBUTING.md**](https://github.com/fdnd-agency/toolgankelijk/blob/dev/docs/CONTRIBUTING.md), sprint reviews in een [**verslag**](https://github.com/fdnd-agency/toolgankelijk/blob/dev/docs/sprint-reviews/sprint15-29-10-2026.md) en retrospectives in de [**wiki**](https://github.com/fdnd-agency/toolgankelijk/wiki/Retrospect-2026%E2%80%902027). **Voortgang bespreken we in stand-ups.**
 
Daarnaast houden we de [**README.md**](https://github.com/fdnd-agency/toolgankelijk/blob/dev/README.md) bij en werken we daarin de **voortgang van het project** bij, zodat iedereen kan zien waar het project staat.
 
## 4. Probleemoplossend vermogen
 
### 3.4.2 Schetst om gedachten en processen te verkennen en abstracte begrippen over te brengen
 
Het bestaande **datamodel** heb ik met een [**bron over ER-diagrammen**](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) gecontroleerd en naast onze [**sitemap**](https://www.figma.com/design/MRdYHm15GQyh823jqNpBjk/Team-Canvas?node-id=39-146&t=sr4Zm6wMqrjJU4AU-1) gelegd om te zien of **alle routes** erin terugkomen. **Leerpunt:** zelf vanaf nul een datamodel schetsen in plaats van een bestaand model te controleren.
 
Bij de **workshop over compositie** heb ik de principes beschreven en ze in een groepje [**uitgetekend op het whiteboard**](https://app.portflow.app/s/46E6D287/uirKNch7EJnxjx7oKwQznYjE/collection/444885/evidence/2854807/versions/latest), zodat **abstracte begrippen concreet** werden.
 
### 3.4.3 Bedenkt en implementeert complexe frontend code en gebruikt daarbij tools en frameworks
 
In **SvelteKit** [**fetch ik de Directus REST API**](https://github.com/SebBastiaans/your-tribe-for-life-profile-card/blob/559651f8b1550c1b662ff88288c1071349f3ac71/src/routes/%2Bpage.server.js#L2), [**zet ik de JSON om**](https://github.com/SebBastiaans/your-tribe-for-life-profile-card/blob/559651f8b1550c1b662ff88288c1071349f3ac71/src/routes/%2Bpage.server.js#L3) en [**return ik person**](https://github.com/SebBastiaans/your-tribe-for-life-profile-card/blob/559651f8b1550c1b662ff88288c1071349f3ac71/src/routes/%2Bpage.server.js#L9-L11), dat ik [**in de pagina importeer**](https://github.com/SebBastiaans/your-tribe-for-life-profile-card/blob/559651f8b1550c1b662ff88288c1071349f3ac71/src/routes/%2Bpage.svelte#L6-L7) en [**weergeef**](https://github.com/SebBastiaans/your-tribe-for-life-profile-card/blob/559651f8b1550c1b662ff88288c1071349f3ac71/src/routes/%2Bpage.svelte#L57-L76).
 
Het **sterkste bewijs** is het **breadcrumb/filter-component** dat ik **server-side first** opnieuw heb gebouwd. **Zonder JS** werkt het via een [**formulier met submit-knop**](https://github.com/fdnd-agency/toolgankelijk/blob/1ea8beb5b55e59f3367280eaf958cb08e575fe88/src/lib/components/organisms/breadCrumbs.svelte#L59-L71). De server rendert [**`enhanced = false` met de `$state` rune**](https://github.com/fdnd-agency/toolgankelijk/blob/1ea8beb5b55e59f3367280eaf958cb08e575fe88/src/lib/components/organisms/breadCrumbs.svelte#L12); [**in `onMount`**](https://github.com/fdnd-agency/toolgankelijk/blob/1ea8beb5b55e59f3367280eaf958cb08e575fe88/src/lib/components/organisms/breadCrumbs.svelte#L14-L16) wordt dat `true`, waarna [**`{#if !enhanced}`**](https://github.com/fdnd-agency/toolgankelijk/blob/1ea8beb5b55e59f3367280eaf958cb08e575fe88/src/lib/components/organisms/breadCrumbs.svelte#L68) de **‘Ga’-knop verbergt**.
 
[**`handleChange`**](https://github.com/fdnd-agency/toolgankelijk/blob/1ea8beb5b55e59f3367280eaf958cb08e575fe88/src/lib/components/organisms/breadCrumbs.svelte#L19-L21) leest het formulier met **`FormData`**, bouwt het pad met [**`breadcrumbPath`**](https://github.com/fdnd-agency/toolgankelijk/blob/dev/src/lib/utils/breadcrumbPath.js) en navigeert met **`goto()` client-side, zonder volledige reload**. [**`selectedPartner`**](https://github.com/fdnd-agency/toolgankelijk/blob/1ea8beb5b55e59f3367280eaf958cb08e575fe88/src/lib/components/organisms/breadCrumbs.svelte#L25-L27) is **`$derived` uit de URL-params**, zodat de juiste optie automatisch geselecteerd blijft.
 
Hiermee kan ik het **verschil uitleggen tussen `$state`** (een waarde die je zelf aanpast) **en `$derived`** (een waarde die Svelte uit andere waarden berekent).
 
## 5. Lerend vermogen
 
### 3.5.2 Maakt aangeboden en zelf gevonden materie eigen, gebruikt dit bij leertaken en wisselt ervaringen uit binnen de tribe
 
Uit een [**aangereikte bron**](https://blog.master.dev/new-things-you-should-know-about-html-here-in-mid-2026/) heb ik geleerd hoe je een **`<select>` volledig met CSS stylet**. Daarna heb ik een [**prototype in CodePen**](https://codepen.io/editor/Seb-bastiaans/pen/01a0b548-a4d3-7687-9e96-5c529d6149c3) gebouwd en dat **gedeeld in het Random-kanaal op Teams**, zodat anderen in de tribe het ook kunnen gebruiken. **Leerpunt:** zulke experimenten in lestijd doen, zodat ik meteen vragen kan stellen.
 
Na het **voortgangsgesprek met Suus** ben ik de **webblogs** die ik volg **structureel gaan bijhouden** tijdens de treinreis naar school. Zo vond ik **buiten de living standards om** een CSS-feature die ik nog niet kende, de **`random()`-functie**, en die heb ik [**gedeeld in het Random-kanaal op Teams**](https://teams.microsoft.com/l/message/19:c8fa44c2dad14c04a7a6ab87b6fec44d@thread.tacv2/1792410437268?tenantId=0907bb1e-21fc-476f-8843-02d09ceb59a7&groupId=87eda2be-fa18-4311-a3b3-494f7a574181&parentMessageId=1792410437268&teamName=FDND%202627&channelName=Random&createdTime=1792410437268).