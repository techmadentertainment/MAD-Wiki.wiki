<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/Home-Page"><img src="https://img.shields.io/badge/Home Page-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 SAV Layout Ops v. 4.4.8</h1>

#### 🔹 Introduzione
SAV Layout Ops è un addon pensato per organizzare e ottimizzare il flusso di lavoro **layout + mocap + animazione** per il progetto *Sono Ancora Vivo*. I due pannelli principali, `Mocap` e `Animation`, permettono di creare la struttura delle scene, linkare asset, ordinare i camera shot, e gestire automaticamente le directory e le azioni.

---

## 🎬 TAB: Mocap

### 📁 Starting File
- **STB File:** campo per indicare il file .blend di storyboard.
- **Create Sequence Directory:** genera le directory necessarie alla sequenza attiva.
- **Setup File:** inizializza la scena corrente con configurazioni mocap standard.
- **Render Setup:** imposta automaticamente i parametri di rendering.
- **All Scene Simplify:** riduce tutte le impostazioni visive per performance elevate.

---

### 🧹 Scene Cleanup
- **Sort Shots Numbering:** ordina numericamente i camera shot nella scena.
- **Orphan Cameras:** elimina le camere non assegnate a shot.
- **Orphan Markers:** rimuove marker inutilizzati dalla timeline.
- **Set Cams Safe Area:** imposta la zona sicura sulle camere attive.

---

### 🔗 Asset Link
Permette di scegliere e linkare asset da tre categorie:

- **CHR:** personaggi
- **PRP:** oggetti di scena
- **SET:** ambienti
Supporta caricamento da repository condiviso (con filtro anti-DNT/Conflict).

---

### 🎭 Actions
- **Armature:** seleziona un'armatura da assegnare.
- **Action:** scegli un’azione animata (pose/mocap) e premi **Assign** per collegarla all’armatura.

---

### 🎞️ 60 Fps
Sezione dedicata all’adattamento di materiale mocap registrato a 60fps:

- **Create File:** crea una copia della scena con impostazioni a 60fps.
- **Convert Marker:** adatta i marker temporali alla nuova frequenza.
- **Convert Camera Actions:** scala le azioni camera.
- **Convert Storyboard:** sincronizza i marker STB.

---

## ✏️ TAB: Animation

### 🏗️ Scenes Setup
- **Layout:** setup rapido per animatic.
- **Animation:** setup avanzato per produzione animata.
- **All Scene Simplify:** come nel tab mocap, attiva modalità semplificata.

---

### 🧹 Scene Cleanup
Identica alla versione presente nel tab mocap.

---

### 🔗 Asset Link
Stessa struttura: CHR, PRP, SET con preview e selettore dinamico.

---

### 🎭 Actions
Uguale alla sezione del tab Mocap, ma pensata per fasi avanzate di animazione.

---

### 🎬 Shots Splitter
- **Collect Shot Assets:** raccoglie tutti gli asset per ogni shot.
- **Create Shots:** crea nuovi shot animatic.
- **Delete Shots:** rimuove i blocchi shot selezionati.

---

### ⚙️ Render Settings
- **Render Setup:** applica preset di rendering per animatic o finali.

---

#### 🛠️ Note Finali
- Compatibile con Blender 4.3+
- Richiede struttura file SAV e asset naming standard
- Ottimizzato per workflow con team distribuiti e struttura server/NAS

🌐 *Documentazione ufficiale:* [MAD Wiki – SAV Layout Ops](https://github.com/techmadentertainment/MAD-Wiki/wiki/Sono-Ancora-Vivo#sav-layout-ops)