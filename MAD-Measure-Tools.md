<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/MAD-Utilities"><img src="https://img.shields.io/badge/MAD Utilities-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 MAD Measure Tools</h1>

#### 🔹 Introduzione
MAD Measure Tools è un addon dedicato alla misurazione interattiva in Blender. Permette di visualizzare in tempo reale la lunghezza degli edge selezionati, effettuare misurazioni tra vertici con snap dinamico e rimuovere facilmente tutte le misure dalla viewport.

Strumento ideale per rigger, modellatori e TD che hanno bisogno di verificare proporzioni o distanze durante il lavoro tecnico.

---

#### 🧩 Pannello: MAD Measure Tools

##### 📏 Toggle Edge Measure
Attiva/disattiva la visualizzazione delle misure sugli **edge selezionati** in Edit Mode. Le distanze vengono visualizzate al centro di ogni edge come testo sovrapposto alla viewport.

- Richiede una mesh in Edit Mode.
- Il testo mostra la distanza in metri, con due decimali.
- Le linee verdi sono disegnate tramite `gpu.shader`.

🔁 *Riattiva per aggiornare se cambi selezione.*

---

##### 📍 Snap Vertex Measure
Avvia una modalità interattiva per misurare la distanza tra due vertici, con snapping preciso al punto selezionato.

- Premi su due vertici in sequenza.
- Il sistema calcola la distanza 3D e la mostra nella viewport.
- Supporta snapping a vertici esistenti.

📌 *Perfetto per misure precise tra elementi scollegati.*

---

##### 🧹 Clear Measures
Rimuove tutte le misurazioni attive dalla viewport.

- Disattiva i draw handler e svuota le liste di snap o edge misurati.
- Utile per ripulire prima di cambiare modalità o selezione.

---

#### 🛠️ Note Finali
- Compatibile con Blender 4.3+
- Le misure sono **non distruttive** e visibili solo in viewport
- Funziona solo in Edit Mode su oggetti `Mesh`