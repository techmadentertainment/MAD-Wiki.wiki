<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/MAD-Mocap"><img src="https://img.shields.io/badge/MAD Mocap-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 MAD KEP Tools</h1>

#### 🔹 Introduzione
MAD KEP Tools è un addon per Blender pensato per supportare il lavoro di animatori e motion capture artist. Permette di marcare i keyframe con codifica semantica (EX, EI, EO, BD), convertire azioni tra 24fps e 60fps, e gestire livelli di animazione con funzioni avanzate come duplicazione e merge.

---

#### 🧩 Moduli Principali

##### 1. 🏷️ Marker Ops
Strumenti per creare marker temporali con significato specifico nella timeline:

- **Mark EX:** estremo (Extreme Key)
- **Mark EI:** inizio interpolazione (Ease In)
- **Mark EO:** fine interpolazione (Ease Out)
- **Mark BD:** breakdown (interpolazione intermedia)

Ogni tipo di marker assegna anche il `Keyframe Type` corrispondente.

- **Mark all keys:** assegna keyframe su tutti gli oggetti coinvolti.
- **Set Constant:** imposta tutti i keyframe con interpolazione `Constant`.

📌 *Nota:* utile per impostare blocchi narrativi e timing in modo preciso durante il blocking.

---

##### 2. 🔄 Action Conversion
Converti e adatta le azioni tra framerate diversi:

- **to 24 / to 60:** seleziona il framerate di destinazione.
- **Convert Marker:** adatta la posizione dei marker sulla timeline al nuovo framerate mantenendo la proporzione.
- **Convert Armature Action:** converte tutte le fcurve di un’azione armature (rescaling temporale completo).

🔧 *Suggerimento:* perfetto quando si importa mocap a 60fps ma si lavora a 24fps.

---

##### 3. 🧱 Animation Layers Ops
Strumenti per gestire livelli animati in modo non distruttivo.

- **Merge/Bake:** unisce i livelli selezionati e ne applica l’effetto nella traccia principale.
- **Duplicate Layer:** crea un duplicato della traccia di animazione attiva, utile per backup o alternative.
- **Extract Selected Bones (WIP):** in futuro permetterà di estrarre solo i keyframe di ossa selezionate.
- **Extract Marked Keyframes (WIP):** in futuro permetterà di duplicare i keyframe solo su marker EX, EI, EO, BD.

---

#### 🛠️ Note Finali
- L’addon è compatibile con Blender 4.3+
- Pensato per rig animabili e armature mocap
- Interfaccia compatta e organizzata per lavorare velocemente in scena