# (M)AccSim

Outils web autonomes (un fichier HTML chacun, aucun serveur ni installation) :

| Fichier | Rôle |
|---|---|
| `index.html` | **(M)AccSim** — prospection, économie d'une opération d'autoconsommation collective (ACC) et business plans producteurs. |
| `apercu-solaire.html` | **APERçu Solaire** — le simulateur intelligent de solarisation des parkings : repérage des parcs soumis à la loi APER sur une zone, puis étude détaillée de chacun. |

Ouvrir le fichier dans un navigateur récent (Chrome, Edge, Firefox, Safari), en local ou via GitHub Pages.

## APERçu Solaire

Fusion de PARASOL (repérage des parcs assujettis) et du simulateur d'ombrières. Quatre fonctionnalités mises en avant : **conformité APER**, **dimensionnement des ombrières**, **estimation de production**, **simulation de rentabilité**.

0. **Repérer les parkings** — sur une zone (adresse + rayon) : emprises BD TOPO® IGN (WFS Géoplateforme) et/ou OpenStreetMap, regroupement des emprises contiguës, seuil de 1 500 m², échéance (2026 / 2028), surface à ombrager et minimum photovoltaïque loi Huwart (17,5 %), exclusion des parcs déjà équipés (registre ODRÉ, générateurs solaires OSM), poste source le plus proche et capacité S3REnR, propriétaire présumé (cadastre, SIRENE), score d'opportunité, exports CSV / GeoJSON. Chaque parc s'ouvre en un clic dans le simulateur (« Simuler ce parking »).
1. **Conformité APER** — contour du parking (repéré, dessiné ou détecté), seuils, échéances, reports (décret 2024-1104), combinaison ombrières + arbres (loi n° 2025-1129), sanction, rappel IRVE.
2. **Ombrières & production** — couverture, structure, modules, orientation automatique, implantation des rangées sur la photo aérienne ; production horaire Open-Meteo / ERA5 (P50/P90), modèle intégré hors-ligne ou import PVGIS ; chaîne de pertes.
3. **Consommation** — profils d'activité ou courbe de charge Enedis, bornes de recharge pilotées, batterie.
4. **Rentabilité** — OA S21 réformée (juin 2026), AO simplifié 100–500 kWc, AO CRE, PPA, autoconsommation collective ; financement, IS ; quatre montages comparés (achat autoconsommation, vente totale, tiers-investissement avec PPA, location du parking).
5. **Étude complète** — synthèse, plan, variantes de dimensionnement, sensibilités, plan de trésorerie ; impression PDF.

Exports : projet `.json`, lien de partage, bilan horaire `.csv`, flux financiers `.csv`, et **fichier producteur au format Archelios** directement lisible par l'import CSV de (M)AccSim. Les projets sont enregistrés automatiquement dans le navigateur.

### Hypothèses par défaut (octobre 2026)

Toutes modifiables dans l'interface :

- OA S21 : 1,1 c€/kWh pour le surplus des demandes déposées depuis le 5 juin 2026, indexé 2 %/an, plafond 1 600 h ; prime à l'autoconsommation supprimée.
- AO simplifié 100–500 kWc : 80 €/MWh par défaut (prix moyen de la période de juillet 2026 : 75,48 €/MWh, plafond 95 €/MWh).
- IFER 2026 : 3,588 €/kW (installations ≥ 100 kW mises en service depuis 2021).
- Coût des ombrières : 1,70 €/Wc (36 kWc) → 0,90 €/Wc (3 MWc), hors raccordement.

### Limites

Étude de pré-faisabilité : elle ne remplace ni l'étude de structure et de sol, ni la proposition de raccordement d'Enedis, ni un avis juridique. L'API Open-Meteo est gratuite pour un usage non commercial ; un usage commercial intensif nécessite un abonnement Open-Meteo (le modèle intégré reste disponible hors-ligne).
