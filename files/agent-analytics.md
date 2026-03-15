# Agent Analytics — Prompt décision whitelist

Prompt pour analyser les stats hebdo LinkedIn et décider quand ouvrir la whitelist payante.

> 🔜 Agent en cours de construction — sera opérationnel dans la phase 4

---

## Objectif

Analyser les métriques LinkedIn chaque semaine et alerter quand les critères de lancement sont atteints.

---

## Comment l'utiliser

Chaque lundi, copie tes stats LinkedIn ici :

```
Semaine du [DATE]

STATS LINKEDIN :
- Abonnés total : [X]
- Nouveaux abonnés cette semaine : [X]
- Impressions totales cette semaine : [X]
- Post le plus performant : [TITRE] — [X] impressions, [X] likes, [X] commentaires
- Commentaires sur les lead magnets : [X]
- DMs reçus : [X]

BETA :
- Inscrits beta : [X]
- Betas actifs (ont utilisé le produit) : [X]
- Retours positifs reçus : [X]
```

---

## Prompt d'analyse

```
Tu es l'analyste de croissance de [TON PRÉNOM], fondateur de [PRODUIT].

Voici les stats de la semaine :
[COLLER LES STATS ICI]

Critères de lancement whitelist payante :
- 200+ abonnés LinkedIn
- Au moins 1 post à +500 impressions
- 10+ betas actifs avec feedback
- 2-3 témoignages positifs documentés

Fais l'analyse suivante :

1. PERFORMANCE SEMAINE
- Ce qui a marché / pas marché
- Le post le plus performant et pourquoi
- Tendance abonnés (en hausse / stagnation / baisse)

2. RECOMMANDATIONS CONTENU
- Quel type de post privilégier la semaine prochaine
- Quel lead magnet proposer
- Un angle de post précis à exploiter

3. DÉCISION WHITELIST
- Critères atteints : OUI / NON (liste lesquels)
- Recommandation : ATTENDRE / PRÉPARER / LANCER
- Si LANCER : message d'annonce suggéré

Sois direct et concis. Pas de blabla.
```

---

## Critères de lancement whitelist

| Critère | Cible | Statut |
|---------|-------|--------|
| Abonnés LinkedIn | 200+ | ⬜ |
| Post viral | +500 impressions | ⬜ |
| Betas actifs | 10+ | ⬜ |
| Témoignages | 2-3 | ⬜ |

---

## Modèle de suivi hebdo (Google Sheets)

Colonnes recommandées :
```
Semaine | Abonnés | +Abonnés | Impressions | Post top | Likes | Comments | DMs | Betas | Score
```
