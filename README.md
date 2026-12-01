# Automatisation logistique avec n8n : démo locale

Démo d'un projet de fin d'études (PFE) sur l'automatisation de processus logistiques avec n8n. Les workflows tournent en local, sans service payant, sur des **données de test fictives**.

## Problème

Dans beaucoup de PME, le suivi logistique repose sur Excel, les e-mails et le téléphone. Trois tâches reviennent souvent :

- savoir quelles expéditions posent problème ;
- repérer les produits proches de la rupture de stock ;
- saisir à la main les données des factures.

## Solution

### 1. Workflow principal (lancé d'un clic)

Un workflow n8n unique avec trois chaînes indépendantes. Chaque chaîne enchaîne trois nœuds : données de test, analyse, rapport texte.

| Chaîne | Ce qu'elle fait |
|---|---|
| Expéditions | Signale un numéro de suivi manquant, un statut "delayed" ou une date d'arrivée (ETA) dépassée |
| Stock | Calcule les jours de stock restants et classe chaque produit : OK, ALERTE ou RUPTURE |
| Factures | Extrait numéro, fournisseur, date et montant depuis un texte de facture (règles simples, sans IA), et signale les champs manquants |

### 2. Bot Telegram (entrée et sortie)

Un second workflow permet d'envoyer un mot-clé à un bot Telegram et de recevoir le rapport en réponse.

![Démo du bot Telegram](https://github.com/user-attachments/assets/15aa28f7-2ea1-48c4-94db-b6e5c1ffd0fc)

- Mots-clés : `شحنات` / `shnat` / `shipment` / `suivi` (expéditions), `ستوك` / `stock` (alertes de stock), `فواتير` / `facture` / `invoice` (factures). Tout autre texte renvoie un court message d'aide.
- Fonctionnement : n8n interroge régulièrement l'API Telegram (`getUpdates`, polling), construit le rapport à partir du mot-clé, puis répond dans le même chat avec `sendMessage`.
- Le polling est utilisé parce que le déclencheur Telegram standard demande une URL HTTPS publique, ce qui n'est pas le cas d'un n8n local sous Docker.
- Les données restent les mêmes données de test fictives.

## Résultats attendus (données de test)

- **Expéditions** : 5 expéditions, 3 à vérifier (retard signalé et ETA dépassée, ETA dépassée, numéro de suivi manquant).
- **Stock** : 2 produits sous le seuil (P-002 en ALERTE, P-004 en RUPTURE).
- **Factures** : 3 factures lues, 1 incomplète (FA-2026-0431, date manquante).

## Importer et lancer

### Workflow principal

1. Lancer n8n (par exemple avec Docker) et ouvrir `http://localhost:5678`.
2. Créer un nouveau workflow, puis menu "..." > **Import from File** et choisir `pfe-logistique-demo-local.json`.
3. Ne pas activer le workflow. Cliquer sur **Execute workflow**.
4. Ouvrir le dernier nœud de chaque ligne ("... - 3 Rapport") et lire le champ `rapport` dans l'Output.

### Bot Telegram

1. Dans Telegram, créer un bot avec @BotFather (`/newbot`) et noter le token.
2. Dans n8n, importer `pfe-logistique-telegram-bot.json` (Import from File).
3. Ouvrir le nœud **Config** et remplacer `PASTE_BOT_TOKEN_HERE` par le token, en gardant les guillemets.
4. Envoyer `/start` puis `شحنات` au bot, puis cliquer sur **Execute workflow** dans n8n. Le rapport arrive dans Telegram.

**Sécurité du token** : le token se colle uniquement dans le nœud Config, en local. Le fichier de ce dépôt contient seulement le placeholder. Ne jamais exporter ni publier le workflow avec le vrai token, et ne jamais l'envoyer dans un chat.

## Limites (à lire)

- C'est une **démo locale**. Toutes les données sont fictives et écrites dans les workflows. Aucune donnée d'entreprise réelle n'est utilisée.
- La date du jour est fixée au 2026-12-01 dans le nœud d'analyse des expéditions, pour que le résultat reste identique.
- L'extraction des factures utilise des expressions régulières, pas un modèle d'IA ni un OCR. Elle ne lit pas de PDF.
- Le bot Telegram ne répond que lorsque le workflow est exécuté (ou activé) et que Docker tourne. Il n'est pas hébergé en continu.
- Le token est stocké en clair dans le nœud Config du workflow local : c'est acceptable pour une démo, pas pour de la production. Le bot ne renvoie que des données fictives.
- Aucune connexion à Google Sheets, à un service de suivi de colis ou à une API d'IA n'est incluse.
- Le workflow Telegram a été testé de bout en bout en local avec un bot réel ; il n'est pas prévu pour un usage en production.

## Contenu

- `pfe-logistique-demo-local.json` : le workflow principal (10 nœuds : 1 déclencheur manuel et 9 nœuds Code).
- `pfe-logistique-telegram-bot.json` : le workflow du bot Telegram (7 nœuds, token remplacé par un placeholder).
- `README.md` : ce fichier.

## Auteur

Soulaimane Benkhaldoun, Bachelor européen en Transport, Logistique et Supply Chain.
