<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/Home-Page"><img src="https://img.shields.io/badge/Home Page-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 FW Render Ops</h1>

#### 🔹 Introduzione
FW Render Ops è un addon per Blender progettato per accelerare e standardizzare le operazioni di rendering nel contesto della pipeline *Food Wizards*. Include strumenti per semplificare la scena, gestire rig di shading, configurare scene di rendering, impostare View Layer per VFX e assegnare output coerenti per il rendering finale.

---

#### 🧩 Moduli Principali

##### 1. ⚙️ Generic Ops
Strumenti generali per ottimizzare la scena attuale.

- **Preview Sub Div / Render Sub Div:** imposta il livello di suddivisione per visualizzazione e render.
- **Set simplify to all scenes:** abilita il parametro `Simplify` su tutte le scene per migliorare le performance.
- **Set overscan to 105%:** imposta l'overscan della camera al 105% per evitare tagli nelle inquadrature.
- **Disable Distortion:** disattiva eventuali distorsioni ottiche applicate alle camere.

📌 *Nota:* È consigliabile usare questi strumenti prima del rendering per garantire uniformità.

---

##### 2. 🎨 Shading Ops
Permette di assegnare rapidamente rig di shading a personaggi (CHR) o ambienti (SET).

- **Add generic CHR/SET shd rig:** aggiunge un rig generico predefinito per il shading dei personaggi o dei set.
- **Add selected CHR/SET shd rig:** applica il rig di shading solo agli elementi selezionati.
- **Exclude Light Linking Collections:** esclude collezioni specifiche dal light linking, per evitare errori o conflitti in scena.

💡 *Tip:* Questi rig sono ottimizzati per la fase di lighting e shading prima del rendering.

---

##### 3. 🤖 Rig UI Ops
Modulo per gestire l'interfaccia personalizzata dei rig.

- **Select an armature:** permette la selezione di un armature attiva.
- **Run Rig UI:** apre l'interfaccia utente personalizzata associata al rig selezionato (custom properties, visibilità, ecc.).

---

##### 4. 🏗️ RDR Scene Ops
Funzioni dedicate alla creazione di scene specifiche per il rendering (`RDR` scenes).

- **Create RDR scenes:** genera scene duplicate ottimizzate per il rendering.
- **Delete RDR scenes:** elimina tutte le scene di tipo RDR, per ripulire il file.

---

##### 5. 🪞 View Layer & Compositing Ops
Gestione dei View Layer e dei nodi del compositing.

- **Enable Inside Body nodes:** attiva i nodi dedicati alla visualizzazione interna (utile per FX).
- **Add vfx / blr / transparent ViewLayer:** aggiunge View Layer separati per VFX, blur, o trasparenze.
- **Import Volume Collection:** importa una collezione specifica contenente volumi da rendere.

📌 *Nota:* Questi layer sono spesso associati a template di compositing predefiniti nella pipeline.

---

##### 6. 📁 Path Ops
Gestione degli output di rendering.

- **Set render output:** imposta il percorso di output standard per il render.
- **Set Flamenco output:** definisce il path secondo la struttura richiesta dal render manager Flamenco.

🔧 *Suggerimento:* Usa questi strumenti all’inizio della fase di render per evitare errori di salvataggio.

---

#### 🛠️ Note Finali
- L’addon è compatibile con Blender 4.3+.
- Tutte le operazioni sono **non distruttive** e pensate per l’uso in ambienti di produzione condivisi.
- La struttura modulare facilita l’adattamento alle esigenze specifiche di ciascun team.

🌐 *Documentazione ufficiale:* [Food Wizards Wiki](https://github.com/techmadentertainment/MAD-Wiki/wiki/FoodWizards#fw-render-ops)