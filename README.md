# Mosala RH

Démonstration d'un logiciel de gestion des ressources humaines et de la paie pour les entreprises en République démocratique du Congo. Toutes les données (entreprise, salariés, montants) sont fictives.

## Modules

- Tableau de bord : indicateurs, masse salariale, alertes
- Employés, contrats (CDI, CDD, essai), présences et congés, recrutement
- Paie du mois, bulletins de paie, simulateur brut ↔ net
- Rapports et déclarations (CNSS, IPR, IERE, INPP, ONEM)
- Mutuelles santé (plans, adhésions, remboursements, retenues en paie)
- Décompte final de tout compte et certificat de travail
- Pointage et feuille de présence modifiable (absences retenues en paie)
- Paramètres légaux modifiables, visite guidée interactive, aide et FAQ
- Profils & accès : 5 profils (Administrateur, DRH, Gestionnaire de paie, Manager, Salarié), droits par module (modifier, lecture, aucun accès), gestion des utilisateurs, « Voir en tant que », journal des accès et Mon profil
- Données sauvegardées dans le navigateur (bouton « Réinitialiser la démo » dans Paramètres)

## Règles de calcul

- SMIG : 21 500 CDF/jour depuis la paie de janvier 2026, mensuel = journalier × 26 (décret n° 25/22 du 30 mai 2025, Journal officiel du 28 octobre 2025). Grille catégorielle de l'Annexe 2.
- Allocations familiales : 1/27 du SMIG journalier par enfant (796,30 CDF/jour).
- CNSS : 5 % salarié, 13 % employeur. INPP 1 à 3 % selon l'effectif. ONEM 0,2 %. IERE 25 % (expatriés).
- IPR : barème annuel 3 / 15 / 30 / 40 %, réduction de 2 % par personne à charge (9 max), plafond 30 %.
- Hypothèses à valider : logement 30 % du salaire de base, indemnités hors assiette CNSS/IPR, taux de change 2 300 CDF/USD.

## Lancer

Site statique, sans build : ouvrir `index.html` ou déployer le dépôt tel quel sur Vercel.
