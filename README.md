# Neuron Lab

Laboratorio virtuale di neurofisiologia in italiano. HTML5, CSS e JavaScript puro; nessuna dipendenza esterna, backend o raccolta dati.

## Avvio

Aprire `index.html` in un browser moderno (Chrome, Firefox, Safari, Edge). Per usarlo da smartphone tramite un URL, pubblicare `index.html` con un servizio di hosting statico. Per GitHub Pages: repository pubblico (oppure un piano che supporta Pages da repository privati), Settings → Pages → Deploy from a branch → main → / (root) → Save. La visibilità del sito Pages può essere distinta da quella del repository: verificare le impostazioni prima di abilitare Pages.

## Moduli

1. Membrana passiva: equazione di Nernst, equilibrio pesato per conduttanze, risposta RC, equazione di Goldman come stima indipendente con permeabilità relative.
2. Hodgkin–Huxley: integrazione RK4, stimolazione singola/doppia/treno, current clamp/voltage clamp ideale, gNa/gK/gLeak, ENa/EK/ELeak o concentrazioni, Q10, correnti, conduttanze, gating e driving force.
3. Sinapsi: concentrazioni efficaci di glutammato e GABA, cinetiche recettoriali AMPA/GABA-A, conduttanze, potenziali di inversione, EPSP/IPSP, shunting, integrazione temporale, voltage clamp ideale. Modello postsinaptico passivo; non genera spike.

## Uso

I parametri aggiornano i grafici automaticamente. Con **Salva controllo** si conserva il tracciato del modulo attivo, sovrapposto in tratteggio alle simulazioni successive. **Riproduci** anima il tracciato; il cursore temporale e la finestra scorrevole consentono di esplorare gli eventi. Le legende consentono di nascondere singole curve; passando sui grafici si leggono i valori. CSV esporta i dati della simulazione attiva (non il controllo). I preset ripartono dai valori di default del modulo. Le impostazioni e il controllo sono conservati durante la sessione, non dopo il ricaricamento della pagina.

## Modelli e limiti

Hodgkin & Huxley (1952), *J Physiol*, doi:10.1113/jphysiol.1952.sp004764. Parametri classici di assone di calamaro a 6,3 °C. Q10 = 3 applicato alle cinetiche; non è una calibrazione per neuroni umani. In modalità voltage clamp non viene modellato il transitorio capacitivo istantaneo. Le concentrazioni sono fisse; pompa, diffusione spaziale e variazioni di concentrazione intracellulari non sono simulate. Le cinetiche e le concentrazioni sinaptiche sono illustrative. Le unità di densità sono riferite alla membrana modellata. Le equazioni e i dettagli aggiuntivi sono visibili in ogni modulo.

## Verifica

`test.py` contiene test automatici per Chromium (Python + Playwright, Chromium installato; modificare il percorso dell'eseguibile se necessario). Verificati: spike HH classico, sottosoglia, TTX/TEA, voltage clamp, temperatura, aumento del K extracellulare, EPSP/IPSP, shunting, GABA depolarizzante, sommazione, confronto, animazione, CSV, dimensioni desktop e mobile. Non sono stati verificati browser Safari e dispositivi fisici.

Versione 1.0 — strumento didattico, non destinato a uso clinico.

### Compatibilità mobile
Interfaccia responsive con controlli touch ingranditi. Verificati tutti e tre i moduli in Chromium con emulazione touch a 320, 390, 768, 820, 1024 e 1180 px, in orientamento verticale e orizzontale. Safari e dispositivi fisici non ancora verificati.
