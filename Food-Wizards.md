<h1 align="center">Food Wizards</h1>

<p align="center">
  <a href="#fw-layout-ops"><img src="https://img.shields.io/badge/FW Layout Ops-blue?style=for-the-badge"></a>
  <a href="#fw-render-ops"><img src="https://img.shields.io/badge/FW Render Ops-blue?style=for-the-badge"></a>
  <a href="#fw-workflow-ops"><img src="https://img.shields.io/badge/FW Workflow Ops-blue?style=for-the-badge"></a>
  <a href="#fw-vfx-ops"><img src="https://img.shields.io/badge/FW Vfx Ops-blue?style=for-the-badge"></a>
</p>

## 🚀 FW Layout Ops <a name="foodwizards"></a>
<p>Questo addon fornisce una serie di strumenti per facilitare la gestione delle scene, delle camere e delle azioni nel processo di produzione</p>

---

#### 🖥️ Pannello UI
L'addon aggiunge un pannello nella sezione **View 3D > Sidebar > Food Wizards**, con tre categorie principali:

- **Shot Sorting** → Strumenti per la gestione delle camere e degli shot.
- **Scene Actions** → Operazioni sulle scene.
- **ANM Fast Actions** → Strumenti rapidi per l'animazione.
- **Actions Ops** → Gestione delle azioni su armature.

---

#### Funzionalità Principali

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
-**ANM Col**: Crea 3 scene per linkare asset, ovver: **>CHR<**  **>PRP<**  **>SET<**.
- **Root Fix**: Rinomina i root in minuscolo di tutti i CTRL_asset.
- **Toggle CTRL**: Attiva/disattiva la visualizzazione nella scena dei Character CTRL.
- **Clean Markers**: Rimuove tutti marker non utilizzati.
- **Shot Col**: Crea collection per ogni shot relativo ai marker in scena Lay.
- **Render Set** Imposta i setting di render per tutte le scene.

##### 🛠️ ACTIONS OPS

- **Set Action**: Seleziona tramite pointer l'azione utile.
- **Assign Action**: Assegna l'azione a un'armatura selezionata.





---

## 🔧 Registrazione & Deregistrazione
L'addon utilizza la funzione `register()` per registrare tutti gli operatori, le proprietà e i pannelli. La funzione `unregister()` pulisce tutto quando l'addon viene disattivato.

---

## 📜 Licenza
Questo addon è distribuito sotto licenza **MIT**. Sentiti libero di modificarlo e migliorarlo!

---

## 📬 Contatti & Supporto
Se hai bisogno di aiuto o vuoi contribuire allo sviluppo dell'addon, apri una issue su GitHub o contattaci tramite Discord!

---

🚀 *Buon lavoro con FW Layout Ops!*

