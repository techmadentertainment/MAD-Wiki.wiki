<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/Home-Page"><img src="https://img.shields.io/badge/Home Page-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 FW Layout Ops</h1>

#### 🔹 Introduzione
FW Layout Ops è un addon per Blender progettato per ottimizzare il flusso di lavoro della fase di layout nella produzione *Food Wizards*. Offre strumenti rapidi per ordinare shot, gestire scene, ripulire camere inutilizzate e semplificare l’organizzazione dell’animazione.

---

#### 🧩 Moduli Principali

##### 1. 🎞️ Shot Sorting
Pannello dedicato alla gestione e all'ordinamento degli shot nella timeline.

- **Starting shot:** imposta il primo numero da cui iniziare la numerazione automatica degli shot.
- **Sort shots:** analizza i marker della timeline e ordina i camera marker in base al frame, assegnando le camere agli shot in ordine progressivo.
- **Delete unused cameras:** rimuove automaticamente le camere non assegnate a nessun marker nella timeline.
- **Export CSV file:** genera un file `.csv` con la lista ordinata degli shot, utile per report di produzione o controllo versioni.

🔧 *Tip:* Assicurati che ogni marker abbia associata una camera prima di ordinare, per evitare errori.

---

##### 2. 🗂️ Scene Actions
Strumenti pensati per suddividere e gestire le scene animate.

- **Separate scenes:** crea automaticamente nuove scene per ogni marker o shot rilevato nella timeline.
- **Separate split scene:** simile a `Separate scenes`, ma divide la scena secondo una logica di split personalizzata (es. basata su campi specifici).
- **Delete anm scenes:** rimuove tutte le scene di animazione derivate in precedenza, utile per ripartire da zero.

📌 *Nota:* Le nuove scene generate mantengono i riferimenti corretti a camere e collezioni.

---

##### 3. ⚡ ANM Fast Actions
Azioni rapide per ottimizzare la scena durante la lavorazione animata.

- **All Simplify:** abilita il parametro `Simplify` per tutte le scene, riducendo il peso di playback.
- **ANM Coll:** crea o aggiorna la collezione specifica per gli asset animabili.
- **Toggle CTRL:** attiva/disattiva i controlli visivi degli oggetti animati (es. armature o empties).
- **Clean Markers:** rimuove eventuali marker non validi o duplicati.
- **Shot Coll:** organizza le collezioni in base agli shot, creando collezioni separate se necessario.
- **Render Set:** imposta i parametri di rendering ideali per la fase di layout (es. basse risoluzioni, override materiali, ecc.).

🔍 *Consiglio:* Usa `All Simplify` e `Toggle CTRL` durante il blocking per massimizzare le performance in viewport.

---

##### 4. 🎬 Actions Ops
Utility per gestire le action in modo mirato.

- **Set Action:** permette di assegnare manualmente un’action selezionata agli oggetti desiderati (es. character rig).
- **Set Actions:** applica l’action a tutti gli elementi selezionati, utile per propagare un’animazione base.

📂 *Suggerimento:* Comodo quando si lavora con proxy o rig leggeri e si vogliono trasferire rapidamente animazioni da un oggetto all’altro.

---

#### 🛠️ Note Finali
- Tutti gli strumenti sono **non distruttivi** e pensati per ottimizzare la produzione.
- L’addon è compatibile con Blender 4.1+ e rispetta le convenzioni di naming della pipeline *Food Wizards*.
- I moduli sono divisi in pannelli per favorire la chiarezza e l’organizzazione.

🌐 *Documentazione ufficiale:* [Food Wizards Wiki](https://github.com/techmadentertainment/MAD-Wiki/wiki/Food-Wizards#fw-layout-ops)