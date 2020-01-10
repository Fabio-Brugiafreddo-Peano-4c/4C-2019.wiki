# Esercizio 1 
Abbiamo fatto il primo esercizio per verificare che più thread possono essere eseguiti contemporaneamente.
Abbiamo creato 2 classi (Hi e Hello) che estendavano la classe Thread da cui abbiamo ereditato start nel quale stampavamo hi e hello per 10 volte.
la stampa avviene in modo diverso ogni volta. Questo perchè il sistema operativo decide quale thread avviare per prima e se neccessario fermarlo e avviarne un'altro. 
# Esercizio 2
Per il secondo esercizio  ho creato una classe Say (estendendo Thread e implemendando il metodo start) che stampava una stringa per 10 volte. Nella classe main ho istanziato tre oggetti per stampare hi, hello e ciao. Avviandolo si creano 3 thred da una sola classe.
L'obbiettivo dell'esercizio è quello di verificare la possibilità di creare più thread da una sola classe. 
# Esercizio 3
Abbiamo fatto l'esercizio 2 per verificare che il main sia un thread e che va in conflitto con il thread di un'altra classe.
ho creato la classe inc1000 che estende la classe Thread e che incrementa una variabile public static "count", quindi di classe, di un'unità per millisecondo, fino ad arrivare a 1000 (usando Thrad.sleep per mettere in pausa il thread per un 1ms) per poi stampare 2000.
Però quando lo stampiamo ci da un valore vicino a 0 perchè count è una variabile di classe e quindi comune ai 3 thread e il main che stamperà il risultato prima che gli altri due avviati possano terminare la loro esecuzione. Per superare il problema abbiamo utilizzato:
Il comando join questo permette ai thread di terminare la loro esecuzione prima che il main possa stampare il risultato.
Tuttavia, il risultato non sarà ancora 2000 mqa si aggirerà, invece, intorno al 1000. Il problema è che per incrementare una variabile statica il thread deve prelevare la variabile, cambiarne il valore e salvare tale modifica nella memoria; ma durante tale processo il secondo thread può entrare in esecuzione e non permettere al primo thread di terminare la propria esecuzione. Questo causerà un incremento parziale della variabile. Si modifica quindi ulteriormente il progetto, aggiungendo un metodo nella classe Inc1000 che verrà eseguito nel metodo run del thread e che incrementerà a parte la variabile count. Tale metodo, Inc1(), avrà la caratteristica di essere un metodo Synchronized. Questa caratteristica permette al metodo di terminare la propria esecuzione prima di poter passare l'esecuzione ad un altro metodo di un altro thread. Ora, il risultato della stampa di count sarà finalmente 2000.


