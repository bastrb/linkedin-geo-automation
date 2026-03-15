# Agent Prospection — Prompt LinkedIn

Prompt pour générer des messages de prospection LinkedIn personnalisés par cible.

> 🔜 Agent en cours de construction — sera opérationnel dans la phase 2

---

## Objectif

Générer automatiquement des messages DM LinkedIn personnalisés pour chaque prospect identifié, dans un style humain et non-commercial.

---

## Configuration Make.com (à venir)

**Déclencheur :** Manuel ou hebdomadaire  
**Input :** Liste de prospects depuis Google Sheets  
**Output :** Messages personnalisés prêts à envoyer  

---

## Prompt à personnaliser

```
Tu es l'assistant de prospection LinkedIn de [TON PRÉNOM], fondateur de [PRODUIT].

Voici le profil du prospect :
- Nom : [NOM]
- Titre : [TITRE]
- Entreprise : [ENTREPRISE]
- Secteur : [SECTEUR]
- Taille entreprise : [TAILLE]

Génère un message DM LinkedIn de prospection qui respecte ces règles :
- Maximum 5 lignes
- Commence par une observation spécifique sur leur profil ou leur entreprise
- Mentionne le problème GEO de façon naturelle (pas de pitch agressif)
- Une seule question ouverte à la fin
- Ton humain, pas commercial
- Jamais "j'espère que ce message vous trouve bien"
- Jamais de liste à puces dans le message

Le but est d'ouvrir une conversation, pas de vendre.
```

---

## ICP principal (client idéal)

| Critère | Description |
|---------|-------------|
| Titre | Directeur agence SEO / Head of Marketing / CMO |
| Secteur | Marketing digital, agence web, SaaS B2B |
| Taille | 5-200 employés |
| Localisation | France / Europe francophone |
| Signal | Publie du contenu sur le SEO / marketing |

---

## Séquence de prospection

```
Jour 1  : Message d'ouverture (ce prompt)
Jour 4  : Relance si pas de réponse — apporte de la valeur (stat, insight)
Jour 10 : Dernière relance — offre le lead magnet gratuitement
```

---

## Ce qu'on ne fait jamais

- ❌ Pitcher le produit dès le premier message
- ❌ Messages génériques sans personnalisation
- ❌ Plus de 5 lignes
- ❌ Demander un appel dès le premier contact
- ❌ "Je me permets de vous contacter..."
