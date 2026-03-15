# 🤖 LinkedIn GEO Automation

Système d'agents IA pour automatiser l'acquisition LinkedIn autour d'un produit SaaS GEO (Generative Engine Optimization).

Construit avec **Make.com** + **Claude API (Anthropic)** + **Gmail**.

---

## 🧠 C'est quoi le GEO ?

Le GEO (Generative Engine Optimization) c'est le nouveau SEO — être visible dans les réponses des IA (ChatGPT, Claude, Perplexity) quand un client pose une question sur ton secteur.

---

## ⚙️ Stack technique

| Outil | Rôle | Coût |
|-------|------|------|
| Make.com | Orchestration des automatisations | Gratuit (1000 ops/mois) |
| Claude API (Anthropic) | Génération de contenu IA | ~5€/mois |
| Gmail | Livraison des posts générés | Gratuit |
| Google Sheets | CRM prospects (à venir) | Gratuit |

---

## 🤖 Les agents

### ✅ Agent 1 — Contenu
Génère automatiquement chaque semaine :
- 3 posts LinkedIn prêts à publier
- 2 idées de lead magnet

**Déclencheur :** Chaque lundi à 8h00  
**Output :** Email Gmail avec le contenu prêt à copier-coller

### 🔜 Agent 2 — Prospection
- Génère des messages LinkedIn personnalisés par cible
- Log les prospects dans Google Sheets
- Prépare les séquences de relance

### 🔜 Agent 3 — Réponses
- Classe les leads entrants (chaud / froid)
- Rédige les réponses personnalisées
- Pousse les leads chauds vers la beta

### 🔜 Agent 4 — Analytics
- Analyse les stats hebdo
- Ajuste la stratégie de contenu
- Alerte quand les critères de lancement whitelist sont atteints

---

## 🚀 Installation

### Prérequis
- Compte [Make.com](https://make.com) (gratuit)
- Clé API [Anthropic](https://console.anthropic.com) (Claude)
- Compte Gmail

### Étape 1 — Clé API Claude
1. Va sur [console.anthropic.com](https://console.anthropic.com)
2. Crée un compte
3. Va dans **API Keys** → **Create Key**
4. Copie ta clé `sk-ant-...`
5. Ajoute du crédit dans **Billing**

### Étape 2 — Scénario Make
1. Crée un compte sur [make.com](https://make.com)
2. Crée un nouveau scénario
3. Configure le trigger **Schedule** (lundi 8h00)
4. Ajoute un module **HTTP → Make a request**
5. Configure avec le prompt dans `/prompts/agent-contenu.md`
6. Ajoute un module **Gmail → Send an email**
7. Active le scénario

---

## 📁 Structure du repo

```
├── README.md
├── prompts/
│   ├── agent-contenu.md        # Prompt Agent Contenu (actif)
│   ├── agent-prospection.md    # Prompt Agent Prospection (à venir)
│   ├── agent-reponses.md       # Prompt Agent Réponses (à venir)
│   └── agent-analytics.md     # Prompt Agent Analytics (à venir)
└── make-scenarios/
    └── agent-contenu.json      # Config Make exportable (à venir)
```

---

## ⚠️ Sécurité

- Ne jamais committer ta clé API dans ce repo
- Utilise les variables d'environnement Make pour stocker les credentials
- Le fichier `.gitignore` exclut tous les fichiers sensibles

---

## 📊 Critères de lancement whitelist

L'agent Analytics surveille ces métriques et alerte quand c'est le bon moment :

- [ ] 200+ abonnés LinkedIn
- [ ] 1 post à +500 impressions
- [ ] 10+ betas actifs avec feedback
- [ ] 2-3 témoignages documentés

---

## 🗺️ Roadmap

- [x] Agent Contenu — posts LinkedIn automatiques
- [ ] Agent Prospection — DMs personnalisés
- [ ] Agent Réponses — gestion leads entrants
- [ ] Agent Analytics — dashboard + décision whitelist
- [ ] Intégration Phantombuster pour l'envoi automatique

---

*Construit en public — follow the journey on LinkedIn*
