# (M)AccSim

Outils web autonomes (un fichier HTML chacun, aucun serveur ni installation) :

| Fichier | Rôle |
|---|---|
| `index.html` | **(M)AccSim** — prospection, économie d'une opération d'autoconsommation collective (ACC) et business plans producteurs. |
| `ombrieres.html` | **(M)AccSim Ombrières** — étude complète de solarisation d'un parking par ombrières photovoltaïques. |

Ouvrir le fichier dans un navigateur récent (Chrome, Edge, Firefox, Safari), en local ou via GitHub Pages.

## (M)AccSim Ombrières

Simulation pas à pas, sans mise en relation commerciale :

1. **Site & parking** — recherche d'adresse (Géoplateforme IGN / Base Adresse Nationale), photo aérienne IGN et cadastre, dessin et édition du contour du parking ou **détection automatique des parkings OpenStreetMap** (surface, nombre de places). Vérification de la **loi APER** (article 40) : seuil de 1 500 m², échéances 2026 / 2028, surface d'ombrières requise (50 %, ou 17,5 % + arbres depuis la loi du 26/11/2025), sanction encourue, rappel IRVE (loi LOM).
2. **Ombrières & production** — couverture (% de surface, nombre de places ou puissance), structure mono-pente ou double pente, modules, orientation automatique selon l'axe du parking, **implantation indicative des rangées sur la carte**. Production horaire sur 8 760 h à partir de l'historique **Open-Meteo / ERA5** (1 à 10 ans moyennés, P50/P90), d'un modèle climatologique intégré hors-ligne, ou d'un fichier PVGIS importé ; chaîne de pertes détaillée.
3. **Consommation** — 12 profils d'activité ou **import de la courbe de charge Enedis** (CSV 10/30/60 min), bornes de recharge (pilotées ou non sur le solaire), batterie. Taux d'autoconsommation et de couverture, bilans mensuels, journées types.
4. **Économie** — prix HP/HC, investissement (barème selon la puissance), charges (maintenance, assurance, TURPE, IFER, onduleurs), valorisation du surplus (OA S21 réformée en juin 2026, AO simplifié 100–500 kWc, AO CRE > 500 kWc, PPA, autoconsommation collective), financement (fonds propres, emprunt, crédit-bail), IS. Comparaison de 4 montages : achat avec autoconsommation, achat en vente totale, **tiers-investissement avec PPA** et **location du parking** (loyer soutenable ou soulte calculés au TRI attendu par l'investisseur).
5. **Étude complète** — synthèse, plan schématique, variantes de dimensionnement (optimum économique vs obligation), sensibilités, plan de trésorerie, hypothèses et sources ; **impression PDF**.

Exports : projet `.json`, lien de partage, bilan horaire `.csv`, flux financiers `.csv`, et **fichier producteur au format Archelios** directement lisible par l'import CSV de (M)AccSim. Les projets sont enregistrés automatiquement dans le navigateur.

### Hypothèses par défaut (octobre 2026)

Toutes modifiables dans l'interface :

- OA S21 : 1,1 c€/kWh pour le surplus des demandes déposées depuis le 5 juin 2026, indexé 2 %/an, plafond 1 600 h ; prime à l'autoconsommation supprimée.
- AO simplifié 100–500 kWc : 80 €/MWh par défaut (prix moyen de la période de juillet 2026 : 75,48 €/MWh, plafond 95 €/MWh).
- IFER 2026 : 3,588 €/kW (installations ≥ 100 kW mises en service depuis 2021).
- Coût des ombrières : 1,70 €/Wc (36 kWc) → 0,90 €/Wc (3 MWc), hors raccordement.

### Limites

Étude de pré-faisabilité : elle ne remplace ni l'étude de structure et de sol, ni la proposition de raccordement d'Enedis, ni un avis juridique. L'API Open-Meteo est gratuite pour un usage non commercial ; un usage commercial intensif nécessite un abonnement Open-Meteo (le modèle intégré reste disponible hors-ligne).
