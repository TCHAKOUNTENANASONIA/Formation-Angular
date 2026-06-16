# 1. TITRE DU PROJET
VacciApp — Le carnet de vaccination de poche, toujours disponible, même sans réseau.

# 2. PROBLEME
Au Cameroun, les carnets de vaccination papier des nourrissons s'abîment, se perdent fréquemment ou sont oubliés à la maison lors des visites médicales. Cela entraîne des retards dans les rappels de vaccins essentiels (BCG, DTC, Polio...) et complique le suivi pour les parents et les Centres de Santé Intégrés (CSI).

# 3. CIBLE
 Les mamans, papas et tuteurs d'enfants de 0 à 5 ans au Cameroun.
 Le personnel soignant des centres de santé pour une vérification rapide.
# 4. PROPOSITION DE VALEUR
Une application web mobile-first ultra-légère qui génère automatiquement le calendrier vaccinal camerounais dès la naissance de l'enfant, accessible à 100 % hors-ligne pour ne plus jamais rater un vaccin vital.

# 5. FONCTIONNALITES MVP
1. Création du profil de l'enfant : Saisie du nom, prénom et de la date de naissance.
2. Génération automatique du calendrier : Calcul automatique des dates théoriques de tous les vaccins obligatoires selon le programme élargi de vaccination (PEV) du Cameroun.
3. Suivi des vaccins : Possibilité de cocher un vaccin comme "Fait" en ajoutant la date réelle et le centre de santé.
4. Indicateurs visuels (Statuts) : Code couleur simple pour repérer les vaccins (Vert = Fait, Orange = À faire bientôt, Rouge = En retard).
5. Scanner le carnet PEV+OCR: L'utiisateur prend en  photo son carnet papier, l'app lit automatiquement les dates/tampons BCG, DTC, VPO... et remplit tout. Plus de saisie manuelle.
6. Rappel de la vaccination par mail: 03 jours avant le vaccin 

# 6. FONCTIONNALITES BONUS
 Gestion multi-enfants sur le même écran.
 Génération d'un récapitulatif textuel propre (format carte) à montrer au médecin.

# 7. ECRANS / PAGES
 • Écran d'accueil : Liste des enfants enregistrés (ou formulaire d'ajout si premier accès).
 • Écran Calendrier : La liste chronologique des vaccins de l'enfant sélectionné, triée par âge (Naissance, 6 semaines, 10 semaines, etc.) avec l'état de chacun.
• Écran Formulaire Vaccin : Une modale ou page simple pour marquer un vaccin comme effectué.

# 8. DONNÉES MANIPULÉES
 • Enfant : ⁠id⁠ (string), ⁠nom⁠ (string), ⁠prenom⁠ (string), ⁠dateNaissance⁠ (date).
 • Vaccin : ⁠id⁠ (string), ⁠nomVaccin⁠ (string), ⁠ageRequisMois⁠ (number), ⁠statut⁠ (enum: en_attente / fait / en_retard), ⁠dateAdministration⁠ (date, optionnel), ⁠lieu⁠ (string, optionnel).

# 9. STACK TECHNIQUE
-- Frontend: Angular
-- Backend: Spring boot
-- OCR: Tesseract.js
-- Stockage : ⁠LocalStorage⁠ pour sauvegarder les données localement sur le téléphone de l'utilisateur, sans besoin de serveur dans un premier temps.
 
 # 10. CONTRAINTE CONNEXION
 Mode 100 % Hors-ligne : L'application ne charge aucune image lourde et n'effectue aucune requête réseau pour fonctionner.
 Toutes les données saisies par le parent restent dans le navigateur du téléphone via le cache local. L'app est instantanée, même au fond d'un quartier sans réseau.
