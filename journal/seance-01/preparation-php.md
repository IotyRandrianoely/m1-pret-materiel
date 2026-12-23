# Préparation de la séance 2 : installation de PHP

| | |
|---|---|
| **Numéro ETU** | ETU003192 |
| **Système** (Windows, macOS, Linux et version) | Windows |
| **Méthode d'installation** | php deja installe |
| **Durée de l'installation** | 0 min|

## Résultats des tests

**Test 1, `php -v` :**

PS C:\Users\CE-PE> php -v
PHP 8.4.6 (cli) (built: Apr  9 2025 09:45:15) (ZTS Visual C++ 2022 x64)
Copyright (c) The PHP Group
Zend Engine v4.4.6, Copyright (c) Zend Technologies
    with Zend OPcache v8.4.6, Copyright (c), by Zend Technologies
PS C:\Users\CE-PE>


**Test 2, extensions :**

PS C:\Users\CE-PE> php -m | Select-String -Pattern "sqlite3|pdo_sqlite|openssl"

openssl
pdo_sqlite
sqlite3

**Test 3, `php test.php` :**

D:\M1\seance 1 - harmonisation de competence\testphp>php test.php
PHP 8.4.6 fonctionne
SQLite OK : Aina


**Test 4, serveur intégré** (fonctionne : oui ou non) :

oui


## Difficultés rencontrées

| Message d'erreur exact | Cause trouvée | Solution appliquée |
|---|---|---|
| | | |

## Usage de l'IA (si utilisée)

Prompt envoyé, réponse retenue, vérification effectuée :
