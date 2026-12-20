# PC Monitor

Votre PC en temps réel : températures, performances, santé, nettoyage et jeux, dans une seule application pour
Windows 10 et 11. Interface en français ou en anglais, thème sombre ou clair.

### [⬇ Télécharger la dernière version](https://github.com/Meyodb/pc-monitor-releases/releases/latest)

![Tableau de bord de PC Monitor : processeur, carte graphique, températures, mémoire, réseau et stockage](images/tableau-de-bord.png)

*Captures prises en mode démo : les valeurs sont fictives.*

**Sommaire** : [Fonctions](#fonctions) · [Installer](#installer) · [Mises à jour](#mises-à-jour) ·
[Outils facultatifs](#outils-facultatifs) · [Vie privée](#vie-privée) · [Limites connues](#limites-connues)

## Fonctions

### Surveiller le matériel

| Page | Ce qu'elle montre |
|---|---|
| Tableau de bord | L'essentiel en un coup d'œil. Quatre profils (Complet, Gaming, Travail, Minimal) et les vôtres, avec des widgets à déplacer, agrandir ou masquer. |
| Processeur | Charge par cœur, fréquences réelles, températures, puissance, caches. |
| Carte graphique | Charge, température, ventilateur, puissance, mémoire vidéo, raisons du bridage, programmes qui l'utilisent. |
| Mémoire | Utilisée, en cache, compressée ; détail des barrettes ; programmes les plus gourmands. |
| Stockage | Débit et latence par disque, santé SMART (heures, usure, secteurs abîmés), chiffrement BitLocker. |
| Réseau | Débits, Wi-Fi, ping, données par application, appareils du réseau local, canaux Wi-Fi. |
| Capteurs | Tous les capteurs lisibles, avec minimum, maximum et moyenne. |
| Alimentation | Consommation en watts et en kWh, coût selon votre tarif, état de la batterie. |
| Historique | Courbes sur 1 heure à 90 jours, zoom, export CSV ou JSON. |

| Historique | Carte graphique |
|---|---|
| ![Page Historique : courbes de charge et de température sur 24 heures](images/historique.png) | ![Page Carte graphique : charge, température, mémoire vidéo et moteurs](images/carte-graphique.png) |
| **Stockage** | **Alimentation** |
| ![Page Stockage : activité et santé des disques](images/stockage.png) | ![Page Alimentation : consommation par jour sur 30 jours](images/alimentation.png) |

### Être prévenu

- **Alertes** : vous choisissez la mesure, le seuil et la durée, par exemple « processeur à plus de 85 °C pendant
  30 secondes ». Notification Windows, son et journal.
- **Score de santé** sur 100, calculé sur 10 critères, avec le détail de chacun et des recommandations.
- **Fiabilité** : écrans bleus, arrêts inattendus et plantages des 30 derniers jours, avec une piste sur leur cause.
- **Sécurité** : antivirus, pare-feu, BitLocker, Secure Boot et TPM, avec les points à corriger.

| Santé du PC | Fiabilité |
|---|---|
| ![Page Santé : score sur 100 et recommandations](images/sante.png) | ![Page Fiabilité : indice de stabilité, écrans bleus et plantages](images/fiabilite.png) |

### Jouer

- **Images par seconde**, 1 % low et temps d'image pendant la partie.
- **Overlay en jeu** : une fenêtre ordinaire posée au-dessus, rien n'est injecté dans le jeu. Elle est invisible en
  plein écran exclusif : choisissez « fenêtré sans bordure ».
- **Historique par jeu** : durée, images par seconde et températures de chaque partie.
- **Benchmarks** du processeur, de la mémoire et des disques, et test de stabilité qui s'arrête tout seul si une
  température dépasse le seuil.

![Page Jeux : images par seconde et réglages de l'overlay](images/jeux.png)

### Nettoyer et entretenir

- **Nettoyeur** : fichiers temporaires, caches des navigateurs, gros fichiers, doublons, restes de logiciels. Chaque
  action montre un aperçu et demande votre accord. Les mots de passe et le registre ne sont jamais touchés.
- **Pilotes** : versions, pilotes anciens, périphériques en erreur expliqués, sauvegarde et retour arrière.
- **Processus, services et démarrage** : voir ce qui tourne, terminer un programme, désactiver un lancement
  automatique.
- **Espace disque** : les plus gros dossiers et fichiers d'un disque.
- **Comparaison** : ce qui a changé sur le PC entre deux dates (matériel, pilotes, logiciels, réglages).
- **Rapport** : une fiche complète du PC en HTML et en PDF, identifiants masqués par défaut.

Chaque opération qui fait attendre montre son avancement : l'étape en cours, les Mo téléchargés ou les fichiers
traités, et le temps écoulé. Vous pouvez masquer la fenêtre : l'opération continue, et son résultat s'affiche à la fin.

![Mise à jour de deux logiciels : barre de progression, étape en cours et état de chaque logiciel](images/progression.png)

### Personnaliser et connecter

- **Widgets de bureau** transparents, mini-widget et icône dans la zone de notification.
- **Recherche globale** avec `Ctrl+K` ; `Ctrl+Alt+M` affiche ou masque la fenêtre.
- **Éclairage RGB** avec [OpenRGB](https://openrgb.org/) : couleurs, effets, horaires, couleur selon la température.
- **Ventilateurs** de la carte mère : courbes selon la température. Fonction expérimentale, désactivée par défaut.
- **Téléphone et autres PC** du réseau local, en lecture seule.
- **Intégrations** : Discord, Telegram, MQTT et Home Assistant, Prometheus, API REST, plugins Python.

## Installer

**Configuration** : Windows 10 (1809 ou plus récent) ou Windows 11, en 64 bits.

1. Téléchargez `PCMonitor-Setup-X.Y.Z.exe` depuis la
   [dernière version](https://github.com/Meyodb/pc-monitor-releases/releases/latest).
2. Lancez-le. Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur « Informations
   complémentaires », puis sur « Exécuter quand même » : le programme n'est pas signé.
3. Choisissez « pour moi » (sans droits administrateur) ou « pour tous les utilisateurs ».

<details>
<summary>Vérifier le fichier téléchargé</summary>

Dans PowerShell, comparez cette empreinte avec celle écrite sur la page de la version :

```powershell
Get-FileHash .\PCMonitor-Setup-*.exe
```

</details>

## Mises à jour

PC Monitor peut vous prévenir quand une nouvelle version sort. **Rien n'est activé sans votre accord** : la question
est posée au premier lancement, ou une seule fois après une mise à jour. Le choix se change ensuite dans la page
**À propos**, carte « Nouvelle version » :

![Carte « Nouvelle version » de la page À propos, avec la case « Chercher une nouvelle version une fois par jour »](images/nouvelle-version.png)

- L'application lit alors cette page GitHub une fois par jour, et vous prévient s'il y a du nouveau.
- Elle ne télécharge et n'installe rien toute seule : un bouton ouvre la page, et vous décidez.
- Pour installer la nouvelle version, fermez PC Monitor et lancez le nouvel installeur. Vos réglages sont gardés.
- La recherche existe depuis la 2.0.2, et la question depuis la 2.0.3. Les versions plus anciennes se mettent à jour
  à la main.

## Outils facultatifs

L'application fonctionne sans eux. Ils ajoutent des informations que Windows ne donne pas.

| Outil | Ce qu'il ajoute |
|---|---|
| [PawnIO](https://pawnio.eu/), avec les droits administrateur | Températures, tensions et puissance du processeur et de la carte mère |
| [smartmontools](https://www.smartmontools.org/), avec les droits administrateur | Plus de détails sur la santé des disques SATA |
| [OpenRGB](https://openrgb.org/) | Éclairage RGB |

## Vie privée

- Les mesures et l'historique restent sur votre PC. Il n'y a ni compte, ni publicité, ni statistiques d'utilisation.
- Les fonctions qui vont sur Internet sont désactivées par défaut : nouvelle version, adresse IP publique, test de
  débit, recherche de pilotes et de logiciels, test DNS, messages Discord et Telegram.
- L'accès depuis un téléphone ou un autre PC est lui aussi désactivé par défaut. Il reste sur le réseau local et
  demande un code.

## Limites connues

- Une information que le PC ne fournit pas est affichée « Non disponible », avec la raison.
- Les cartes graphiques NVIDIA sont les mieux prises en charge. AMD et Intel donnent moins de détails, et n'ont pas
  été essayées sur du vrai matériel.
- Le contrôle des ventilateurs n'a pas encore été essayé sur de vrais ventilateurs : surveillez les températures.
- Discord, Telegram et MQTT ont été testés avec des services simulés, pas avec les vrais.
- Fenêtre ouverte, l'application utilise plus de mémoire (250 à 330 Mo) que réduite près de l'horloge (35 à 60 Mo
  depuis la 2.0.4). Ces chiffres ont été mesurés sur un seul PC.
- Pendant la mise à jour d'un logiciel ou d'un pilote, l'affichage des Mo téléchargés a été testé avec des systèmes
  simulés. Si Windows ne donne pas cette mesure, la barre s'anime sans pourcentage.

## Licences

Les licences des composants tiers sont dans `LICENCES.txt`, installé à côté du programme. Ce dépôt ne contient
que les installeurs, pas le code de PC Monitor.
