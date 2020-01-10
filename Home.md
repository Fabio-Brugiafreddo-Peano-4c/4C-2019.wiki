# Esercizio 1
Abbiamo fatto il primo esercizio per verificare che più thread possono essere eseguiti contemporaneamente.
Abbiamo creato tre classi che estendavano la classe Thread da cui abbiamo ereditato start. In start abbiamo stampato 10 volte hi, hello, ciao.
la stampa avviene in modo diverso ogni volta. Questo perchè il sistema operativo decide quale thread avviare per prima e se neccessario fermarlo e avviarne un'altro
# Esercizio 2
Abbiamo fatto l'esercizio 2 per verificare che il main sia un thread e che va in conflitto con il thread di un'altra classe.
abbiamo creato due classi Inc1000 che incrementano un contatore (dichiarato statico) di 1 per 1000 volte.
Però quando lo stampiamo ci da un valore vicino a zero perchè count è una variabile di classe e quindi comune ai 3 thread e il main decide quale eseguire prima e quindi ogni volta si sovrascrive. Per superare il problema abbiamo utilizzato la keyword Syncronized, che impedisce al metodo di essere interrotto mentre è in esecuzione. Fatto cio il contatore stamperà 2000