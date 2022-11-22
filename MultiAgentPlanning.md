## Mounting point strategy:
I mounting point hanno due strategie di assegnazione: 
1. Random assigment
2. Phil function

## Task assignment strategy: 
1. I task vengono assegnati al mounting point con braccio deployed tale per cui il punto iniziale del task è piu vicino al mouting point

## Distretto: 
Creo il distretto in base al punto più lontano tra tutti i punti delle vaire task del braccio 

## Step del multiagent:
1. Planning punti non condivisi non intersecati (con strategia retract after completion (per ora)), Ordino le task per tempo richiesto per la completion e creo un nuovo punteggio per cui il punteggio viene pesato in base anche al tempo richiesto (andata e ritorno). Deve essere implementata una strategia per il planning della traiettoria che consideri i mounting point e li eviti.
2. I punti dei task condivisi sono contenuti nella zona d'intersezione, ma non tutti i punti della zona condivisa sono di task condivise