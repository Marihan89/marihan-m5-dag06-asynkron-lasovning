# Förutsägelser: asynkron kod

Regler:

1. Titta på snutten i `snuttar/sNN.js` (eller på sidan `index.html`). **Kör den inte än.**
2. Skriv din gissning i tabellen: utskrifterna i den ordning du tror att de kommer, separerade med `|`.
3. Kör snutten (knappen _Kör_). Skriv vad som faktiskt skrevs ut.
4. Hade du rätt? Skriv en regel med egna ord för varje snutt du gissade fel på.

| Snutt | Min gissning (i ordning)                             | Faktisk utskrift                    | Rätt? | Min regel om jag hade fel                                                                             |
| ----- | ---------------------------------------------------- | ----------------------------------- | ----- | ----------------------------------------------------------------------------------------------------- | --- |
| 1     | copies all lines in order                            |                                     |       |                                                                                                       |
| 2     | log1 then 1og2 then the timeout                      |                                     |       |
| 3     | log then timeout with least time then longer         |                                     |       |                                                                                                       |
| 4     | log inside promis ,log ousite and the log of resolve |                                     |       |                                                                                                       |
| 5     | sync , timeout, promis                               | sync,promis,timeout                 | nope  | sync , promis , timeout                                                                               |
| 6     | first , 2, 6,2,3                                     | first 6,7                           | nope  | didnt apply 2\*3 to v and logged it "wasnt focusing"                                                  |
| 7     | fel:slut på mjölk , städar                           | same                                |       |                                                                                                       |
| 8     | beställer,sätter mig ,bullen ,kaffet                 | same                                |       |
| 9     | väntar på båda,(kaffe & bulle)                       | väntar på båda,[ 'kaffe', 'bulle' ] |       |                                                                                                       |     |
| 10    | 1 , 3 , 6 ,2,5,4                                     | 1,6,3,2,4,5                         | nope  | thought the promis 3 will occure before reaching last log and then we get to last promis then its log |
| 11    | c,a,ab                                               | c,ab                                | nope  | logged a by mistake                                                                                   |

## Tre meningar med egna ord

1. JavaScript väntar inte på `setTimeout`, utan ... continue executing then the callback is done when time is expired
2. En promise har tre tillstånd: ... fullfilled , rejected , pending
3. `then` körs alltid ... when the promiss is fullfilled successfully
