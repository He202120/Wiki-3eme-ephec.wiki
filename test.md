# Écran LCD 1602F avec Interface I2C

## 📌 Fonction  
Le module **LCD 1602F** est un afficheur **alphanumérique** pouvant afficher **2 lignes de 16 caractères** ou **2 lignes de 20 caractères** selon le modèle.  
L'utilisation de l'interface **I2C** réduit le nombre de connexions nécessaires, facilitant son intégration avec des microcontrôleurs comme le **Raspberry Pi Pico**.

---

## 🔌 Connexions  
Le module est équipé de **4 broches** :  

| Broche | Description |
|--------|------------|
| **GND** | Masse, connectée au GND du Raspberry Pi Pico et de l'alimentation externe |
| **VCC** | Alimentation entre **4.5V et 6V** (**Ne pas utiliser le 3.3V du Pico**) |
| **SDA** | Ligne de données I2C |
| **SCL** | Ligne d'horloge I2C |

**📌 Remarque :**  
- L'afficheur **ne doit pas être alimenté directement par le Pico**. Utilisez une source **5V externe** pour un affichage optimal.  
- **Le Raspberry Pi Pico fonctionne en 3.3V**, mais l'I2C est généralement tolérant au 5V. Vérifiez la compatibilité si nécessaire.  

---

## 🛠 Réglages supplémentaires  
- Le **potentiomètre bleu** situé sur le module **I2C** permet d'ajuster **le contraste de l'affichage**.  
- L'adresse **I2C** par défaut est généralement `0x27`, mais peut être `0x3F` selon le fabricant.  
  **Vérifiez avec la commande Python suivante :**  
  ```python
  import machine
  i2c = machine.I2C(0, sda=machine.Pin(0), scl=machine.Pin(1), freq=400000)
  print(i2c.scan())  # Affiche l'adresse I2C détectée
