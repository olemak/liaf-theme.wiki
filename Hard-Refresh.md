Ofte kan siden se "rar" ut, selv om man vet at det har blitt lastet opp ny styling (CSS), bilder eller script (javascript). 
Dette kan skje fordi gamle versjoner av disse filene blir liggende i nettleserens mellomlager (cache). Dette sparer tid ved valing lasting (statiske filer gjenbrukes uten å lastes ned på nytt hver gang), men kan være forvirrende da endringer man vet er gjort (eller noen har sagt er gjort) ikke vises.

Løsningen er å ta en "hard reload" på siden slik at de mellomragede filene blir lastet inn på nytt.

### Slik gjøres dette (i Chrome):
1. Åpne nettsiden på vanlig måte i nettleseren
2. Åpne Inspector - CONTROL + SHIFT + I
3. Reloade siden med SHIFT + F5