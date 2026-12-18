# PC Monitor

Surveillance du matériel et du logiciel en temps réel pour Windows 10 et 11 : processeur, carte graphique,
températures, mémoire, disques, réseau, santé du PC, nettoyage, jeux et éclairage RGB.

## Télécharger

**[Dernière version](https://github.com/Meyodb/pc-monitor-releases/releases/latest)** : prenez le fichier
`PCMonitor-Setup-X.Y.Z.exe`.

- Windows 10 (1809 ou plus récent) ou Windows 11, en 64 bits.
- Installation pour vous seul, sans droits administrateur, ou pour tous les comptes du PC.
- Une mise à jour s'installe par-dessus l'ancienne version et garde vos réglages. Fermez PC Monitor avant.

## Avertissement de Windows

Le programme n'est pas signé. Au premier lancement, Windows peut afficher « Windows a protégé votre
ordinateur » : cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ».

Pour vérifier le fichier téléchargé, comparez son empreinte avec celle de la page de la version :

```powershell
Get-FileHash .\PCMonitor-Setup-2.0.2.exe
```

## Vie privée

Les mesures restent sur votre PC. Les fonctions qui vont sur Internet, dont la recherche d'une nouvelle
version, sont désactivées par défaut.

## Licences

Les composants tiers et leurs licences sont listés dans `LICENCES.txt`, installé à côté du programme. Ce dépôt
ne contient que les installeurs, pas le code de PC Monitor.
