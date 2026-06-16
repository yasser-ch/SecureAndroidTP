# 🔐 SecureAndroidTP

Application Android développée dans le cadre d'un TP de sécurité mobile. Elle illustre les bonnes pratiques de sécurité Android en Java : détection de compromission système, stockage chiffré, journalisation d'événements et validation des entrées.

---

## ✨ Fonctionnalités

- **Vérification d'intégrité système** — détection du bootloader déverrouillé, du root et du mode développeur
- **Stockage chiffré** — persistance des données sensibles via `EncryptedSharedPreferences` (AES-256-GCM) et Android Keystore
- **Journalisation sécurisée** — horodatage des événements de sécurité dans le stockage privé de l'application
- **Validation des entrées** — regex email/mot de passe + assainissement contre les injections XSS
- **Authentification sécurisée** — login avec anti-brute-force (compteur de tentatives + délai croissant)

---

## 🗂️ Structure

```
app/src/main/java/com/example/secureandroidtp/
├── MainActivity.java
├── LoginActivity.java
└── security/
    ├── SecurityChecker.java       # Vérifications bootloader / root / dev mode
    ├── SecureStorageManager.java  # Wrapper EncryptedSharedPreferences
    ├── SecureLogger.java          # Journalisation horodatée
    └── InputValidator.java        # Validation et sanitisation des entrées
```

---

## 🛠️ Stack

| Outil | Rôle |
|---|---|
| Java | Langage principal |
| Android API 24+ | SDK minimum (Android 7.0) |
| `androidx.security:security-crypto` | `EncryptedSharedPreferences` |
| Android Keystore | Stockage matériel des clés |

---

## 🚀 Lancer le projet

```bash
git clone https://github.com/yasser-ch/SecureAndroidTP.git
```

Ouvrir dans Android Studio → **Run** sur un émulateur ou appareil physique (API 24+).

> ⚠️ Sur un émulateur, les vérifications bootloader et root retourneront des résultats attendus différents d'un appareil physique.

---

## 📚 Contexte

TP réalisé dans le cadre du cursus **Génie Cyberdéfense & Télécommunications Embarquées** à l'ENSA Marrakech.  
Concepts abordés : modélisation des menaces STRIDE, défense en profondeur, Android Keystore, AES-256-GCM.
