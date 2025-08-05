# Regressiemodel Salarisvoorspelling

## Projectbeschrijving
Dit project voert een lineaire regressie-analyse uit om het salaris van werknemers te voorspellen op basis van hun ervaringsjaren. Met een gegeven bias van 275 en gewicht van 90 wordt het regressiemodel opgesteld als:  
 y' = 275 + 90x   
waarbij (x) het aantal ervaringsjaren is en (y') het voorspelde salaris.

## Doelstellingen
1. Het opstellen van het lineaire regressiemodel met gegeven bias en gewicht.  
2. Salarisvoorspellingen maken voor elke werknemer in de dataset op basis van hun ervaringsjaren.  
3. De prestaties van het model evalueren met foutmetingen:  
   - Mean Squared Error (MSE)  
   - Root Mean Squared Error (RMSE)  
   - Mean Absolute Error (MAE)

## Dataset
De dataset bevat de volgende kolommen:  
- **Ervaringsjaren (x)**: Aantal jaren werkervaring van de werknemer.  
- **Salaris (y)**: Het daadwerkelijke salaris van de werknemer.  
- **Voorspeld salaris (y')**: Het door het model voorspelde salaris.  
- **Fout (y - y')**: Verschil tussen werkelijk en voorspeld salaris.  
- **Kwadraten van fouten**: Het kwadraat van de fout, gebruikt voor MSE berekening.  
- **Absolute fout**: De absolute waarde van de fout, gebruikt voor MAE berekening.

## Resultaten
Het model voorspelt salarissen met een MSE van 4438,3, RMSE van 66,6 en MAE van 54,3.

Deze foutmetingen geven aan dat het model redelijk nauwkeurige voorspellingen levert, hoewel er altijd ruimte is voor verbetering.

## Conclusie
De lineaire regressie met gegeven bias en gewicht biedt een bruikbare inschatting van salarissen op basis van ervaring. De evaluatie met MSE, RMSE en MAE ondersteunt de betrouwbaarheid van het model.
