# TestMCP - Model Context Protocol Testing Repository

## Description

Ce repository est dédié au test et à l'expérimentation du **Model Context Protocol (MCP)**, un protocole standardisé permettant aux assistants IA d'interagir avec des outils et services externes de manière sécurisée et contrôlée.

## Objectifs

- 🧪 **Expérimentation** : Tester différentes implémentations MCP
- 🔧 **Développement** : Créer des serveurs MCP personnalisés
- 📚 **Apprentissage** : Comprendre le fonctionnement du protocole MCP
- 🔗 **Intégration** : Tester l'intégration avec Claude et d'autres assistants IA

## Structure du projet

```
testmcp/
├── servers/          # Serveurs MCP personnalisés
├── clients/          # Clients de test
├── examples/         # Exemples d'utilisation
├── docs/            # Documentation
└── tests/           # Tests unitaires
```

## Technologies utilisées

- **Protocol** : Model Context Protocol (MCP)
- **Langages** : Python, JavaScript, TypeScript
- **Outils** : Claude Desktop, MCP SDK

## Installation

```bash
# Cloner le repository
git clone https://github.com/pupil247/testmcp.git
cd testmcp

# Installer les dépendances
pip install -r requirements.txt
# ou
npm install
```

## Utilisation

```bash
# Lancer un serveur MCP de test
python servers/test_server.py

# Exécuter les tests
python -m pytest tests/
```

## Contribution

Les contributions sont les bienvenues ! N'hésitez pas à :
- Proposer de nouveaux exemples MCP
- Améliorer la documentation
- Signaler des bugs
- Suggérer des améliorations

## Licence

Ce projet est sous licence MIT - voir le fichier [LICENSE](LICENSE) pour plus de détails.

## Ressources

- [Documentation officielle MCP](https://modelcontextprotocol.io/)
- [Claude Desktop MCP Guide](https://docs.anthropic.com/claude/docs/mcp)
- [MCP GitHub](https://github.com/modelcontextprotocol)

---

*Repository créé pour l'exploration et le développement autour du Model Context Protocol*
