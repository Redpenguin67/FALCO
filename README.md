<div align="center">

<img src="assets/logo.png" width="160" alt="FALCO">

# FALCO

![Versione](https://img.shields.io/badge/versione-1.7.7-c0392b) ![Sistemi](https://img.shields.io/badge/Linux_·_Windows-0078d4) ![Licenza](https://img.shields.io/badge/Licenza-MIT-blue)

[![Scarica il .deb](https://img.shields.io/badge/⬇_Scarica-rp--falco__1.7.7--1__all.deb-c0392b?style=for-the-badge&logo=debian&logoColor=white)](https://github.com/Redpenguin67/FALCO/releases/download/v1.7.7/rp-falco_1.7.7-1_all.deb)

</div>

---

## 🎯 A cosa serve

**Forensic Analysis & Live Collection of OSINT** — breach assessment di indirizzi email, persone e domini aziendali.

## ✨ Che cosa fa

- 🛡️ **Data breach e gravità:** XposedOrNot e catalogo Have I Been Pwned, senza chiavi: data, dati esposti, tipo di password, gravità a regole fisse e «Cosa fare»; log di infostealer, diffusione documentata, risultato parziale se una fonte non risponde.
- 🚦 **«In sintesi» per chi decide:** semaforo gravità × età del breach, quattro numeri, le tre azioni più urgenti e cosa non è emerso. Regole fisse, senza AI: stesso input, stesso colore.
- 🏢 **Audit di dominio da elenco:** tutte le caselle di un'azienda da un CSV, a ritmo automatico con ripresa; riepilogo per la direzione per colore e reparto, senza servizi associati alle persone.
- 📈 **Confronto e controlli periodici:** ogni nuova analisi si confronta con la precedente: breach nuovi, peggioramenti, andamento. Promemoria di controllo ogni 3, 6 o 12 mesi.
- 👣 **Footprint dalla mail:** su quali siti è registrata (holehe incluso), senza tentativi di accesso né recupero password. Esiti Certo / Probabile / Da verificare.
- 🗂️ **Archivio incarico:** mandato firmato e PEC copiati senza modifiche, impronte SHA-256 nel report, scadenza di conservazione con promemoria; nessuna cancellazione automatica.
- 🎯 **Risultati affidabili e AI riservata:** profili Certo / Probabile / Da verificare, ricerche web con i soli risultati pertinenti, siti che rispondono sempre «trovato» scartati. All'AI solo dati aggregati.
- 🧰 **Strumenti:** controllo personale delle password (k-anonymity), parametri esportabili, test automatici offline. Nella Red Penguin OSINT Suite: chiavi API gestite con IGLOO, tema comune.

## Cosa serve

Debian e derivate (LMDE, Ubuntu, Kali) oppure Windows 10/11; Python 3.9+. Nessuna chiave obbligatoria: senza chiavi
funzionano breach check, Gravatar, GitHub e WhatsMyName. Per l'analisi AI basta una chiave gratuita Gemini o Groq,
da inserire in **IGLOO**. Su Windows il grafo delle relazioni richiede Graphviz, da installare a parte.

## Semaforo

La pagina «In sintesi» incrocia la **gravità** del breach (critico, alto, medio, basso) con la sua **età** (fino a 2
anni, da 3 a 5, oltre 5): un breach grave e recente è rosso, uno vecchio con dati poco sensibili è verde. Se una fonte
non risponde il risultato è dichiarato parziale, mai verde.

## Installazione

```bash
sudo apt install ./rp-falco_<versione>-1_all.deb
rp-falco                  # finestra, oppure la voce nel menu
rp-falco -e mail@dominio.it --incarico MR-2026-001 --footprint     # riga di comando
```

Il pacchetto è autosufficiente: installa le dipendenze (Graphviz compreso), crea la voce di menu e le cartelle. Per
Windows c'è il setup `FALCO-<versione>-setup.exe`.

## Uso lecito

Caselle e domini di terzi solo con un incarico e un'autorizzazione scritta: FALCO li allega al rapporto. Nessun
tentativo di accesso agli account, le password non vengono mai lette né conservate.

---
Red-Penguin · Antonio Mazzeo · IamRedPenguin@proton.me · licenza MIT (grafica riservata) · holehe GPL v3

## ⬇️ Scarica

Versione **1.7.7** · 🐧 Linux · 🪟 Windows (setup.exe)

| File | Che cos'è |
|---|---|
| [`rp-falco_1.7.7-1_all.deb`](https://github.com/Redpenguin67/FALCO/releases/download/v1.7.7/rp-falco_1.7.7-1_all.deb) | 📦 Pacchetto per Linux |
| [`FALCO-1.7.7-setup.exe`](https://github.com/Redpenguin67/FALCO/releases/download/v1.7.7/FALCO-1.7.7-setup.exe) | 🪟 Setup per Windows |
| [`FALCO_v1.7.7_Scheda.pdf`](https://github.com/Redpenguin67/FALCO/releases/download/v1.7.7/FALCO_v1.7.7_Scheda.pdf) | 📄 Scheda |
| [`FALCO_v1.7.7_Manuale_Operativo.pdf`](https://github.com/Redpenguin67/FALCO/releases/download/v1.7.7/FALCO_v1.7.7_Manuale_Operativo.pdf) | 📘 Manuale operativo |
| [`FALCO_Credits.pdf`](https://github.com/Redpenguin67/FALCO/releases/download/v1.7.7/FALCO_Credits.pdf) | 🏷️ Credits |

Tutti i file sono anche nella [Release v1.7.7](https://github.com/Redpenguin67/FALCO/releases/tag/v1.7.7); la versione precedente è fra le [Release](https://github.com/Redpenguin67/FALCO/releases).

## 🚀 Installazione su Linux

Scarica i file nella stessa cartella, apri un terminale lì e installa:
```bash
sudo apt install ./rp-falco_1.7.7-1_all.deb
```
Lo trovi nel menu principale, categoria **Red Penguin OSINT Suite**, o con il comando `rp-falco`. Si installa sopra la versione precedente: i parametri restano. I documenti sono anche in `/usr/share/doc/rp-falco/`.

Se la cartella è nella tua home, alla fine apt può scrivere «Lo scaricamento è eseguito come root, ma non in una sandbox…»: è solo un avviso, l'installazione è completa.

## 🪟 Windows

Scarica [`FALCO-1.7.7-setup.exe`](https://github.com/Redpenguin67/FALCO/releases/download/v1.7.7/FALCO-1.7.7-setup.exe) e avvialo: installa il programma con il suo menu Start; si disinstalla dal Pannello di controllo. Provato su Windows 11.

> [!IMPORTANT]
> **Avviso dell'antivirus.** Alcuni motori antivirus possono segnalare il `setup.exe` o il programma installato
> come sospetti. Sono **falsi positivi**: una reazione frequente ai programmi Python trasformati in eseguibile e
> **non firmati digitalmente**. Confronta l'impronta SHA-256 qui sotto e guarda il referto pubblico di VirusTotal.

| File | SHA-256 | VirusTotal |
|---|---|---|
| `FALCO-1.7.7-setup.exe` | `b4ca84d8f0b7676208716eb7f32f943e80c1b57d131cf1340e6ef79dd242a80c` | [Referto](https://www.virustotal.com/gui/file/b4ca84d8f0b7676208716eb7f32f943e80c1b57d131cf1340e6ef79dd242a80c) |

- **PowerShell:** `Get-FileHash .\FALCO-1.7.7-setup.exe -Algorithm SHA256`
- Al primo avvio Windows può mostrare *«Windows ha protetto il PC»* (SmartScreen) perché il file non è firmato: verificata l'impronta, scegli **Ulteriori informazioni → Esegui comunque**.

## 🔎 Impronte SHA-256

```
5d1b402cd8823105ab2292afc57b1bb5fe54bd4553d43dee07f07142a6856430  rp-falco_1.7.7-1_all.deb
b4ca84d8f0b7676208716eb7f32f943e80c1b57d131cf1340e6ef79dd242a80c  FALCO-1.7.7-setup.exe
```
Su Linux: `sha256sum <nome del file>`. Ogni nuova versione ha impronte diverse: confronta sempre con questa pagina.

## ⚖️ Uso lecito

> [!WARNING]
> Usa questo programma solo su sistemi, reti e dati di cui sei responsabile o per cui hai un'autorizzazione scritta. L'autore declina ogni responsabilità per un uso non corretto o illegale del software.

---

<div align="center">

⬅️ **[Torna a Red Penguin OSINT Suite](https://redpenguin67.github.io/suite.html)**

<sub>Powered by Red-Penguin 🐧 · licenza MIT · <a href="mailto:IamRedPenguin@proton.me">IamRedPenguin@proton.me</a></sub>

</div>
