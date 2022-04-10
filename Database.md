# Database:
Voor de database maak ik gebruik van Mongodb. Dit is een lokale database die je aan je applicatie kunt hangen. Met een database kan je dynamische content genereren die je niet hard in je code hoeft te zetten. Het voordeel hiervan is dat je makkelijk en snel veel data kunt ophalen, opslaan en aanpassen. Het voordeel van mongodb is dat het goed is geïntegreerd met nodeJS, en dat er een grote hoeveelheid documentatie voor beschikbaar is.

Het instellen van een database kan een hoop werk zijn. Je moet handmatig een database verbinding aanmaken, schema's aanmaken en query's schrijven. Ook moet je de data uit een post request in een query verwerken om die vervolgens op te slaan.

Je kan deze data opvragen door query's te schrijven die data uit de database lezen en op het scherm zetten. Voor mijn feature vraag ik de id's van de databasetabellen op, en serveer die vervolgens naar de view. Met een foreach loop toon ik alle database tabellen op het scherm, samen met het waarde van het bod.

![image](https://user-images.githubusercontent.com/32360693/162569765-1d0dd8c1-fb7e-4868-8aab-7e8eeb376c95.png)
_Data wordt opgevraagd uit de database_

![image](https://user-images.githubusercontent.com/32360693/162569781-7c329bb1-2e31-47d0-86fc-807b204c930c.png)
_Bod wordt geupdate met de data uit het formulier_

![image](https://user-images.githubusercontent.com/32360693/162569795-f96e6615-024b-421f-b96c-3baafb1e5ace.png)
_Het formulier waarmee de database wordt geupdate_

