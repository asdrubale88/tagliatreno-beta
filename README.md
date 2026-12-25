# TagliaTreno (beta)

App Android per seguire i treni in Italia: ritardi, binari, avvisi e biglietti. In prova, gratuita.

**Non è un'app ufficiale.** Non è affiliata né approvata da Trenitalia, RFI, Italo o Trenord. I nomi dei treni e delle aziende appartengono ai rispettivi proprietari. Orari e ritardi vengono da fonti non ufficiali: possono essere sbagliati o smettere di arrivare. Prima di partire controlla i canali ufficiali.

## Cosa serve

Un telefono con **Android 16 o successivo** (processore arm64, cioè quasi tutti i telefoni recenti).

## Installare

1. Apri [l'ultimo rilascio](../../releases/latest) dal telefono e scarica il file `.apk`.
2. Aprilo e, se Android lo chiede, consenti l'installazione da quella fonte.

**Aggiornamenti:** dalla 0.2.31 l'app avvisa quando c'è una versione nuova e la installa da sola quando tocchi "Aggiorna" (la prima volta Android chiede il permesso). All'apertura, quando aggiorni i treni e ogni tanto mentre è aperta, controlla questa pagina su GitHub; si può spegnere in Opzioni > Info.

In alternativa: installa [Obtainium](https://obtainium.imranr.dev), scegli "Aggiungi app" e incolla l'indirizzo di questa pagina.

## I tuoi dati

- Non c'è un nostro server: il telefono chiede i dati direttamente alle fonti (ViaggiaTreno, RFI, Ministero dei Trasporti, lefrecce.it, OpenStreetMap, OpenFreeMap, e GitHub per gli aggiornamenti), che vedono il tuo indirizzo IP come per un normale sito.
- Treni seguiti, cronologia, biglietti importati e QR restano sul telefono. Il backup di Android, se attivo, copia nel tuo account Google preferiti, tratte, avvisi e impostazioni.
- La posizione è usata solo se la concedi.
- **Chat del treno:** i messaggi, anche vocali, passano da server pubblici di terzi (relay Nostr), cifrati per quel treno: chiunque segua lo stesso treno con l'app può leggerli. Non c'è moderazione; puoi bloccare un autore. Non scrivere dati personali.
- **Account Trenitalia (facoltativo, sperimentale):** accedi sul sito di Trenitalia dentro l'app. Con "Resta collegato" nome utente e password sono salvati cifrati sul telefono. L'app può inviare un rimborso solo se lo chiedi e lo confermi, e non si può annullare. Usare l'account così può violare le condizioni di Trenitalia: lo fai a tuo rischio.

L'app è fornita com'è, senza garanzie.

## Segnalare un problema

Apri una [segnalazione](../../issues): questa pagina è pubblica, quindi **non allegare** biglietti, QR, PNR, file di log o schermate con il tuo nome.

## Licenze

L'app non è open source: tutti i diritti riservati. Le licenze del software di terzi sono in [LICENZE.md](LICENZE.md).
