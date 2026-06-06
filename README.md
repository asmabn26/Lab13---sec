# LAB 13 — Bypass de la Détection Root Android avec Objection

## 1. Contexte du lab

Ce lab a été réalisé dans le cadre du cours **Sécurité des applications mobiles**.
L’objectif était de comprendre comment une application Android peut détecter un environnement rooté, puis comment cette détection peut être contournée dynamiquement avec **Objection** et **Frida**.

Pour ce travail, j’ai utilisé l’application pédagogique **RootBeer Sample**, dont le package Android est :

```text
com.scottyab.rootbeer.sample
```

Le lab a été réalisé dans un environnement local de test, sur un émulateur Android contrôlé.
L’objectif n’est pas d’attaquer une application réelle, mais de comprendre les limites des mécanismes de root detection côté client.

---

## 2. Objectifs réalisés

Pendant ce lab, j’ai réalisé les étapes suivantes :

* Vérification de l’environnement ADB, Python, pip, Frida et Objection.
* Connexion à un appareil Android via ADB.
* Vérification de la présence de l’application RootBeer Sample.
* Lancement de l’application cible.
* Démarrage de `frida-server` sur l’appareil Android.
* Attachement d’Objection à l’application cible.
* Exécution de la commande `android root disable`.
* Comparaison de l’état de l’application avant et après le bypass.
* Réalisation d’un bonus avec `frida-trace` pour observer des appels natifs liés aux fichiers système.

---

## 3. Environnement de travail

| Élément                  | Valeur utilisée                     |
| ------------------------ | ----------------------------------- |
| Système hôte             | Windows                             |
| Dossier du lab           | `C:\LAB13---RootBypass---Objection` |
| Appareil Android         | Émulateur Android                   |
| Version Android observée | Android 11                          |
| Application cible        | RootBeer Sample                     |
| Package cible            | `com.scottyab.rootbeer.sample`      |
| ADB                      | Android Debug Bridge                |
| Frida                    | `17.11.0`                           |
| Objection                | `1.12.5`                            |
| Python                   | Python 3.12                         |
| pip                      | `25.1.2`                            |

---

## 4. Structure du dossier

Pour organiser le rendu, j’ai utilisé la structure suivante :

```text
LAB13---RootBypass---Objection/
│
├── images/
│   ├── 00.png
│   ├── 01.png
│   ├── 02.png
│   ├── 03.png
│   ├── 04.png
│   ├── 05.png
│   ├── 06.png
│   ├── 07.png
│   ├── 08.png
│   ├── 09.png
│   ├── 10.png
│   ├── 11.png
│   ├── rooted.png
│   └── not_rooted_after.png
│
├
│
├── __handlers__/
│   └── libc.so/
│       ├── access.js
│       ├── fopen.js
│       ├── open.js
│       ├── openat64.js
│       ├── stat.js
│       └── ...
│
└── README.md
```

Le dossier `images` contient les captures utilisées dans le rapport.
Le dossier `__handlers__` a été généré automatiquement par `frida-trace`.

---

## 5. Vérification des outils

J’ai d’abord vérifié que les outils nécessaires étaient disponibles sur ma machine.

### Vérification de ADB

Commande utilisée :

```powershell
$ADB version
```

Résultat observé :

```text
Android Debug Bridge version 1.0.41
Version 35.0.2
```

Capture :

![Version ADB](images/00.png)

---

### Vérification de Frida

Commande utilisée :

```powershell
frida --version
```

Résultat observé :

```text
17.11.0
```

Capture :

![Version Frida](images/01.png)

---

### Vérification de pip

Commande utilisée :

```powershell
pip --version
```

Résultat observé :

```text
pip 25.1.2
Python 3.12
```

Capture :

![Version pip](images/02.png)

---

### Vérification de Objection

La commande `objection --version` n’était pas supportée par ma version.
J’ai donc utilisé la commande suivante :

```powershell
python -m pip show objection
```

Résultat observé :

```text
Name: objection
Version: 1.12.5
Summary: Instrumented Mobile Pentest Framework
```

Capture :

![Objection installé](images/03.png)

Cette étape confirme que l’outil Objection est bien installé sur ma machine.

---

## 6. Vérification de l’application cible

Avant de lancer le bypass, j’ai vérifié que l’application RootBeer Sample était bien installée sur l’appareil Android.

Commande utilisée :

```powershell
$ADB shell pm list packages | findstr rootbeer
```

Résultat obtenu :

```text
package:com.scottyab.rootbeer.sample
```

Capture :

![Package RootBeer](images/04.png)

Cette étape confirme que le package cible est correctement installé.

---

## 7. Lancement de l’application RootBeer Sample

J’ai ensuite lancé l’application avec la commande `monkey`.

Commande utilisée :

```powershell
$ADB shell monkey -p com.scottyab.rootbeer.sample 1
```

Résultat obtenu :

```text
Events injected: 1
```

Capture :

![Lancement de RootBeer](images/05.png)

L’application s’est ouverte correctement sur l’émulateur.

---

## 8. État initial : root détecté

Avant d’utiliser Objection, j’ai lancé le test dans l’application RootBeer Sample.

Résultat observé : l’application détecte que l’environnement est rooté.
Le message affiché dans l’application est :

```text
ROOTED
```

Capture :

![Root détecté avant bypass](images/rooted.png)

Cette capture représente l’état initial du lab.
Elle est importante car elle prouve que la détection root fonctionne avant l’instrumentation.

---

## 9. Démarrage de frida-server

Pour permettre à Frida et Objection de communiquer avec l’application Android, j’ai démarré `frida-server` sur l’appareil.

Commandes utilisées :

```powershell
$ADB root
$ADB shell "/data/local/tmp/frida-server -l 0.0.0.0 &"
```

Résultat observé :

```text
adbd is already running as root
```

Capture :

![Démarrage frida-server](images/06.png)

Cette étape montre que le serveur Frida est lancé côté Android.

---

## 10. Lancement d’Objection

Après avoir démarré `frida-server`, j’ai lancé Objection sur l’application RootBeer Sample.

Commande utilisée :

```powershell
objection -n com.scottyab.rootbeer.sample start
```

Résultat obtenu :

```text
com.scottyab.rootbeer.sample (run) on (Android: 11) [usb] #
```

Capture :

![Session Objection ouverte](images/07.png)

Cette console interactive confirme qu’Objection est attaché au processus de l’application cible.

---

## 11. Bypass de la détection root avec Objection

Dans la console Objection, j’ai exécuté la commande suivante :

```text
android root disable
```

Cette commande installe des hooks dynamiques via Frida pour neutraliser plusieurs vérifications root côté Java.

Capture :

![Commande android root disable](images/08.png)

Dans mon cas, Objection a bien enregistré le job de bypass :

```text
Registering job
Name: root-detection-disable
```

Cela signifie que le module de bypass de détection root est actif pendant l’exécution de l’application.

---

## 12. Exploration des méthodes liées au root

J’ai ensuite testé quelques commandes d’exploration Objection pour rechercher des classes et méthodes liées au root.

Commandes utilisées :

```text
android hooking search classes RootBeer
android hooking search methods isRooted
android hooking search methods check
android hooking search methods isRoot
android hooking search methods root
```

Capture :

![Exploration Objection](images/09.png)

Les résultats retournés étaient très nombreux et contenaient surtout des méthodes Android génériques comme :

```text
android.inputmethodservice.ExtractEditText
android.inputmethodservice.InputMethodService
```

Cette étape m’a permis de comprendre que la recherche automatique n’identifie pas toujours directement les méthodes intéressantes de l’application.
J’ai donc gardé cette partie comme une phase d’exploration, mais la preuve principale du lab reste la commande :

```text
android root disable
```

suivie de la comparaison avant/après dans l’application.

---

## 13. État après bypass : root non détecté

Après l’exécution de `android root disable`, j’ai relancé le test dans l’application RootBeer Sample.

Résultat observé : l’application ne détecte plus le root de la même manière.
Le message affiché devient :

```text
NOT ROOTED
```

Capture :

![Après bypass RootBeer](images/not_rooted_after.png)

La comparaison entre `rooted.png` et `not_rooted_after.png` montre que le comportement de l’application a été modifié au runtime grâce à Objection.

---

## 14. Comparaison avant / après

| Étape                        | Résultat                                          |
| ---------------------------- | ------------------------------------------------- |
| Avant Objection              | Root détecté par l’application                    |
| Après `android root disable` | Root non détecté                                  |
| Méthode utilisée             | Instrumentation dynamique avec Objection et Frida |
| Modification de l’APK        | Aucune modification statique de l’APK             |
| Type de bypass               | Runtime bypass                                    |

Cette comparaison montre que la protection de type root detection côté client peut être contournée si elle repose uniquement sur des vérifications exécutées dans l’application.

---

## 15. Bonus : trace native avec frida-trace

Pour compléter le lab, j’ai essayé d’observer les appels natifs liés aux accès fichiers.
Ces appels peuvent être utilisés par certaines applications pour vérifier la présence de fichiers comme `su`, `busybox`, ou d’autres éléments liés au root.

Au début, j’ai vérifié que le processus de RootBeer était bien visible avec Frida :

```powershell
frida-ps -Uai | findstr rootbeer
```

Résultat observé :

```text
16021  RootBeer Sample  com.scottyab.rootbeer.sample
```

Ensuite, j’ai utilisé le PID du processus pour lancer `frida-trace`.

Commande utilisée :

```powershell
frida-trace -U -p 16021 -i "open*" -i access -i stat -i fopen
```

Capture :

![frida-trace par PID](images/10.png)

Cette commande a permis de générer automatiquement des handlers JavaScript pour les fonctions natives suivies.

---

## 16. Génération du dossier `__handlers__`

Après l’exécution de `frida-trace`, un dossier `__handlers__` a été généré automatiquement.

Dans mon cas, le dossier contient plusieurs fichiers liés à `libc.so`, par exemple :

```text
access.js
fopen.js
open.js
open_memstream.js
open_wmemstream.js
openat64.js
opendir.js
openlog.js
openpty.js
stat.js
```

Ces fichiers correspondent aux fonctions natives interceptées par `frida-trace`.

Capture :

![Interface frida-trace](images/11.png)

Cette étape montre que `frida-trace` a bien préparé des points de hook pour observer des appels natifs liés aux accès fichiers.

---

## 17. Analyse technique personnelle

Dans ce lab, la détection root de l’application RootBeer Sample repose sur plusieurs types de vérifications.
Certaines vérifications sont liées à la présence de fichiers ou binaires suspects, comme :

```text
/system/bin/su
/system/xbin/su
busybox
magisk
Superuser.apk
```

D’autres vérifications peuvent utiliser des propriétés système ou des commandes exécutées au runtime.

L’intérêt d’Objection est qu’il permet de modifier le comportement de l’application sans recompiler l’APK.
Le bypass se fait directement pendant l’exécution grâce à Frida.

Dans mon test, le résultat avant/après montre clairement que la détection a été neutralisée :

```text
Avant : ROOTED
Après : NOT ROOTED
```

Cela prouve que les contrôles côté client ne sont pas suffisants s’ils ne sont pas complétés par une stratégie plus robuste.

---

## 18. Problèmes rencontrés et solutions

### Problème 1 : commande Objection version

La commande suivante ne fonctionnait pas dans ma version :

```powershell
objection --version
```

Message obtenu :

```text
Error: No such option '--version'
```

Solution utilisée :

```powershell
python -m pip show objection
```

Cette commande m’a permis de récupérer correctement la version installée.

---

### Problème 2 : ADB non reconnu

À un moment, la commande `adb` n’était pas reconnue directement dans PowerShell.
J’ai donc utilisé une variable contenant le chemin complet vers `adb.exe`.

Commande utilisée :

```powershell
$ADB="$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
```

Puis les commandes ADB ont été exécutées sous la forme :

```powershell
& $ADB devices
& $ADB shell monkey -p com.scottyab.rootbeer.sample 1
```

---

### Problème 3 : frida-trace avec le nom du package

La commande suivante n’a pas fonctionné :

```powershell
frida-trace -U -n com.scottyab.rootbeer.sample -i "open*" -i access -i stat -i fopen
```

Erreur obtenue :

```text
Failed to spawn: unable to find process with name 'com.scottyab.rootbeer.sample'
```

Solution utilisée : récupérer le PID avec `frida-ps`, puis attacher `frida-trace` directement au PID :

```powershell
frida-ps -Uai | findstr rootbeer
frida-trace -U -p 16021 -i "open*" -i access -i stat -i fopen
```

Cette méthode a fonctionné et a généré le dossier `__handlers__`.

---

## 19. Ce que j’ai appris

Ce lab m’a permis de comprendre plusieurs points importants :

* Objection permet d’interagir dynamiquement avec une application Android.
* Frida est la base technique utilisée par Objection pour injecter des hooks.
* Une détection root côté client peut être contournée si elle repose uniquement sur des vérifications Java.
* Les applications qui utilisent aussi des vérifications natives nécessitent une analyse plus avancée.
* `frida-trace` permet d’observer les appels natifs et de générer automatiquement des scripts de hook.
* L’analyse avant/après est essentielle pour prouver l’efficacité d’un bypass.

---

## 20. Conclusion

J’ai réussi à réaliser le bypass de la détection root de l’application RootBeer Sample avec Objection.

Les preuves principales sont :

* l’installation des outils nécessaires ;
* la présence du package `com.scottyab.rootbeer.sample` ;
* le lancement de `frida-server` ;
* l’attachement d’Objection à l’application ;
* l’exécution de `android root disable` ;
* la capture avant bypass montrant `ROOTED` ;
* la capture après bypass montrant `NOT ROOTED` ;
* la génération du dossier `__handlers__` avec `frida-trace`.

Ce lab montre que la root detection Android est utile pour augmenter le niveau de sécurité d’une application, mais qu’elle ne doit pas être considérée comme une protection absolue.
Une application mobile sensible doit combiner plusieurs mécanismes de défense : vérifications côté client, contrôles côté serveur, durcissement du code, détection d’instrumentation et journalisation des comportements suspects.

---

## 21. Captures utilisées

| Nom de la capture             | Description                             |
| ----------------------------- | --------------------------------------- |
| `images/00.png`               | Version ADB                             |
| `images/01.png`               | Version Frida                           |
| `images/02.png`               | Version pip                             |
| `images/03.png`               | Version Objection avec `pip show`       |
| `images/04.png`               | Vérification du package RootBeer        |
| `images/05.png`               | Lancement de l’application avec monkey  |
| `images/06.png`               | Démarrage de `frida-server`             |
| `images/07.png`               | Session Objection ouverte               |
| `images/08.png`               | Exécution de `android root disable`     |
| `images/09.png`               | Exploration des méthodes avec Objection |
| `images/10.png`               | Lancement de `frida-trace` par PID      |
| `images/11.png`               | Interface / trace générée par Frida     |
| `images/rooted.png`           | État avant bypass : root détecté        |
| `images/not_rooted_after.png` | État après bypass : root non détecté    |
