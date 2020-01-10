# Esercizio 1 
Abbiamo fatto il primo esercizio per verificare che più thread possono essere eseguiti contemporaneamente.
Abbiamo creato 2 classi (Hi e Hello) che estendavano la classe Thread da cui abbiamo ereditato start nel quale stampavamo hi e hello per 10 volte.
la stampa avviene in modo diverso ogni volta. Questo perchè il sistema operativo decide quale thread avviare per prima e se neccessario fermarlo e avviarne un'altro. 
# Esercizio 2
Per il secondo esercizio  ho creato una classe Say (estendendo Thread e implemendando il metodo start) che stampava una stringa per 10 volte. Nella classe main ho istanziato tre oggetti per stampare hi, hello e ciao. Avviandolo si creano 3 thred da una sola classe.
L'obbiettivo dell'esercizio è quello di verificare la possibilità di creare più thread da una sola classe. 
# Esercizio 3
Abbiamo fatto l'esercizio 2 per verificare che il main sia un thread e che va in conflitto con il thread di un'altra classe.
abbiamo creato due classi Inc1000 che incrementano un contatore (dichiarato statico) di 1 per 1000 volte, usando Thrad.sleep per mettere in pausa il thread per un 1ms, per poi stampare 2000.
Però quando lo stampiamo ci da un valore vicino a 0 perchè count è una variabile di classe e quindi comune ai 3 thread e il main decide quale eseguire prima e quindi ogni volta si sovrascrive. Per superare il problema abbiamo utilizzato:<br> 
-la keyword Synchronized, che impedisce al metodo di essere interrotto mentre è in esecuzione;<br>
-il metodo join per far si che il thread corrente rimanga in esecuzione fino alla fine;<br>
Fatto cio il contatore stamperà 2000