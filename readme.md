# detection-monnaie
💰 Détection de Monnaies Tunisiennes avec YOLOv8
🧠 Description du projet

Ce projet a pour objectif de détecter automatiquement les pièces et billets tunisiens à l’aide du modèle YOLOv8 (You Only Look Once).
La détection s’effectue en temps réel via une webcam, et le modèle a été entraîné sur un dataset personnalisé contenant plusieurs classes de monnaies tunisiennes.

🟢 Projet réalisé par Salma Romdhani, étudiante en Mastère en ingénierie des système libre à ISI El Manar, Tunisie 📍 .   


⚙️ Fonctionnalités

Détection en temps réel à partir de la webcam.

Reconnaissance de 12 classes de monnaies tunisiennes (pièces et billets).

Visualisation directe du résultat avec OpenCV.

Modèle YOLOv8 personnalisé entraîné localement (train9).

Scripts d’aide pour :

l’organisation du dataset (split_dataset.py),

l’augmentation d’images (augment_images.py).


🧩 Structure du projet

```bash
detection-monnaie/
│
├── detection.py              # Script principal (détection en temps réel)
├── split_dataset.py          # Organisation des images (train/val)
├── augment_images.py         # Augmentation d’images avec Keras
├── requirements.txt          # Liste des dépendances Python
├── README.md                 # Documentation du projet
│
├── runs/
│   └── detect/
│       └── train/
│           └── weights/
│               └── best.pt   # Modèle YOLOv8 entraîné
│
└── dataset/
    ├── images/
    ├── labels/
    ├── train/
    │   ├── images/
    │   └── labels/
    └── val/
        ├── images/
        └── labels/
```

🧠 Classes détectées
Classe	
10 millimes	
20 millimes	
50 millimes	
100 millimes	
200 millimes	
500 millimes	
1 dinar	
2 dinars	
5 dinars	
10 dinars	
20 dinars	
50 dinars	


📦 Installation
🔹 Prérequis

Python 3.8 ou plus récent
Une webcam fonctionnelle
(Optionnel) GPU compatible CUDA pour accélérer la détection

🔹 Installation des dépendances
pip install -r requirements.txt

🔹 Contenu du fichier requirements.txt
ultralytics
opencv-python
torch
numpy
tensorflow


🚀 Exécution
🧾 1. Lancer la détection en temps réel
python detection.py

Appuyez sur q pour quitter la fenêtre vidéo.

🧠 Détails du modèle entraîné

Modèle : YOLOv8n (Nano)

Dataset : Monnaies tunisiennes (12 classes)

Split : 80% entraînement / 20% validation

Résultats :

mAP50 =  0.913
mAP50-95 = 0.848
Précision (P) = 0.918
Rappel (R) =  0.857 

🖼️ Exemple de résultat

Voici des exemples de détection avec la webcam :
![alt text](image.png)
![alt text](image-1.png)

📁 Dataset

Le dataset complet n’est pas inclus sur GitHub pour des raisons de taille.
Cependant, vous pouvez recréer la même structure à partir de vos propres images 

Un fichier data.yaml décrit la configuration :

train: dataset/images/train
val: dataset/images/val
nc: 12
names: ['10 millimes', '20 millimes', '50 millimes', '100 millimes', '200 millimes',
        '500 millimes', '1 dinar', '2 dinars', '5 dinars', '10 dinars', '20 dinars', '50 dinars']

🧩 Scripts inclus
🔸 split_dataset.py

Organise automatiquement ton dataset en train et val (80/20).

🔸 augment_images.py

Augmente les images d’un dossier pour enrichir ton dataset (rotation, zoom, flip, etc.).


🏁 Licence

Ce projet est distribué sous la licence MIT — vous êtes libre de le réutiliser à des fins éducatives ou personnelles.
