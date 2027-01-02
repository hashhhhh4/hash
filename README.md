<p align="center">
  <img src="img/logo-hash-v2.png" alt="Logo hash" width="104" height="104" />
</p>

<h1 align="center">hash</h1>

<p align="center">
  <strong>La petite île dynamique de ton écran Windows.</strong><br />
  <sub>Une pilule discrète en haut de l’écran · musique, stats PC, temps d’écran, notes, Discord &amp; plus.</sub>
</p>

<p align="center">
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%20%2F%2011-111111?style=for-the-badge&logo=windows&logoColor=white" />
  <img alt="Rust + Tauri 2" src="https://img.shields.io/badge/Rust-Tauri%202-2a2a2e?style=for-the-badge&logo=rust&logoColor=white" />
  <img alt="Version 1.2.6" src="https://img.shields.io/badge/version-1.2.6-3f3f46?style=for-the-badge" />
  <img alt="FR & EN" src="https://img.shields.io/badge/Fran%C3%A7ais%20%26%20English-52525b?style=for-the-badge" />
</p>

<p align="center">
  <a href="https://hashhhhh4.github.io/hash/hash_1.2.6_x64-setup.exe"><b>⬇️ Télécharger pour Windows</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://hashhhhh4.github.io/hash/"><b>🌐 Site &amp; démo interactive</b></a>
</p>

<p align="center">
  <img src="img/closed.png" alt="Pilule hash fermée avec le visage logo" width="470" />
</p>

---

## 🖼️ Aperçu

| 🎵 Musique & paroles | 📊 Stats PC | ⏱️ Temps d’écran & Pomodoro |
|:---:|:---:|:---:|
| ![Musique](img/music.png) | ![PC](img/pc.png) | ![Temps](img/time.png) |

| 📝 Notes & calendrier | 🎮 VALORANT | ⚙️ Réglages (FR/EN) |
|:---:|:---:|:---:|
| ![Notes](img/notes.png) | ![VALORANT](img/valo.png) | ![Réglages](img/settings_en.png) |

---

## ✨ Tout ce que fait hash

| | |
|---|---|
| 🎵 **Musique live** | Spotify, navigateurs et lecteurs Windows : pochette, contrôles, barre cliquable, **paroles synchronisées**, volume général & par application (molette sur la pilule). |
| 📊 **PC en direct** | CPU, GPU (**NVIDIA + AMD/Intel** via compteurs Windows), RAM, VRAM, ping, résolution/Hz et bascule de résolution étirée. |
| 🎮 **Mode Jeu auto** | En plein écran, l’îlot se masque et **tous les relevés CPU/GPU s’arrêtent** → aucun impact FPS, puis tout revient au Bureau. |
| ⏱️ **Temps & focus** | Temps passé par application, graphique de la semaine, **Pomodoro 15/25/50** avec mode focus automatique. |
| 📝 **Notes & rappels** | Calendrier mensuel, notes épinglées, export `.md`, rappels créés depuis le texte (« demain 20h », « vendredi »). |
| 🏆 **Rangs cosmiques** | 8 paliers illustrés d’icônes SVG uniques (Étoile naissante → Soleil → Éclipse → Planète géante → Pulsar → Supernova → Trou noir → **Étoile polaire** 2 ans). Ta progression est conservée dans `rank.json`, **même après une mise à jour**, et restaurée par les sauvegardes. |
| 🎨 **À ton image** | Visage animé **Classique / Chat / Robot / Mignon**, thèmes sombre/clair, style opaque/verre, accent personnalisé, taille & position, mode fantôme. |
| 🔗 **Intégrations** | **Discord** micro/sourdine + raccourcis, **OBS** scènes/live/enregistrement, **Twitch**, et **VALORANT** (rang, RR, dernier match via l’API HenrikDev). |
| 🔒 **Local & léger** | Interface **FR/EN**, lancement avec Windows en option, données dans `%APPDATA%\app.hash.notch\`, **aucune télémétrie**. Sauvegarde auto du rang (`rank.json`), des réglages et des notes dans `backup\`, plus export/import complet sur le Bureau. |

---

## 🚀 Installation

1. **Télécharge** l’installeur : [hash_1.2.6_x64-setup.exe](https://hashhhhh4.github.io/hash/hash_1.2.6_x64-setup.exe) (ou le bouton du [site](https://hashhhhh4.github.io/hash/)).
2. **Double-clique** : installation par utilisateur, **sans droits administrateur**.
3. La pilule apparaît en haut de l’écran, avec l’icône `hash` près de l’horloge. C’est prêt.

<details>
<summary>ℹ️ Écran bleu SmartScreen (« Windows a protégé votre PC »)</summary>

L’installeur n’est pas signé avec un certificat payant. Clique sur **« Informations complémentaires »** puis **« Exécuter quand même »**. Tu peux aussi scanner le fichier avec ton antivirus.

</details>

**Démarrer avec Windows** : Réglages → Général → **Lancer avec Windows**.

---

## ⌨️ Raccourcis essentiels

| Raccourci | Action |
|---|---|
| `Ctrl + Alt + F` | Mode focus (petit trait discret) |
| `Ctrl + Alt + N` | Note rapide |
| `Ctrl + Alt + M` | Couper / réactiver le micro Discord |
| `Ctrl + Alt + D` | Sourdine Discord |
| `Ctrl + Alt + O` / `P` | Live OBS / Enregistrement OBS |
| `Ctrl + Alt + R` | Recharger hash |

Tous sont **modifiables** dans Réglages → Raccourcis (et fonctionnent en jeu).

---

## 🔧 Configurer les intégrations

Les guides pas à pas **Discord, OBS, Twitch et VALORANT** sont sur le site :

👉 **<https://hashhhhh4.github.io/hash/#guides>**

En résumé : Discord → crée une application sur [discord.com/developers](https://discord.com/developers/applications), ajoute `http://localhost` en redirect, colle l’ID + Secret dans hash ; OBS → active le serveur WebSocket (port `4455`) et colle le mot de passe ; VALORANT → entre ton `Pseudo#TAG` + une clé API HenrikDev gratuite.

---

## 🔒 Confidentialité & marques

Tout reste **en local** dans `%APPDATA%\app.hash.notch\` (`settings.json`, `rank.json`, `usage.json`, `notes.json`, jetons OAuth). Aucune publicité, aucun serveur de collecte.

> **Projet indépendant.** `hash` n’est **ni affilié à, ni sponsorisé par** **Riot Games / VALORANT** (données via l’API communautaire non officielle **HenrikDev**), **Spotify**, **OBS**, **Twitch** ou **Discord**. Les marques et logos cités appartiennent à leurs propriétaires et servent uniquement à identifier les services compatibles.

---

## 🛠️ Développer

<details>
<summary>Compiler depuis les sources (Node 18+, Rust stable, WebView2)</summary>

```powershell
npm install
npm run dev                  # développement
npx tauri build              # installeur NSIS dans src-tauri/target/release/bundle/nsis/
```

⚠️ Avec la toolchain **GNU/MinGW**, le chemin du projet **ne doit contenir ni espaces ni accents** (ex. `C:\dev\hash`). Avec **MSVC**, aucun souci.

Le backend est en Rust/Tauri 2 (`src-tauri/src/` : `media.rs` SMTC, `stats.rs` CPU/GPU/PDH, `audio.rs` WASAPI, `discord.rs`, `obs.rs`, `twitch.rs`, `winextra.rs`…), l’interface en HTML/CSS/JS (`ui/`, i18n FR/EN), et le site statique dans `site/`.

</details>

---

## 🇬🇧 English (short)

**hash** is a discreet Dynamic Island–style pill at the top of your Windows screen: music & synced lyrics, live PC stats (CPU, **NVIDIA + AMD/Intel** GPU via Windows counters, RAM, VRAM, ping), screen-time & Pomodoro, notes & reminders, an animated face, deep customization, Game Auto anti-lag mode, an 8-tier cosmic rank system with update-proof progression, plus Discord / OBS / Twitch / VALORANT integrations.

- **Install:** download [`hash_1.2.6_x64-setup.exe`](https://hashhhhh4.github.io/hash/hash_1.2.6_x64-setup.exe) and run it (per-user, no admin). SmartScreen → *More info → Run anyway*.
- **Website & live demo:** <https://hashhhhh4.github.io/hash/>
- **Hotkeys:** `Ctrl+Alt+F` Focus · `+N` Quick note · `+M` Discord mic · `+D` Deafen · `+O/P` OBS stream/record · `+R` Reload.
- **Privacy:** everything stays local in `%APPDATA%\app.hash.notch\` — no telemetry.
- **Independent project**, not affiliated with Riot Games/VALORANT (HenrikDev community API), Spotify, OBS, Twitch or Discord.

<p align="center"><sub>Built with Rust, Tauri 2, WebView2 · Lyrics by <a href="https://lrclib.net/">lrclib.net</a></sub></p>
