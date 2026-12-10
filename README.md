# Agent Learnings

Persoonlijke methode van jjj9999. Bron: [KAN-316](https://justinfusion3301.atlassian.net/browse/KAN-316). De modelrouter en de lichaamsatlas zijn aparte projecten.

| Ticket | Werkwijze |
|---|---|
|316|Begin met doel, referentiebeelden en klaar-als. Lever brandbook, designboek, functionele specificatie, technisch draaiboek en besluiten over systeemontwerp, architectuur en security. Eerst beoordeling, daarna implementatie. Folderstructuur als contextwegwijzer, relevante SKILL.md-bestanden en voor/na-bewijs per actie.|
|318|Start evaluaties op een kale baseline zonder geheugen. Meet geheugen apart. Gebruik een sandbox, risicogerichte tests en releasegebonden controles voor toepasselijke normen. Homelab-runner en uitschakelbare Fire TV-previewmelding zijn routerideeën.|
|320|Bescherm de security-pipeline. Test relevante grenzen en leg per bevinding bewijs en herstel vast.|
|321|Eén agent bij een afgebakende opdracht, parallel werk voor onafhankelijke taken en een team bij afhankelijkheden. Vergelijk op dezelfde taak.|
|322|Benoem lead, uitvoerder, tester, QA, eindgebruiker en stakeholder waar relevant. Elke rol beoordeelt dezelfde preview.|
|323|Meet model, tools, skillvariant, inputtokens, outputtokens en kwaliteit. Vergelijk tokenreductie bij gelijkwaardige kwaliteit.|
|324|Gebruik vaste scenario’s op kale projecten. Registreer context, injecties, voor/na, gewijzigde regels, rollback en acceptatiescores. Toon resultaten per opzet in een dashboard.|
|325|Gebruik een echt project als proef. Roteer de aanpak. Overweeg stacked PRs en één volledige eindcontrole. Bewaak eenvoud, veiligheid, gedrag en performance. Agents wijzigen CI uitsluitend na review.|
|326|Modelonafhankelijke routing is een apart project. Leg model en provider vast voor reproduceerbare proeven.|
|327|Gebruik AI-linters. Controleer scope, ontbrekende tests en onbedoelde afhankelijkheden.|
|330|Kies vóór implementatie bewust web-, Android- en iOS-framework en SQL/NoSQL-opslag. Documenteer alternatieven en toets op een echte gebruikersroute.|

## Dashboard
Open dashboard.html lokaal en importeer een JSON-array met één rij per modelaanroep. Elke retry telt afzonderlijk. Neem uitsluitend gebruiksmetadata op. Voeg cached input niet nogmaals toe aan input. Zet een ontbrekende meting op null. Rapporteer passed en criteria één keer per run, bij het eindresultaat. Vergelijk varianten op dezelfde scenario’s.

Voorbeeld (fictief):

```json
[{"run_id":"run-1","prompt_id":"P1","model":"model-A","variant":"zonder skill","input_tokens":1200,"output_tokens":300,"passed":4,"criteria":5}]
```
