
![](preview%201.png)

![](preview%202.png)

![](preview%203.png)

# Gestore Contatori

## Descrizione

Primo progetto della mia vita una volta entrato nel mondo del coding (Prima in Javascript e poi in Python).
Progetto che nasce dall'esigenza di un amico, che in quanto proprietario di un negozio con sala LAN, aveva bisogno di qualcosa che lo aiutasse a gestire ogni situazione per cliente, in base al caso di utilizzo e al prezzo prestabilito, con "Nome Cliente", "Tempo trascorso" che cambia colore in base al tempo trascorso ed un pannello di controllo con tasti compreso quello per calcolare il prezzo finale.  
In parte fatto con IA, ma sempre con la mia totale supervisione al codice.

## Esempio d'Utilizzo

Il Software ***all'avvio*** si presenta con ***un solo tasto "NUOVO"*** dove ***cliccando*** puoi aprire ***infiniti "Contatori"***.  
I "**Contatori**" sono disposti in ***righe***, e sono composti da ***vari elementi*** tra cui:

- **Barra d'Inserimento**:
    - Si può inserire il ***nome***, ***cognome*** o ***qualsiasi*** cosa ***testualmente*** per ***identificare il cliente o gruppo***.
- **Cronometro**:
    - Mostra il ***tempo trascorso*** in ***hh:mm:ss*** dal click sul ***tasto "AVVIA"***, dove ***da 0*** parte **bianco**, poi ***fino ai 30 minuti*** diventa **verde**, ***dai 30 ai 45*** diventa ***arancione*** mentre ***dai 60 (1h) in poi*** diventa **rosso**.
- **Pannello di Controllo**:
    - **Tasto "AVVIA"** che ***dopo il click*** diventa **"PAUSA"** che ***dopo la Pausa*** diventa **"RIPRENDI"**.
- **Menù Modalità**:
    - Un ***menù a tendina*** che mostra le 3 ***postazioni predefinite***, che serve per ***indicare il TIPO di SERVIZIO*** scelto dal cliente, annesso il ***prezzo in €/Min*** prestabilito di default dal cliente.
- **Tasto Calcola**:
    - Il **tasto "CALCOLA"** si può cliccare in ***qualunque momento*** per calcolare e mostrare ***in € il Prezzo Finale*** (€0,00).
- **Display Prezzo**:
    - **All'avvio dell'App** di default ***NON viene mostrato*** ma ***SOLO dopo il click*** del **tasto "CALCOLA"** ***accanto*** a quest'ultimo.

## Installazione

**È richiesta la versione minima v3.7 di Python.**  
[Aggiorna](https://www.python.org/downloads/)

**Installa il Framework grafico moderno da terminale:**  

```
pip install customtkinter
```

**Se ce l'hai già, aggiornala con:**
```
pip install customtkinter --upgrade
```

**Installa anche la Libreria "Pillow" per inserire il Tuo logo:**
```
pip install pillow
```
