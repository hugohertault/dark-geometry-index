# Dark Geometry — Index des figures de référence

Recueil de toutes les figures du corpus Dark Geometry, rassemblées depuis les dépôts
de code compagnons (decollapse_repo, DG-S8H0-simulations, DG-condensate-dynamics).
Chaque figure est décrite avec son contenu et ses valeurs clés, vérifiées cohérentes
avec le Book IV audité.

Constantes de référence du framework (d = 3) :
  θ_H = arccos√(2/3) = 35.264°,  β = cos²θ_H = (d-1)/d = 2/3,
  α* = sin(2θ_H)/(4π) = √2/(6π) = 0.0750,  ξ = β/[4(1+β)] = 1/10,
  Δn = 2βα*² = 2/(27π²) = 7.505×10⁻³,  Ω_Λ = cos²θ_H = 2/3,  Ω_m = sin²θ_H = 1/3.

---

## Héritage cosmologique (article decollapse / Book 0, préfixe dc_)

**dc_fig1_inheritance.png** — « Parent mass under the three inheritance readings »
Barres log₁₀(M_parent/M_⊙) pour les trois exposants d'héritage :
Boundary p=1 → 3×10²² M_⊙ (absurde) ; Naive bulk p=3/2 → 10² M_⊙ (bande LIGO 226 Hz, exclu) ;
Conformal p=(d+1)/d=4/3 → 2×10⁷ M_⊙ (SMBH, bande LISA mHz — la bonne lecture).

**dc_fig2_energy_budget.png** — « Heating is impossible: required energy exceeds Mc² »
Compare ΔE_heat = k_B T_c N_tot (rouge) vs Mc² (bleu, plafond budgétaire) en fonction de
M_parent. ΔE_heat dépasse toujours Mc² → le réchauffement du parent est impossible. SMBH à p=4/3.

**dc_fig3_beamsplitter.png** — « Freezing factor as interferometric attenuation »
Intensité résiduelle (sin²θ_H)ⁿ = (1/3)ⁿ vs profondeur de fibre n (couches du beam-splitter).
Atteint Λ/M_Pl⁴ = β(sin²θ_H)²⁵⁶ à n=256 (= 4⁴), soit ~10⁻¹²² (point vert).

**dc_fig4_threshold.png** — « Selectivity: only SMBH-SMBH mergers cross the threshold »
log₁₀ h_local (à 3 r_s) pour 4 scénarios : stellar EMRI, IMBH companion, SMBH companion,
SMBH-SMBH merger. Seul le dernier dépasse le seuil h_crit ~ α*√(sin²θ_H) = 0.04 (ligne rouge).

---

## Cosmologie S8/H0 (article dg_tensions / pipeline CLASS-DG / Book 0)

**fig_pk_suppression.png** — « Power spectrum suppression »
S(k) = P_DG/P_ΛCDM = [1 + S_max(k/k_J)²]/[1+(k/k_J)²], plateau S_max = e^(-2Nβα*²) = 0.8851,
k_J = 0.049 h/Mpc, k_eff(σ8) = 0.20. (Panneau a régénéré pour le Book 0.)

**fig_scale_dep_gravity_v2.png** — « Effective gravitational coupling »
G_eff(k)/G = 1 + 2α*²/[1+(k/k_J)²], plateau IR 1+2α*² = 1.01126, → 1 (GR) en UV. (Panneau b.)

**fig_sigma8_tension.png** — « σ8/S8 tension (like-for-like, in S8) »
Forest plot S8 ≡ σ8√(Ω_m/0.3). DG: S8 = 0.778 (analytique), bande [0.778, 0.802]. Points
Planck 0.832, DES Y3 0.759, KiDS-1000 0.766, HSC Y3 0.769. DG vs WL: 0.6–1.6σ ; Planck vs WL: 3.0σ.

**fig_H0_tension.png** — « H0 tension (partial resolution) »
Forest plot H0. DG: H0 = 70.6 (horizon sonore), bande ±1.5. Planck 67.36, SH0ES 73.04.
Tension réduite à 2.3σ (depuis 4.8σ). Δ ≈ 2 km/s/Mpc résiduel (code Boltzmann).

**dg_fsigma8.png** — « Growth-rate prediction: fσ8(z) »
fσ8(z) vs redshift : Planck ΛCDM (noir) vs Dark Geometry −4% (rouge), avec compilation RSD
(points bleus indicatifs). DG systématiquement 4% sous ΛCDM.

**fig_alpha_running.png** — couplages running (2 panneaux)
(a) Running de α*(N) : UV √2/(6π) = 0.0750 → IR (FRG) 0.083, sur ~8 e-folds.
(b) Couplage gravitationnel g*(k) : UV √(2/3) = 0.8165, FRG range [0.82, 0.94], k_J = 0.049.

**fig_growth.png** — facteur de croissance (2 panneaux)
(a) D(a) normalisé pour k = 0.001…1 h/Mpc vs ΛCDM (quasi-confondus).
(b) Ratio D_DG/D_ΛCDM à a=1 : plateau IR 1.08, → 1 en UV, transition à k_J = 0.049.

---

## Figures combinées des papers (préfixe dgt_, panneaux non séparés)

**dgt_fig1_suppression_combined.png** — fig1_suppression de dg_tensions : les 2 panneaux
S(k) + G_eff(k)/G côte à côte (sources de fig_pk_suppression + fig_scale_dep_gravity_v2).

**dgt_fig2_tensions_combined.png** — fig2_tensions de dg_tensions : les 2 panneaux
σ8/S8 + H0 côte à côte (sources de fig_sigma8_tension + fig_H0_tension).

**dgt_fig3_mass_function.png** — « Dark Boson mass function »
m²_eff(ρ) = (α* M_Pl)²[1 − (ρ/ρ_c)^(2/3)]. m²>0 (ρ<ρ_c, énergie noire, stable, vert) ;
m²<0 (ρ>ρ_c, matière noire, tachyonique, rouge). Paramètres β=2/3, α*=0.0750, ξ=0.10.

---

## Validations / cross-tests (pipeline CLASS-DG, dossier results)

**coupling_identity_cross_test.png** — « Coupling Identity: σ8–H0 tensions algebraically locked »
Identité Δn = 8α*²(1+β)ξ : la prédiction d=3 exacte tombe à (ξ, Δn) = (0.10, 7.505×10⁻³).
Points data (KiDS+SH0ES, DES Y3+SH0ES) sur la droite. Hypothétiques d=2,4,5 montrés.
Message : aucun paramètre libre ne peut ajuster Δn vs ξ — ils DOIVENT être sur la droite bleue.

**sigma8_reconciliation.png** — réconciliation σ8 (validation détaillée du pipeline).
**dg_vs_lcdm_comparison.png** — comparaison DG vs ΛCDM (observables cosmologiques).
**dg_session2_comparison.png** — comparaison de validation (session 2 du pipeline).

---

## Dynamique du condensat (article condensate_dynamics)

**condensate_regimes.png** — « Hertault condensate: damped Klein-Gordon master equation »
∂²_t φ + γ∂_t φ = c²∂²_x φ − m²_eff φ, trois régimes en haut :
ρ<ρ_c (énergie noire, m²=+0.5, ondes dispersées) ; ρ=ρ_c (écho massless, m²=0, deux pics) ;
ρ>ρ_c (matière noire, m²=−0.5, localisation tachyonique). En bas : largeur de paquet, amplitude,
et taux de croissance tachyonique λ = √|m²| (mesuré = exact).

---

## Note de provenance et d'alignement

Toutes les valeurs portées par ces figures ont été vérifiées cohérentes avec le Book IV audité :
1+2α*²=1.01126, S_max=0.8851, S8=0.778, H0=70.6 (tension 2.3σ), Δn=7.505×10⁻³,
M_parent≈2×10⁷ M_⊙ (p=4/3, bande LISA), g*=√(2/3)=0.8165, m²_eff(ρ) avec β=2/3.
Aucune figure ne porte l'erreur de courbure Fisher-Rao ni le compte erroné de représentations
SU(3) (ce sont des éléments textuels, pas graphiques).

Les figures fig_pk_suppression, fig_scale_dep_gravity_v2, fig_sigma8_tension, fig_H0_tension ont
été régénérées en panneaux autonomes (depuis le script dg_figures.py du pipeline) pour le Book 0,
qui les attend séparées ; les versions combinées d'origine sont conservées sous le préfixe dgt_.

---

## Versions d'auteur originales (dossier versions_auteur_originales/)

Ajoutées depuis DG_papiers_fondateurs. Ce sont les figures telles qu'utilisées dans les
articles (avec les titres de panneau « (a) »/« (b) »), à distinguer des versions régénérées
autonomes du recueil principal (utilisées pour le Book 0). Contenu identique, présentation
légèrement différente :

- **DG_fig_pk_suppression_panelA.png** — version originale de fig_pk_suppression, titre
  « (a) Power spectrum suppression ». Identique en contenu à fig_pk_suppression.png (S_max=0.8851).
- **DG_fig_scale_dep_gravity_panelB.png** — version originale (titre « (b) Effective gravitational
  coupling », 1+2α*²=1.01126). Note : l'article Dark_Geometry l'appelle fig_scale_dep_gravity.png
  (sans le suffixe _v2 utilisé par le Book 0).
- **DG_fig_sigma8_tension.png** / **DG_fig_H0_tension.png** — versions originales des forest plots.
- **dgt_fig2_tensions_combined_AUTHOR.png** — version d'auteur de la figure σ8+H0 combinée, avec
  une annotation supplémentaire « monoid ratio 11/10: ratio at 0.9σ » (le ratio 11/10 de l'audit).
  Contenu cohérent (S8∈[0.779,0.802], H0=70.6, tension 2.3σ).

IMPORTANT — provenance des .tex : le pack DG_papiers_fondateurs contient les versions ANCIENNES
(non corrigées) des articles : son HF-DG porte encore « Scalar curvature of the Fisher » +
K_∞=0.2936 ; son spDG n'a pas la correction S1 ; son dg_tensions a encore « 89 representations ».
Les versions CORRIGÉES sont les fichiers HF-DG.tex, spDG.tex, dg_tensions.tex livrés séparément.
Les FIGURES, elles, ne sont pas affectées par ces corrections (qui sont purement textuelles).
