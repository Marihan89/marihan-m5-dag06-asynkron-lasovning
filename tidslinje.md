# Tidslinje: rita vad som händer

Välj snutt 5 och snutt 10. Fyll i tabellerna steg för steg. Skriv vad som ligger i varje del **efter** varje steg.

Förklaring:

- **Anropsstacken** är den kod som körs just nu.
- **Microtask-kön** är promise-callbacks som väntar på att få köra.
- **Task-kön** är timer-callbacks och liknande som väntar på att få köra.
- Regel: när stacken är tom körs först ALLA microtasks, sedan EN task, sedan tomma microtasks igen, och så vidare.

## Snutt 5

| Steg | Vad händer                          | Stacken      | Microtask-kön | Task-kön   | Utskrift hittills     |
| ---- | ----------------------------------- | ------------ | ------------- | ---------- | --------------------- |
| 1    | setTimeout anropas                  | none         | none          | settimeout | none                  |
| 2    | Promise.resolve().then(...) anropas | none         | promise       | settimeout | none                  |
| 3    | console.log("sync")                 | log(sync)    | promis        | settimeout | "Sync"                |
| 4    | Stacken tom: vad körs först?        | log(promise) | none          | settimeout | sync / promise        |
| 5    | Nästa                               | settimeout   | none          | none       | sync/promis /timeout" |

## Snutt 10

| Steg | Vad händer                       | Stacken  | Microtask-kön | Task-kön           | Utskrift hittills       |
| ---- | -------------------------------- | -------- | ------------- | ------------------ | ----------------------- |
| 1    | console.log("1")                 | log("1") | none          | none               | "1"                     |
| 2    | första setTimeout                | none     | none          | settime1           | "1"                     |
| 3    | Promise.resolve().then(3)        | none     | log("3")      | settime1           | "1"                     |
| 4    | andra setTimeout                 | none     | log("3")      | settime1 /settime2 | "1"                     |
| 5    | console.log("6")                 | log("6") | log("3")      | settime1 /settime2 | "1"/"6"                 |
| 6    | stacken tom, microtask-kön först | log("3") | none          | settime1 /settime2 | "1"/"6"/"3"             |
| 7    | första tasken                    | log("2") | none          | settime2           | "1"/"6"/"3","2"         |
| 8    | andra tasken                     | log("4") | log("5")      | none               | "1"/"6"/"3","2","4"     |
| 9    | microtask 5                      | log("5") | none          | none               | "1"/"6"/"3","2","4","5" |

## Min förklaring i en mening

Varför kommer en promise-callback före en timer med 0 ms?
