# DIY-Rubber-Ducky-HID-Injection-Tool-RP2040-

📝 Présentation du projet

Ce projet consiste en la création d'une Rubber Ducky personnalisée à partir d'un microcontrôleur RP2040 au format clef USB. Cet outil simule un clavier (périphérique HID) pour injecter des séquences de touches programmées à une vitesse dépassant les capacités humaines.

L'objectif était de comprendre les vecteurs d'attaque par périphériques de confiance et de mettre en œuvre un environnement de script via CircuitPython.

🛠️ Spécifications Techniques
Hardware : Clef USB RP2040 (Format "Stick" compact).

Firmware : CircuitPython (Choisi pour sa flexibilité et sa facilité de modification "on-the-fly").

Langage : Python 3.

Bibliothèque Clé : adafruit_hid (Émulation de clavier USB).

⚙️ Implémentation et Fonctionnement
Le fonctionnement repose sur l'exploitation de la confiance accordée par les systèmes d'exploitation (Windows, macOS, Linux) aux périphériques HID.

Bootloader : Flashage du firmware UF2 pour transformer le RP2040 en unité de stockage reconnue nativement.

Scripting : Développement du script code.py utilisant la bibliothèque HID pour mapper les codes de touches (Keycodes).

Payload : Automatisation de l'ouverture d'un terminal et de l'exécution de commandes (ex: Hello World ou scripts de diagnostic).

💻 Extrait du Code (Logique HID)
Le script utilise une abstraction de clavier pour communiquer avec l'hôte :

Python
import usb_hid
from adafruit_hid.keyboard import Keyboard
from adafruit_hid.keyboard_layout_us import KeyboardLayoutUS

# Initialisation du périphérique
kbd = Keyboard(usb_hid.devices)
layout = KeyboardLayoutUS(kbd)

# Injection de la charge utile (Payload)
layout.write("Hello, World!")
🧠 Défis et Apprentissages
Gestion des Layouts Clavier : Adaptation du script pour gérer les différences entre les claviers QWERTY (standard CircuitPython) et AZERTY (systèmes cibles français).

Vitesse d'exécution : Mise en place de délais (time.sleep) stratégiques pour laisser le temps au système hôte de charger les pilotes avant l'injection du payload.

Sécurité Physique : Réflexion sur le vecteur d'attaque "BadUSB" et l'importance de la sensibilisation au branchement de périphériques inconnus.

🚀 Compétences démontrées
Programmation Microcontrôleurs : Utilisation de l'écosystème RP2040 et CircuitPython.

Cybersécurité : Compréhension des attaques par injection de frappes et des vulnérabilités HID.

Hardware Tinkering : Manipulation de composants électroniques compacts et adaptation de firmware.

⚠️ Avertissement Éthique
Ce projet a été réalisé dans un cadre strictement éducatif et pour des tests de pénétration autorisés. L'utilisation de cet outil sur un système sans consentement explicite est illégale.
