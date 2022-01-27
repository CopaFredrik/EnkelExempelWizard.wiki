# Wiki för EnkelExempelWizard!
Detta är det första exemplet för wizards i zenon.

## Wizards
Det går att skapa wizards både för editorn och runtime, precis som det går att skapa services för både editorn och runtime.
För de som är ovana med C# i kombination med zenon rekommenderar jag wizards. Services kräver mer förståelse för minneshantering och kan leda till tråkigheter. En wizard kör det den ska och avslutar sedan.

Jag brukar tjata om att bygga den egna koden för editorn och hålla runtime ren från egenutvecklade tillägg. Editorn kan du krascha hur mycket som helst utan att det påverkar produktionen. Att använda hembyggda komponenter i runtime innebär att du tar på dig ansvaret att det du gjort är testat för alla omständigheter, inklusive Murphy, och inte kommer att orsaka minnesläckor eller låsa tråden/trådarna för runtime.

COPA DATA ger inte support på Add-Ins eller annan kod som är egenutvecklad.
