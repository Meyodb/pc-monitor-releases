# PC Monitor

Votre PC en temps réel : températures, performances, santé, nettoyage et jeux, dans une seule application pour
Windows 10 et 11.

### [⬇ Télécharger la dernière version](https://github.com/Meyodb/pc-monitor-releases/releases/latest)

![Tableau de bord de PC Monitor : processeur, carte graphique, températures, mémoire, réseau et stockage](images/tableau-de-bord.png)

## Ce que fait l'application

- **Surveiller** : processeur, carte graphique, mémoire, disques, réseau, températures et consommation, avec un
  historique et des alertes.
- **Vérifier la santé du PC** : un score sur 100 détaillé, l'état des disques, la sécurité, les pilotes et les
  plantages de Windows.
- **Nettoyer** : fichiers temporaires, doublons, gros fichiers et restes de logiciels. Chaque action montre un
  aperçu et demande votre accord.
- **Jouer** : images par seconde, overlay en jeu et bilan de chaque partie.
- **Personnaliser** : widgets de bureau, éclairage RGB avec OpenRGB, plusieurs tableaux de bord.

| Santé du PC | Jeux |
|---|---|
| ![Page Santé : score sur 100 et recommandations](images/sante.png) | ![Page Jeux : images par seconde et réglages de l'overlay](images/jeux.png) |

*Captures prises en mode démo : les valeurs sont fictives.*

## Installer

1. Téléchargez `PCMonitor-Setup-X.Y.Z.exe` depuis la [dernière version](https://github.com/Meyodb/pc-monitor-releases/releases/latest).
2. Lancez-le. Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur « Informations
   complémentaires », puis sur « Exécuter quand même » : le programme n'est pas signé.
3. Choisissez « pour moi » (sans droits administrateur) ou « pour tous les utilisateurs ».

**Mettre à jour** : fermez PC Monitor et lancez le nouvel installeur. Vos réglages sont gardés.

**Configuration** : Windows 10 (1809 ou plus récent) ou Windows 11, en 64 bits.

<details>
<summary>Vérifier le fichier téléchargé</summary>

Dans PowerShell, comparez cette empreinte avec celle écrite sur la page de la version :

```powershell
Get-FileHash .\PCMonitor-Setup-*.exe
```

</details>

## Vie privée

Les mesures restent sur votre PC. Les fonctions qui vont sur Internet, dont la recherche d'une nouvelle version,
sont désactivées par défaut.

## Licences

Les licences des composants tiers sont dans `LICENCES.txt`, installé à côté du programme. Ce dépôt ne contient
que les installeurs, pas le code de PC Monitor.
