l'elettronica di controllo di CRaC è basata su un pc a scheda singola con tecnologia ARM, il Raspberry PI0 W.

Sul Raspebberry è installato un OS Raspbian.

Ai **GPIO** del Raspberry sono connessi una serie di dispositivi I/O.

Questi dispositivi controllano o sono controllati dai livelli (High o Low) dei singoli GPIO, a loro volta gestiti dal codice scritto in python3.

I dispositivi I/O sono i seguenti:

**INPUT**
> 1. Microswitch di finecorsa del tetto scorrevole
> 1. Microswitch di fine corsa delle tende
> 1. Encoder rotativi per la lettura del grado di apertura delle tende

**OUTPUT**
> 1. Controller L298N per la gestione dei motori delle tende
> 1. Relè per l'apertura del tetto scorrevole
> 1. Relè per l'accensione dell'alimentatore del telescopio
> 1. Relè per l'accensione dell'alimentatore dei dispositivi di ripresa
> 1. Relè per l'accensione del pannello flat
> 1. Relè per l'accensione della luce in cupola

Logica de dispositivi di **INPUT** utilizzata in CRaC:

I dispositivi di input (microswitches) chiudendo il circuito portano a massa il GPIO ad essi collegati cambiandone cosi lo stato da alto a basso. Il codice legge il cambio di stato ed effettua le operazioni a questo collegate.

Gli encoder funzionano con lo stesso principio, alzando e abbassando il livello ad ogni step. Il codice conta queste variazioni e le converte nei valori angolari di apertura delle tende.

Logica de dispositivi di **OUTPUT** utilizzata in CRaC:





* [pagina precedente ](https://github.com/ara-astronomia/crac-server/wiki)
* [pagina seguente](https://github.com/ara-astronomia/crac-server/wiki/elenco-componenti)