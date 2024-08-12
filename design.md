Design
Het ontwerp van TheMona is gericht op modulariteit en eenvoud. Hieronder een overzicht van de belangrijkste designaspecten:

Hardware-ontwerp:
Knoppen: De 6 knoppen zijn aangesloten op de MCP23017 I/O Expander, die op zijn beurt via I2C is verbonden met de Raspberry Pi.
Verlichting: Elke knop is voorzien van LED-verlichting die kan worden aangestuurd door de Raspberry Pi om verschillende spelstatussen weer te geven.
Behuizing: Een compacte en robuuste behuizing zorgt ervoor dat het spel gemakkelijk kan worden vervoerd en bestand is tegen intensief gebruik.
Software-ontwerp:
GPIO-afhandeling: De knoppen worden uitgelezen via de MCP23017, en hun status wordt verwerkt door het spelprogramma op de Raspberry Pi.
Spelmodi: Verschillende spelmodi kunnen worden geconfigureerd via de code, waarbij elke knop een specifieke functie kan hebben (bijv. Start, Pauze, Straffen).
Uitbreiding: Nieuwe knoppen of functies kunnen eenvoudig worden toegevoegd door de code uit te breiden en de MCP23017 uit te breiden met extra ingangen.