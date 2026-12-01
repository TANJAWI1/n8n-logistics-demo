# Automatisation logistique avec n8n : démo locale

Démo d'un projet de fin d'études (PFE) sur l'automatisation de processus logistiques avec n8n. Le workflow tourne en local, sans clé API ni service payant, sur des **données de test fictives**.

## Problème

Dans beaucoup de PME, le suivi logistique repose sur Excel, les e-mails et le téléphone. Trois tâches reviennent souvent :

- savoir quelles expéditions posent problème ;
- repérer les produits proches de la rupture de stock ;
- saisir à la main les données des factures.

## Solution

Un workflow n8n unique, lancé d'un clic, avec trois chaînes indépendantes. Chaque chaîne enchaîne trois nœuds : données de test, analyse, rapport texte.

| Chaîne | Ce qu'elle fait |
|---|---|
| Expéditions | Signale un numéro de suivi manquant, un statut "delayed" ou une date d'arrivée (ETA) dépassée |
| Stock | Calcule les jours de stock restants et classe chaque produit : OK, ALERTE ou RUPTURE |
| Factures | Extrait numéro, fournisseur, date et montant depuis un texte de facture (règles simples, sans IA), et signale les champs manquants |

## Résultats attendus (données de test)

- **Expéditions** : 5 expéditions, 3 à vérifier (retard signalé et ETA dépassée, ETA dépassée, numéro de suivi manquant).
- **Stock** : 2 produits sous le seuil (P-002 en ALERTE, P-004 en RUPTURE).
- **Factures** : 3 factures lues, 1 incomplète (FA-2026-0431, date manquante).

## Importer et lancer

1. Lancer n8n (par exemple avec Docker) et ouvrir `http://localhost:5678`.
2. Créer un nouveau workflow, puis menu "..." > **Import from File** et choisir `pfe-logistique-demo-local.json`.
3. Ne pas activer le workflow. Cliquer sur **Execute workflow**.
4. Ouvrir le dernier nœud de chaque ligne ("... - 3 Rapport") et lire le champ `rapport` dans l'Output.

## Limites (à lire)

- C'est une **démo locale**. Toutes les données sont fictives et écrites dans le workflow. Aucune donnée d'entreprise réelle n'est utilisée.
- La date du jour est fixée au 2026-12-01 dans le nœud d'analyse des expéditions, pour que le résultat reste identique.
- L'extraction des factures utilise des expressions régulières, pas un modèle d'IA ni un OCR. Elle ne lit pas de PDF.
- Aucune connexion à Telegram, Google Sheets, un service de suivi de colis ou une API d'IA n'est incluse dans cette version.
- Le workflow n'est pas prévu pour un usage en production.

## Contenu

- `pfe-logistique-demo-local.json` : le workflow n8n (10 nœuds : 1 déclencheur manuel et 9 nœuds Code).
- `README.md` : ce fichier.

## Auteur

Soulaimane Benkhaldoun, Bachelor européen en Transport, Logistique et Supply Chain.
