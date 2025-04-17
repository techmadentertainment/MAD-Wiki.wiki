<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/MAD-Rigging"><img src="https://img.shields.io/badge/MAD Rigging-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 MAD Gpencil Rig</h1>

#### 🔹 Introduzione
MAD Gpencil Rig è un addon dedicato alla configurazione automatica di rig per **Grease Pencil**. Consente di creare una scena base con camera setup, generare un metarig organizzato in collezioni, aggiungere bendy bones e driver per un controllo più avanzato dell’animazione 2D.

---

#### 🧩 Moduli Principali

##### 1. 🎬 Starting GP Rig Setup
- **Setup Scene:** crea tre camere preconfigurate (`rig_cam_FR`, `rig_cam_SD`, `rig_cam_BK`) posizionate frontalmente, lateralmente e posteriormente. Le camere vengono organizzate in una collezione dedicata `rigging_cam` e viene impostata la risoluzione standard a 1080x1080.

📌 *Nota:* La vista attiva della scena viene impostata automaticamente su `rig_cam_FR`.

---

##### 2. 🎥 Set GP Camera View
Pulsanti rapidi per impostare la camera attiva della scena:

- **FRONT** → `rig_cam_FR`
- **SIDE** → `rig_cam_SD`
- **BACK** → `rig_cam_BK`

💡 *Suggerimento:* Utile per verificare la coerenza del disegno da ogni angolazione.

---

##### 3. 🦴 GP Metarig Setup
Strumenti per generare la struttura base del rig.

- **GP Metarig:** crea un armature chiamato `metarig`, con visibilità in wireframe e display in front attivo.
- **GP Collection:** crea collezioni speciali per i controlli bendy/scale e organizza i layer per uso in modalità solo.

📂 *Organizzazione chiara = rig leggibile.*

---

##### 4. 🪢 GP Bones Setup
Strumenti avanzati per la gestione di ossa e automatismi.

- **Bendy Bones:** aggiunge ossa di tipo Bendy & Scale alle ossa selezionate in Pose Mode.
- **Setup Drivers:** crea driver automatici per i controlli DEF selezionati, ottimizzando lo stretching e il controllo geometrico.

🔧 *Pro tip:* Combina bendy bones e driver per ottenere una deformazione fluida e artistica.

---

#### 🛠️ Note Finali
- Pensato per il rigging **Grease Pencil-based** (NPR 2D workflow)
- Tutti i componenti sono generati in modo **non distruttivo**
- Compatibile con Blender 4.1+

🌐 *Documentazione ufficiale:* [MAD Wiki – Gpencil Rig](https://github.com/techmadentertainment/MAD-Wiki/wiki/Rigging#mad-gpencil-rig)