<p align="center">
  <img src="assets/aplomb.png" width="96" alt="Icône Aplomb">
</p>

<h1 align="center">Aplomb</h1>

<p align="center">
  <b>Centrage de fenêtres au pixel près pour Windows</b><br>
  <sub>Trois raccourcis globaux configurables · compensation du cadre DWM · sélecteur à vignettes · centrage auto précis · zone de notification</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.2.3-blue?style=flat-square" alt="Version 1.2.3">
  <img src="https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square&logo=windows" alt="Windows">
  <img src="https://img.shields.io/badge/framework-PySide6-41CD52?style=flat-square&logo=qt" alt="PySide6">
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="Licence MIT">
</p>

<p align="center">
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <a href="./README.en.md">English</a>
  &nbsp;·&nbsp;
  <a href="./README.ja.md">日本語</a>
  &nbsp;·&nbsp;
  <strong>Français</strong>
</p>

## Présentation

**Aplomb** évoque à la fois le sang-froid et le fil à plomb. L'application suit la même philosophie : rester discrète et placer chaque fenêtre exactement là où elle doit être.

Aplomb réside dans la zone de notification et centre les fenêtres via trois raccourcis globaux optionnels. Il inclut un sélecteur à vignettes pour organiser plusieurs fenêtres, des règles de centrage automatique ciblant uniquement la fenêtre principale, une liste d'exclusion et des thèmes clair/sombre. Il n'effectue aucune scrutation au repos et son installeur par utilisateur ne requiert aucun droit administrateur.

![Paramètres d'Aplomb en mode sombre](screenshots/general-dark.png)

## Pourquoi un autre outil de centrage ?

Sous Windows, `GetWindowRect` inclut l'ombre invisible dessinée par le Desktop Window Manager (DWM). Centrer directement ce rectangle décale la fenêtre visible de plusieurs pixels vers le haut et la gauche.

Aplomb lit `DWMWA_EXTENDED_FRAME_BOUNDS` pour obtenir la bordure réellement visible, l'aligne au centre puis compense le décalage d'ombre. Le résultat est un centrage reproductible au pixel près (désactivable dans les paramètres pour comparer).

## Fonctionnalités

- **Trois actions ciblées** : centrer la fenêtre active, choisir des fenêtres à centrer ou centrer toutes les fenêtres éligibles.
- **Fenêtres élevées à la demande** : les fenêtres ordinaires sont toujours traitées sans élévation. Lors de la première action manuelle bloquée par les privilèges Windows, Aplomb demande une autorisation UAC unique puis réutilise un assistant dédié au centrage jusqu'à la fermeture. Les règles automatiques ne déclenchent jamais d'invite UAC en arrière-plan.
- **Centrage automatique précis** : les règles correspondent au chemin complet de l'exécutable, à la classe de fenêtre et à une signature structurelle stable afin d'ignorer les fenêtres secondaires et notifications du même processus. La fenêtre est centrée une seule fois après stabilisation initiale, puis vos déplacements sont pleinement respectés. Entièrement événementiel (`SetWinEventHook`), sans scrutation au repos. L'enregistrement automatique est désactivé par défaut.
- **Aucun raccourci imposé par défaut** : aucune combinaison globale n'est enregistrée tant que vous ne la définissez pas.
- **Sélecteur à vignettes** : s'ouvre toujours au centre de l'écran du curseur ; filtrage par titre ou processus, navigation au clavier et sélection multiple avec `Ctrl` + clic.
- **Multi-écrans natif** : chaque fenêtre est centrée sur l'écran où elle se trouve.
- **Respect des états** : les fenêtres plein écran, shell, ignorées ou figées sont ignorées ; le centrage par lot ignore aussi les fenêtres réduites/agrandies. En sélection individuelle, seule la future position restaurée (`rcNormalPosition`) est mise à jour sans modifier l'état courant.
- **Listes de programmes** : la liste d'exclusion agit par `.exe`, tandis que les règles automatiques ne peuvent être créées qu'à partir d'une fenêtre principale ouverte.
- **Thèmes système, clair et sombre** : interface sobre aux couleurs mates, bordures fines et coins arrondis.
- **Empreinte minimale au repos** : piloté par raccourcis uniquement.

## Utilisation du sélecteur

- Saisissez directement du texte pour filtrer par titre ou nom de processus.
- Flèches pour naviguer, `Entrée` pour centrer, `Échap` pour annuler et rendre le focus.
- Maintenez `Ctrl` en cliquant pour sélectionner et centrer plusieurs fenêtres à la fois.

![Sélecteur de fenêtres Aplomb](screenshots/picker-dark.png)

## Installation

### Installeur

Téléchargez `Aplomb-Setup-1.2.3.exe` depuis [Releases](../../releases).

- Installation dans `%LOCALAPPDATA%\Programs\Aplomb` sans UAC.
- Raccourci Bureau et démarrage avec Windows en option.
- Ajout au menu Démarrer et aux Programmes installés de Windows.
- Conserve les paramètres dans `%APPDATA%\Aplomb` lors de la désinstallation.

### Version portable

Téléchargez `Aplomb-1.2.3-portable.zip`, décompressez-le et lancez `Aplomb.exe`.

Les paramètres portables sont stockés dans le dossier `data\` voisin. Supprimez `portable.txt` pour basculer vers `%APPDATA%\Aplomb`.

### Exécuter depuis les sources

Prérequis : Windows 10 ou 11 et Python 3.10+.

```powershell
git clone https://github.com/StarsofDeduce/Aplomb.git
cd Aplomb
python -m pip install -r requirements.txt
python main.py
```

## Configuration

- Version installée : `%APPDATA%\Aplomb\config.json`
- Version portable : `<dossier d'application>\data\config.json`

```json
{
  "hotkey_center_current": "",
  "hotkey_center_select": "",
  "hotkey_center_all": "",
  "autostart": false,
  "show_notifications": true,
  "pixel_perfect": true,
  "theme": "system",
  "picker_thumbnails": true,
  "ignore_list": [],
  "remember_centered": true,
  "remember_after_manual_center": false,
  "remember_rules": [],
  "remembered_apps": []
}
```

Lors d'une mise à niveau depuis 1.1.x, l'ancien champ `remembered_apps` (basé uniquement sur le nom d'exécutable) est effacé une fois ; recréez des règles précises depuis les fenêtres principales ouvertes.

## Compilation

```powershell
python -m pip install -r requirements-dev.txt
python build.py            # exe + archive portable + installeur
python build.py exe        # exe uniquement
python build.py portable   # archive portable uniquement
python build.py setup      # installeur uniquement
```

Les artefacts sont produits dans `dist/`.

`requirements.txt` et `requirements-dev.txt` sont verrouillés par empreintes SHA. Pour mettre à jour les dépendances, modifiez les fichiers `.in` puis régénérez :

```powershell
python -m pip install pip-tools
pip-compile --allow-unsafe --generate-hashes --strip-extras -o requirements.txt requirements.in
pip-compile --allow-unsafe --generate-hashes --strip-extras -o requirements-dev.txt requirements-dev.in
```

L'installeur utilise [NSIS](https://nsis.sourceforge.io/) (à placer dans `.tools/nsis/` ou via variable d'environnement) :

```powershell
$env:NSIS_MAKENSIS = "C:/Program Files (x86)/NSIS/makensis.exe"
python build.py setup
```

## Captures d'écran

| Raccourcis clavier | Thème clair |
| :--- | :--- |
| ![Raccourcis clavier](screenshots/hotkeys-dark.png) | ![Thème clair](screenshots/general-light.png) |

| Listes de programmes | Choix parmi les fenêtres ouvertes |
| :--- | :--- |
| ![Listes de programmes](screenshots/lists-dark.png) | ![Sélection de fenêtre](screenshots/chooser-dark.png) |

## Structure du projet

```text
Aplomb/
├── app/
│   ├── win32api.py           # Déclarations ctypes et enveloppes Win32 sûres
│   ├── windows.py            # Découverte, filtrage et centrage des fenêtres
│   ├── elevated.py           # Assistant élevé à la demande réutilisé sur la session
│   ├── remember.py           # Règles de centrage automatique événementielles
│   ├── hotkeys.py            # RegisterHotKey et filtrage d'événements natifs
│   ├── thumbnails.py         # Capture de vignettes via PrintWindow
│   ├── icons.py              # Chargement et cache d'icônes
│   ├── config.py             # Configuration JSON atomique et mode portable
│   ├── autostart.py          # Démarrage utilisateur HKCU Run
│   └── ui/                   # Paramètres, sélecteur, icône, thèmes et contrôles
├── installer/                # Script NSIS et visuels d'installation
├── assets/                   # Icônes et images d'exécution
├── design/                   # Fichiers sources d'icônes
├── screenshots/
├── tools/                    # Tests, vérifications rapides et outils de build
├── main.py
├── build.py
├── requirements.in
├── requirements.txt
├── requirements-dev.in
└── requirements-dev.txt
```

## Vérifications de développement

```powershell
python tools/selftest.py    # Précision de centrage, raccourcis et auto-exclusion
python tools/ui_smoke.py    # Tests d'interaction paramètres et sélecteur
python tools/e2e.py         # Flux réel raccourci → centrage avec captures
python tools/hang_probe.py  # Temps de démarrage et réactivité du thread UI
```

## Notes d'implémentation

- La géométrie est relue à chaque opération afin d'éviter toute dérive sur centrages successifs.
- Les fenêtres réduites ou agrandies ne sont jamais restaurées d'office : seul `rcNormalPosition` via `GetWindowPlacement` est mis à jour, en évitant la zone de stationnement hors écran `(-32000, -32000)`.
- Les fenêtres plein écran sont toujours ignorées ; aucun raccourci de maximisation ou restauration n'est émis.
- Les déplacements passent `SWP_NOSIZE` afin d'éviter tout `WM_SIZE` superflu.
- La compensation d'ombre est bornée ; en cas d'écart anormal entre `GetWindowRect` et DWM (ex. virtualisation DPI), un repli propre sur le rectangle standard est utilisé.
- Le processus déclare sa prise en charge DPI *per-monitor-v2* avant la création de toute fenêtre.
- Le centrage automatique écoute les événements création/affichage/destruction, échantillonne brièvement la géométrie puis n'effectue qu'un unique déplacement une fois la position stabilisée.
- Les pages de paramètres maintiennent leurs dimensions préférées sous la zone visible afin d'empêcher tout gel Qt lors du glissement de fenêtre translucide.
- Les titres sont lus via `SendMessageTimeout` après `IsHungAppWindow` pour ne jamais bloquer le sélecteur.
- Les doublons natifs `WM_HOTKEY` sont filtrés par identifiant et horodatage, et les ressources GDI sont libérées dès la fermeture du sélecteur.

Mesures sur bureau 1080p avec sept fenêtres ouvertes :

| État | Empreinte mémoire |
| :--- | :--- |
| Base PySide6 (zone de notification) | 46,8 Mo |
| Aplomb au repos | 50,9 Mo |
| Fenêtre des paramètres ouverte | ~70 Mo |
| Sélecteur avec vignettes ouvert | ~80 Mo |
| Après 14 cycles d'ouverture/fermeture | 76,7 Mo, stable |

## Limitations connues

- Windows 10 et 11 uniquement.
- Les fenêtres plein écran exclusif ne sont pas déplacées.
- Aplomb attend jusqu'à ~0,8 s la fin du placement initial ; les rares apps qui repositionnent plus tard restent centrables par raccourci manuel.
- Certaines fenêtres Electron ou accélérées matériellement ne sont pas capturables par `PrintWindow` et affichent leur icône d'application.
- Ne lancez pas simultanément les versions installée et portable (verrou d'instance unique).
- La moitié bleu foncé de l'icône de notification offre un contraste limité en 16 px sur barre des tâches sombre.

## Licence

[MIT](LICENSE)
