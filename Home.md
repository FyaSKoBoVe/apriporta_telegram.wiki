# Benvenuto nel **"apriporta_telegram"** wiki!

In questa guida troverai una spiegazione dettagliata su come far funzionare un apriporta utilizzando un ESP8266 e Telegram.

Così potrai controllare l'apriporta da qualsiasi luogo ti trovi.

Il progetto è nato per permettermi di aprire il portone del mio palazzo quando non sono in casa, ad esempio quando il corriere mi chiama per la consegna dicendo che in casa non c'è nessuno. In questo modo ho risolto questo problema.

Di seguito ci sono i passaggi da seguire per creare il progetto.

<br><br>

## Creare un Bot Telegram

**Passo 1: Aggiungere BotFather**

Devi aggiungere BotFather a [Telegram](https://play.google.com/store/apps/details?id=org.telegram.messenger&hl=en). Vai alla barra di ricerca di Telegram e digita "BotFather". È importante scrivere il nome esattamente per trovare il bot corretto. Con BotFather puoi programmare e gestire il tuo nuovo bot.

<img src="https://github.com/FyaSKoBoVe/apriporta/blob/c8f3c324c4badb8f8872f0d20b9cbef98e24ec1d/img/guidatelegram-03-img-01.jpg" width="auto" height="auto"/>

**Passo 2: Creare un nuovo bot**

Una volta aperto BotFather, puoi iniziare digitando il messaggio /newbot. 

<img src="https://github.com/FyaSKoBoVe/apriporta/blob/c8f3c324c4badb8f8872f0d20b9cbef98e24ec1d/img/guidatelegram-03-img-02.jpg" width="auto" height="auto"/>

Questo ti darà la possibilità di scegliere un nome per il tuo bot. 

<img src="https://github.com/FyaSKoBoVe/apriporta/blob/c8f3c324c4badb8f8872f0d20b9cbef98e24ec1d/img/guidatelegram-03-img-03.jpg" width="auto" height="auto"/>


Il nome è destinato principalmente a te, non sarà visualizzato pubblicamente. Ad esempio, puoi chiamarlo "TestBot".

Passo 3: Stabilire un username per il bot

Dopo aver assegnato il nome, devi scegliere un username per il tuo bot. L'username deve sempre terminare con "_bot", ad esempio "NewsletterTest_bot". 

<img src="https://github.com/FyaSKoBoVe/apriporta/blob/881df2e4dbb6097b4e13740673484c459a35faac/img/guidatelegram-03-img-04-1.jpg" width="auto" height="auto"/>


Questo è il nome con cui il tuo bot può essere trovato, quindi sceglilo con cura.

Passo 4: Salvare l'indirizzo API

BotFather ti genererà ora un indirizzo API. Questo è molto importante, poiché ne hai bisogno per controllare il tuo bot e consentirgli di inviare messaggi. Copia immediatamente questo indirizzo e salvalo in un posto sicuro.

<img src="https://github.com/FyaSKoBoVe/apriporta/blob/218ab8eedd1c3998f471300fc6217ec2eff0177f/img/guidatelegram-03-img-04.jpg" width="auto" height="auto"/>

<br>

Si noti le ultime indicazioni che il BotFather ci dà. Per prima cosa specifica che il nostro Bot ha un indirizzo web composto dal dominio t.me e seguito dallo username che gli abbiamo attribuito. Inoltre, aspetto molto importante, viene raccomandato di custodire gelosamente il token ottenuto in quanto rappresenta lo strumento per poter gestire il funzionamento del Bot.

Ed ecco fatto il Bot Telegram.

Per aggiungere un'immagine al tuo bot Telegram, segui questi semplici passaggi:

Devi prima aprire @BotFather. Una volta avviata la chat con BotFather, usa il comando /mybots per visualizzare la lista dei tuoi bot. Seleziona il bot desiderato e poi scegli l'opzione "Edit Bot". Da lì, potrai scegliere "Edit Botpic" per caricare una nuova foto profilo. 

<br><br>

## Trova chat ID
    1. Invia il Bot a chi lo potrà utilizzare
    2. Ogni utilizzatore dovrà mandarti il suo ID
      1. per trovarlo devono andare su  [@MyIDBot](https://telegram.me/myidbot) e 
nella chat mandare `/getid` per ottenere il proprio ID.
      2. Copia tutti gli ID

## Assemblaggio Circuito

Il circuito si può assemblare su una breadboard seguendo lo schema elettronico qui sotto. In questo modo, prima di fare il circuito stampato, si ha la possibilità di testarlo.

<img src="https://github.com/FyaSKoBoVe/apriporta/blob/3a743490508ad9bd0ced3ea0a67561c8f37dd8d4/img/schema01.png" width="1005" height="auto"/>

<br><br><br>

Qui sotto c'è un esempio di circuito stampato (PCB) creato con [EasyEDA](https://easyeda.com/)
(Questo è un esempio. Puoi farne uno da solo in modo che rispecchi le tue esigenze.)

<img src="https://github.com/FyaSKoBoVe/apriporta/blob/3a743490508ad9bd0ced3ea0a67561c8f37dd8d4/img/schemapcb1.png" width="1005" height="auto"/>

<br><br><br>

e qui un esempio di come potrebbe venire.

<img src="https://github.com/FyaSKoBoVe/apriporta/blob/3a743490508ad9bd0ced3ea0a67561c8f37dd8d4/img/3D_PCB1_2025-07-25.png" width="1005" height="auto"/>