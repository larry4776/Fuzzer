# — Module de Fuzzing Réseau

Ce script développé en **Python** fait partie du framework de sécurité **Fuzzing**. Il automatise l'envoi de requêtes pour tester la robustesse des services réseaux (port 80) face à des charges volumétriques ou des attaques par dictionnaire.


### Scénario 1 : Fuzzing Volumétrique (Mode Rafale TCP)
Le protocole TCP gère le flux sans perte de données grâce à la fragmentation automatique de la pile réseau.

- **Mon Script Python:**
<img width="723" height="216" alt="script_rafale_tcp_serveur png" src="https://github.com/user-attachments/assets/fc225cd3-a77b-4e67-8c4c-7554ed96f2cb" />

 [Script - Rafale TCP]

- **Le Serveur HTTP:**
  <img width="1156" height="493" alt="rafale_tcp_serveur png" src="https://github.com/user-attachments/assets/e6c830f3-15dc-4e62-9768-3624e0c194bc" />
[Serveur - Rafale TCP]

---

### Scénario 2 : Fuzzing  (Mode Rafale UDP)
En UDP, la charge maximale d'un datagramme est limitée à 65 535 octets. L'envoi de 600 000 octets sature immédiatement le socket.

- **Mon Script Python :**
  <img width="718" height="202" alt="rafale_udp_script png" src="https://github.com/user-attachments/assets/41e75ae2-8bc7-48f7-95a2-85aeb488e296" />

  [Script - Surcharge UDP]

- **L'Écouteur UDP :**
  <img width="1147" height="494" alt="rafale_udp_serveur png (2)" src="https://github.com/user-attachments/assets/00781712-f8f6-41ea-be22-27c7bede8b60" />

  [Serveur - Surcharge UDP]

---

### Scénario 3 : Attaque par Dictionnaire (Wordlist TCP)
Lecture séquentielle du fichier `wordlist.txt` avec reconnexion automatique pour chaque mot de passe testé.

- **Mon Script Python :**
  <img width="685" height="309" alt="wordlist_tcp_script png" src="https://github.com/user-attachments/assets/e7d6b293-c555-4e88-b567-0396273a58a4" />

  [Script - Wordlist TCP]
  
**Le Serveur HTTP :**
  <img width="607" height="349" alt="wordlist_tcp_serveur png" src="https://github.com/user-attachments/assets/bb1a2ef3-4b61-43d4-99a3-b386c741e3af" />

  [Serveur - Wordlist TCP]

---

### Scénario 4 : Attaque par Dictionnaire (Wordlist UDP)
Résolution du problème de verrouillage de Netcat grâce à l'utilisation de `socat` avec l'option `fork` pour traiter toute la liste.

- **Mon Script Python :**
  <img width="691" height="293" alt="wordlist_udp_script png" src="https://github.com/user-attachments/assets/a55e9a36-a961-4635-9556-b07a864d2f8a" />

  [Script - Wordlist UDP]

- **L'Écouteur Socat :**
  <img width="816" height="475" alt="wordlist_udp_socat png" src="https://github.com/user-attachments/assets/68875225-8f2d-44c0-8356-6a172fe7a3ec" />

  [Serveur - Socat UDP]

---

##  Compétences Appliquées
- **Programmation Réseau (Python) :** Manipulation des sockets bruts (SOCK_STREAM et SOCK_DGRAM).
- **Logique Algorithmique :** Automatisation de boucles, lecture et nettoyage de fichiers externes.
- **Analyse des Protocoles :** Validation pratique des comportements des couches TCP et UDP.
