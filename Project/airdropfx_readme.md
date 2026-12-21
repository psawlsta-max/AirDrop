# AirDropFX (`com.nyxvil.airdropfx`)

Tweak iOS 16.x (rootless, `iphoneos-arm64`) conçu pour déclencher un effet visuel inspiré d'un shader Metal AirDrop (lueur haute, onde/étirement et capture d'écran de référence) lors des interactions AirDrop ou via notification Darwin.

## Aperçu du paquet `.deb` fourni

Le contenu binaire collé correspond à une archive Debian standard (`ar`) :

- `debian-binary` : version du format de paquet (`2.0` en usage standard).
- `control.tar.gz` : métadonnées du paquet (`control`, scripts de maintenance éventuels).
- `data.tar.lzma` : charge utile compressée (environ `17951` octets), destinée à l'arborescence rootless `/var/jb/` (notamment `AirDropFX.dylib` et `AirDropFX.plist` dans `/var/jb/Library/MobileSubstrate/DynamicLibraries/`).

> Note : `data.tar.lzma` étant compressé, son contenu exact (symboles, ressources, permissions) doit être vérifié avec `dpkg -c` ou `ar -t` avant distribution.

## Prérequis

- **Appareil** : iPhone 8 (ou appareil `arm64`) sous iOS 16.x avec jailbreak rootless (ex. Dopamine).
- **Outils sur l'iPhone** : `dpkg`, `notifyutil` (optionnel pour les tests manuels), terminal (ex. NewTerm).
- **Environnement de build (si recompilation)** : Ubuntu / WSL2 avec **Theos** configuré pour `THEOS_PACKAGE_SCHEME=rootless` et SDK iOS `arm64`.

## Installation (Rootless)

1. Transférer le fichier `.deb` vers `/var/mobile/Documents/` sur l'iPhone.
2. Installer le paquet :

```bash
dpkg -i /var/mobile/Documents/com.nyxvil.airdropfx_*_iphoneos-arm64.deb
```

3. Réinitialiser le journal de test et relancer `SpringBoard` :

```bash
: > /var/mobile/airdropfx_event.txt && killall -9 SpringBoard
```

## Utilisation et tests

- **Déclenchement manuel** :

```bash
notifyutil -p com.airdropfx.trigger
```

- **Consultation des logs** :

```bash
cat /var/mobile/airdropfx_event.txt
```

- **Vérification des fichiers installés** :

```bash
dpkg -L com.nyxvil.airdropfx
ls -la /var/jb/Library/MobileSubstrate/DynamicLibraries/AirDropFX.*
```

## Filtres et processus ciblés (`AirDropFX.plist`)

Le filtre vise principalement `com.apple.springboard` (affichage de l'overlay et hooks UI) et `com.apple.sharingd` (détection côté démon de partage, selon disponibilité d'injection rootless).

## Dépannage rapide

- **Aucun log après installation** : vérifier que le respring a bien été effectué et que `AirDropFX.dylib` / `AirDropFX.plist` sont présents dans `/var/jb/Library/MobileSubstrate/DynamicLibraries/`.
- **Log présent mais rien à l'écran** : vérifier l'absence d'erreurs de compilation Metal (`MTLCreateSystemDefaultDevice`, pipeline, `nextDrawable`) et la compatibilité de la fenêtre/scène sur `SpringBoard`.
- **Désinstallation** :

```bash
dpkg -r com.nyxvil.airdropfx && killall -9 SpringBoard
```