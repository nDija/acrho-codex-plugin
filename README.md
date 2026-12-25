# ACRHO pour Codex

Plugin de consultation des courses, classements et résultats ACRHO. Le serveur distant est disponible à https://acrho.run/mcp.

## Installation depuis GitHub

Avec une version récente de Codex CLI, ajouter le catalogue puis installer le plugin.

```powershell
codex plugin marketplace add nDija/acrho-codex-plugin
codex plugin add acrho@acrho-plugins
codex plugin list
```

Le catalogue `acrho-plugins` récupère le plugin depuis le dépôt GitHub public, branche `main`. Redémarrer Codex ou ouvrir une nouvelle conversation après installation.

Il s’agit d’un catalogue GitHub installable par toute personne ayant accès au dépôt. Une inscription au répertoire public de plugins OpenAI nécessite une soumission distincte. Les soumissions publiques de serveurs MCP distants n’acceptent pas les clés API fixes.

## Authentification

Le manifeste déclare une clé API transmise dans l’en-tête `X-API-KEY`. Les outils personnels nécessitent une clé ACRHO valide. Ne jamais ajouter la clé au dépôt ou la communiquer dans une conversation. Le plugin inclut une compétence d'installation (`onboardingSkill`) qui demande la clé au premier lancement et guide sa configuration sécure (variable `ACRHO_API_KEY` ou `env_http_headers` dans `~/.codex/config.toml`).

Si la version de Codex ne propose pas de saisie de clé pour un serveur intégré au plugin, configurer le serveur MCP directement dans le fichier utilisateur `~/.codex/config.toml` avec une variable d’environnement.

```toml
[mcp_servers.acrho_run]
url = "https://acrho.run/mcp"

[mcp_servers.acrho_run.env_http_headers]
X-API-KEY = "ACRHO_API_KEY"
```

Définir `ACRHO_API_KEY` dans l’environnement du processus qui lance Codex, puis redémarrer Codex. Si un serveur ACRHO est déjà configuré, le réutiliser et éviter de connecter deux fois le même serveur. Le serveur intégré au plugin peut être désactivé dans les paramètres du plugin si nécessaire.

### Obtenir une clé API
1. Connecte-toi à https://acrho.run puis ouvre **Paramètres de ton compte** → section **« Assistant MCP »**.
2. La clé n'est disponible que si le compte est lié et confirmé à un coureur ; sinon linke d'abord ton compte à un coureur (sinon les outils `my_*` restent désactivés).
3. Clique sur **« Générer une clé API »** (nom de clé facultatif). Si une clé active existe, confirme la rotation : l'ancienne est révoquée.
4. La clé est affichée **une seule fois** : copie-la immédiatement (« Copier ») et conserve-la, tu ne pourras plus la revoir.
5. Utilise-la comme variable d'environnement (`ACRHO_API_KEY`) ou en-tête `X-API-KEY` ; ne la commite jamais.

Tu verras ensuite tes clés (nom, création, dernière utilisation, expiration) et pourras les **révoquer** dans la même section. Une seule clé active à la fois.

## Utilisation

Exemples de demandes

- Affiche mon classement ACRHO.
- Liste les courses de la saison.
- Affiche les statistiques de la saison 2026.

Les outils sont en lecture seule. Le serveur limite le classement général au top 10 et les résultats d’une route au top 20.

## Développement local

```powershell
codex plugin marketplace add .
codex plugin add acrho@acrho-plugins
```

Le catalogue se trouve dans `.agents/plugins/marketplace.json`. Les manifestes sont `plugin.json` et `mcp.json`. Les instructions sont dans `skills/acrho/SKILL.md`.

Politique de confidentialité https://acrho.run/confidentialite.html#en

Documentation [OpenAI sur les plugins](https://developers.openai.com/plugins/build/plugins).
