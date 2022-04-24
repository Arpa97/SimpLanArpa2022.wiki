SimpLanArpa2022

# Esercizio 1
il primo esercizio proposto sul linguaggio SimpLan è stato quello di trovare gli eventuali errori lessicali all'interno di un file di input stampandoli in un file di output.
Per questo motivo è stato necessario creare un override dell'error handler predefinito di ANTLR, che stampa gli errori direttamente sulla console.
ErrorHandlerSimpLan è la classe che estende BaseErrorListener.
Al suo interno possiamo trovare i metodi:
- ErrorHandlerSimplan(): un semplice costruttore che individua dove verrà stampato l'errore 
- SyntaxError(Recognizer<?, ?> recognizer, Object offendingSymbol, int line, int charPositionInLine, String msg, RecognitionException e): override del metodo che modifica il messaggio di default stampato dal BaseErrorListener
- close(): si occupa di terminare lo scrittore di Java alla fine delle operazioni di scrittura del file.

## Esempio 1
<img width="1093" alt="Schermata 2022-04-24 alle 18 37 28" src="https://user-images.githubusercontent.com/28450128/164986749-d3e2c8b4-aef9-4a02-b917-23a1cea869e0.png">

## Esempio 2
<img width="1095" alt="Schermata 2022-04-24 alle 18 39 35" src="https://user-images.githubusercontent.com/28450128/164986857-1d3a525b-a2a5-4cb1-959d-671a01fdcac6.png">

# Esercizio 2
Il secondo esercizio consisteva nel creare la symbol table, implementata in questo caso come una lista di tabelle hash. Il suo scopo è quello di riconoscere:
- funzioni/variabili non dichiarate.
- dichiarazioni multiple di funzioni/variabili nello stesso en-
vironment.
Si è scelto di implementare la tabella dei simboli tramite una lista di oggetti di tipo Hash-Table inserendo al loro interno i token come oggetti  STentry, classe appositamente implementata per questo scopo. Le tabelle sono quindi popolate durante le chiamate ricorsive del metodo checkSemantics implementato da tutti i nodi corrispondenti ogni uno ad una regola della grammatica. 

Il visitor di default di SimpLan è stato esteso da SimpLanVisitorImpl che aggiunge la possibilità di creare un oggetto per ogni nodo incontrato.
Così facendo, è stato possibile usare la funzione checkSemantics per effettuare il controllo sui singoli nodi rispetto alla correttezza semantica.
## Esempio 1
<img width="893" alt="Schermata 2022-04-24 alle 18 58 32" src="https://user-images.githubusercontent.com/28450128/164987625-ccf4eedd-4920-469a-a927-6ecb684b7088.png">

## Esempio 2
<img width="892" alt="Schermata 2022-04-24 alle 18 59 52" src="https://user-images.githubusercontent.com/28450128/164987669-332b82d4-a43c-4a08-b8e4-9fe50de58ad6.png">

