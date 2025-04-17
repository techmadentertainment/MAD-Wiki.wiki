<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/MAD-Utilities"><img src="https://img.shields.io/badge/MAD Utilities-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 MAD Open UI</h1>

#### 🔹 Introduzione
MAD Load File UI è un addon progettato per facilitare il caricamento di file `.blend` tramite interfaccia visiva. Consente di selezionare un file template e uno da aprire, con un’opzione di sicurezza che verifica se il file attuale è stato salvato prima di procedere.

Perfetto per flussi di lavoro in cui si parte sempre da un file master e si vogliono caricare nuove versioni o scene correlate senza errori.

---

#### 🧩 Interfaccia

##### 📁 SET ABSOLUTE PATHS
- **Template:** specifica il file `.blend` di riferimento (può essere un file template della pipeline o di partenza).
- **To Open:** seleziona il file `.blend` da aprire effettivamente.
- **Save Check:** se attivo, il sistema controlla se il file corrente è stato salvato. In caso contrario, mostra un avviso visivo.

⚠️ *Avviso “File Save Warning”* viene mostrato nel pannello se `Save Check` è attivo e il file corrente non è stato salvato.

---

##### 🚀 Open File UI
- **Open File UI:** apre il file selezionato in “To Open”, con verifica opzionale se il file corrente è stato salvato.

💡 *Suggerimento:* utile per passare da una scena all’altra senza perdere modifiche, o per navigare velocemente nella struttura della pipeline.

---

#### 🛠️ Note Finali
- Compatibile con Blender 4.3+
- Si integra nella sezione **MAD Utilities** del pannello `3D View`
- Utilizza path assoluti per evitare errori di risoluzione in ambienti condivisi (es. SMB/NAS)