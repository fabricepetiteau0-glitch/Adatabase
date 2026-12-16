## Adatabase Shéma relationnel

### PERSONNE

PERSONNE( <ins>idNumPersonne</ins>, NomPersonne, NumTelephone, EstAdherente)

### DEPOT

DEPOT(<ins>idNumDepot</ins>, DateDepot, ModeDepot, #idNumPersonne)

### CATEGORIE

CATEGORIE( <ins>idNumCategorie</ins>, NomCategorie)

### OBJET

OBJET( <ins>idNumObjet</ins>, DesignationObjet, PoidsObjet, EtatArrivee, StatusObjet, DateMiseEnRayon, PrixAffiche, #idNumDepot, #idNumCategorie, #idNumVente)

### REPARATION

REPARATION( <ins>idNumObjetRepar</ins>, HeureReparation, ReparationEchec, #idNumObjet, #idNumBenevole)

### BENEVOLE

BENEVOLE( <ins>idNumBenevoles</ins>, NomBenevoles, AdresseBenevole)

### VENTE

VENTE(<ins>idNumObjetVente</ins>, DateVente, PrixBoutique)

### ATELIER

ATELIER( <ins>idAnimAtelier</ins>, NomBenevoles, dateAtelier, tempAtelier, nombrePlace, #idNumObjet, #idNumBenevoles)

### Competence

COMPETENCE (<ins>idCompetence</ins>)