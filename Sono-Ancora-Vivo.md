<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/Home-Page"><img src="https://img.shields.io/badge/Home Page-darkgreen?style=for-the-badge"></a>

<h1 align="center">Sono Ancora Vivo</h1>

<p align="center">
  <a href="#sav-layout-ops"><img src="https://img.shields.io/badge/SAV Layout Ops-blue?style=for-the-badge"></a>
  <a href="#sav-proxy-switcher"><img src="https://img.shields.io/badge/SAV Proxy Switcher-blue?style=for-the-badge"></a>
  <a href="#sav-special-ops"><img src="https://img.shields.io/badge/SAV Special Ops-blue?style=for-the-badge"></a>
</p>

---

## 🚀 SAV Layout Ops <a name="sav-layout-ops"></a>
<p>Questo add-on per Blender fornisce strumenti per la gestione delle scene di animazione, facilitando la creazione, l'organizzazione e la pulizia delle scene di layout e animazione.</p>

#### 🖥️ Pannello UI
L'addon aggiunge un pannello nella sezione **View 3D > Sidebar > Sono Ancora Vivo > SAV Layout Ops**, con 5 categorie principali:

- **Scene Setup** → Strumenti per la gestione delle scene.
- **Scene Cleanup** → Strumenti per la pulizia delle scene da camere e markers.
- **Asset Link** → Strumento per linkare in scena character, set e prop.
- **Actions** → Strumento per la gestione delle azioni.
- **Shots Splitter** → Strumento per la divisione delle scene.

##### 🎥 SCENE SETUP
- **Layout**: Crea una nuova scena di layout vuota per l'organizzazione della sequenza basandosi sul nome del file.
- **Animation**: Crea 3 scene per linkare asset, ovvero: >CHR< >PRP< >SET<.
- **All Scene Simplify**: Imposta il simplify di tutte le scene a 0 in viewport.

##### 🧹 SCENE CLEANUP
- **Sort Shots Numbering**: Ordina e rinomina i marker e le telecamere sequenzialmente.
- **Starting Shot**: Determina il primo shot da cui far partire **Sort Shots Numbering**
- **Orphan Cameras**: Rimuove tutte le camere e i camera rig non utilizzati.
- **Orphan Markers**: Rimuove tutti i markers non utilizzati.

##### 📦 ASSET LINK
- **CHR**: Lista dei characters in alberatura.
- **PRP**: Lista dei props in alberatura.
- **SET**: Lista dei sets in alberatura.

##### 🎬 ACTIONS
- **Assign**: Assegna l'azione all'armatura selezionata, rinominandola.

##### 🛠️ SHOTS SPLITTER
- **Collect Shot Assets**: Crea collection per ogni shot relativo ai marker in scena Lay.
- **Create Shots**: Crea copie della scena Lay divisa per shot, utilizzando i marker delle camere e creando per ogni chr un view layer dedicato.
- **Delete Shots**: Elimina tutte le scene di animazione non necessarie.

##### 🔗 LINK TO
Aggiungere un bottone al pannello Outliner per facilitare la gestione degli asset nelle scene.

🚀 *Buon lavoro con SAV Layout Ops!*



