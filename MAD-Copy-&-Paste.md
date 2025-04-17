<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/MAD-Utilities"><img src="https://img.shields.io/badge/MAD Utilities-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 MAD Copy & Paste</h1>

#### 🔹 Introduzione
MAD Copy & Paste è un addon utility che consente di copiare e incollare rapidamente **trasformazioni** e **attributi personalizzati** tra ossa in modalità Pose.

È progettato per velocizzare le operazioni di duplicazione e trasposizione di valori durante la fase di rigging o animazione, specialmente quando si lavora su più lati (L/R) o layer di controllo.

---

#### 🧩 Funzionalità

##### 1. 🔁 Copia e Incolla Trasformazioni
Consente di salvare in memoria (come stringa) la posizione, rotazione e scala di un osso selezionato.

- **Copy Transforms:**
  - Salva `location`, `rotation_euler` o `rotation_quaternion` e `scale`.
  - Supporta tutte le modalità di rotazione di Blender.
- **Paste Transforms:**
  - Applica i valori salvati all’osso attivo in Pose Mode.

📌 *Nota:* I dati vengono formattati come stringa e possono essere anche incollati tra sessioni, se conservati.

---

##### 2. 🧬 Copia e Incolla Attributi Personalizzati
Analizza e copia tutti gli attributi custom (IDProperties) di un osso.

- **Copy Attributes:**
  - Estrae valori `float`, `int`, `bool`, `string` o array personalizzati.
- **Paste Attributes:**
  - Applica le stesse proprietà all’osso attivo (inclusi nomi e valori).

💡 *Pro tip:* Perfetto per replicare slider, visibilità, switch o qualsiasi proprietà custom tra ossa simmetriche o cloni.

---

##### 3. 📋 Compatibilità ClipBoard
L’addon utilizza una codifica interna per strutturare i dati con delimitatori (`_DIV_`, `_val_`) così da renderli compatibili con il clipboard o file `.txt`.

---

#### 🛠️ Note Finali
- Funziona in modalità `POSE` su oggetti Armature.
- Utile anche per rig modulari e sistemi di UI avanzata.
- Compatibile con Blender 4.3+.