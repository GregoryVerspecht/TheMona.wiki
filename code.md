Code
De code voor TheMona is geschreven in Python en maakt gebruik van de RPi.GPIO- en Adafruit_MCP230xx-bibliotheken voor de interactie met de hardware.

Belangrijke Bestanden:
main.py: De hoofdbesturing van het spel, inclusief de logica voor de knoppen en verlichting.
config.py: Bevat de configuraties voor de spelmodi en de GPIO-instellingen.
requirements.txt: Lijst met Python-pakketten die nodig zijn om het project te draaien.
Stappen om de code te draaien:
Clone de repository:
bash
Copy code
git clone https://github.com/jouwgebruikersnaam/TheMona.git
Installeer de benodigde pakketten:
bash
Copy code
pip install -r requirements.txt
Start het spel:
bash
Copy code
python main.py
Uitbreidingen:
Voeg nieuwe knoppen toe door extra GPIO-pinnen te configureren in config.py.
Breid het spel uit met nieuwe functies door de logica in main.py aan te passen.