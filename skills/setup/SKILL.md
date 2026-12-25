---
name: acrho-setup
description: Configurer la clé API ACRHO (demander la clé, la générer, la stocker de façon sécure) pour le plugin Codex.
---

# Configuration de la clé API ACRHO

Demande à l'utilisateur s'il a déjà configuré sa clé API ACRHO. Si ce n'est pas le cas (ou si un outil `my_*` renvoie une erreur d'authentification 401/403), guide-le pour obtenir et fournir la clé. Ne demande jamais à l'utilisateur de coller la clé dans la conversation si tu peux la faire fournir via l'environnement ou `~/.codex/config.toml`.

## Obtenir la clé
1. Connecte-toi à https://acrho.run → **Paramètres de ton compte** → **« Assistant MCP »**.
2. Le compte doit être lié et confirmé à un coureur ; sinon, linke-le d'abord (sinon les outils `my_*` restent désactivés).
3. Clique sur **« Générer une clé API »** (nom de clé facultatif). Si une clé active existe, confirme la rotation : l'ancienne est révoquée.
4. La clé s'affiche **une seule fois** : copie-la immédiatement, elle ne peut plus être revue.

## La fournir de façon sécurisée
Préfère l'une de ces méthodes (ne pas faire coller la clé dans la conversation) :
- Variable d'environnement `ACRHO_API_KEY` du processus qui lance Codex, puis redémarre Codex ; ou
- Dans `~/.codex/config.toml` :
  ```toml
  [mcp_servers.acrho_run]
  url = "https://acrho.run/mcp"

  [mcp_servers.acrho_run.env_http_headers]
  X-API-KEY = "ACRHO_API_KEY"
  ```
  puis définis `ACRHO_API_KEY` dans l'environnement et redémarre Codex.
- Ne commite jamais la clé et ne l'ajoute pas au dépôt.

## Vérification
Une fois la clé fournie, relance une demande personnelle (ex. « affiche mon classement »). Si ça échoue encore, vérifie que le nom d'environnement (`ACRHO_API_KEY`) et l'en-tête (`X-API-KEY`) correspondent et redémarre Codex. Le manifeste déclare l'en-tête `X-API-KEY` mais ne contient jamais la clé elle-même.