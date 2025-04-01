<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/Home-Page"><img src="https://img.shields.io/badge/Home Page-lightgreen?style=for-the-badge"></a>

<h1 align="center">Food Wizards</h1>

<p align="center">
  <a href="#fw-layout-ops"><img src="https://img.shields.io/badge/FW Layout Ops-blue?style=for-the-badge"></a>
  <a href="#fw-vfx-ops"><img src="https://img.shields.io/badge/FW Vfx Ops-blue?style=for-the-badge"></a>
  <a href="#fw-render-ops"><img src="https://img.shields.io/badge/FW Render Ops-grey?style=for-the-badge"></a>
  <a href="#fw-workflow-ops"><img src="https://img.shields.io/badge/FW Workflow Ops-grey?style=for-the-badge"></a>
</p>

---

## 🚀 FW Layout Ops <a name="fw-layout-ops"></a>
<p>Questo addon fornisce una serie di strumenti per facilitare la gestione delle scene, delle camere e delle azioni nel processo di produzione</p>

#### 🖥️ Pannello UI
L'addon aggiunge un pannello nella sezione **View 3D > Sidebar > Food Wizards**, con quattro categorie principali:

- **Shot Sorting** → Strumenti per la gestione delle camere e degli shot.
- **Scene Actions** → Operazioni sulle scene.
- **ANM Fast Actions** → Strumenti rapidi per l'animazione.
- **Actions Ops** → Gestione delle azioni su armature.

##### 🎥 SHOT SORTING
- **Starting Shot**: Determina il primo shot da cui far partire **Sort Shots**
- **Sort Shots**: Rinomina i marker e le camere in modo sequenziale.
- **Delete Unused Cameras**: Rimuove tutte le camere e i camera rig non utilizzati.
- **Export CSV** : Esporta un file CSV con informazioni rilevanti per Kitsu.

##### 🎬 SCENE ACTIONS
- **Separate Scenes**: Crea linked copy della scena Lay divisa per shot, utilizzando i marker delle camera.
- **Separate Split**: Crea linked copy della scena Lay divisa per shot, utilizzando i marker delle camera, per **Split Sequence**.
- **Delete Anm Scenes**: Rimuove tutte le scene di animazione non necessarie.

##### 🛠️ ANM FAST ACTIONS
- **All Scenes Simplify**: Imposta il simplify di tutte le scene a 0 in viewport.
- **ANM Col**: Crea 3 scene per linkare asset, ovvero: **>CHR<**  **>PRP<**  **>SET<**.
- **Root Fix**: Rinomina i root in minuscolo di tutti i CTRL_asset.
- **Toggle CTRL**: Attiva/disattiva la visualizzazione nella scena dei Character CTRL.
- **Clean Markers**: Rimuove tutti marker non utilizzati.
- **Shot Col**: Crea collection per ogni shot relativo ai marker in scena Lay.
- **Render Set** Imposta i setting di render per tutte le scene.

##### 🛠️ ACTIONS OPS

- **Set Action**: Seleziona tramite pointer l'azione utile.
- **Assign Action**: Assegna l'azione a un'armatura selezionata.

---

## 🚀 FW Vfx Ops<a name="fw-vfx-ops"></a>
<p>Questo addon fornisce operatori e utility per ottimizzare i flussi di lavoro VFX e Grease Pencil.</p>

#### 🖥️ Pannello UI
L'addon aggiunge due pannelli nella sezione **View 3D > Sidebar > Food Wizards**:

- **FW 8Bit Ops** → Strumenti per i file 8Bit.
- **FW Vfx Ops** → Strumenti per i file Vfx.

L'addon aggiunge inoltre 4 funzioni implementate in Blender:

- **AutoLock Inactive Layers**: Blocca tutti i layer tranne quello attivo in GP.
- **Show All**: Render visibili tutti i layer in GP.
- **Hide Others**: Nasconde tutti i layer tranne quello attivo in GP.
- **Server Checker**: Controlla il file path e mostra se il file è **Not Saved** o legato ad uno specifico server (**Biollante**).

##### 🎥 8BIT OPERATORS
- **File Selection**: Determina il file che ha le info relative al frame count
- **Set up Timeline**: Setup timeline basandosi sul file selezionato in **File Selection**.

##### 🎥 VFX OPERATORS
- **Set up VFX Scene**: Crea una collection VFX rinominata con il nome della scena e crea una GP base.
- **VFX Importer**: Importa velocemente dei VFX da una library interna.

---

## 🚀 FW Render Ops <a name="fw-render-ops"></a>
<p>Questo addon serve al reparto render per info specifiche chiedere a SPLIGI</p>

#### 🖥️ Pannello UI
L'addon aggiunge un pannello nella sezione **View 3D > Sidebar > Food Wizards**.

---

## 🚀 FW Workflow Ops<a name="fw-workflow-ops"></a>
<p>Questo addon serve al reparto render per info specifiche chiedere a SPLIGI</p>

#### 🖥️ Pannello UI
L'addon aggiunge un pannello nella sezione **View 3D > Sidebar > Food Wizards**.
