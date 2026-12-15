# Dictionnaire de données — La Remise

## 1. Personne

|        NON        |      DESCRIPTION       |    TYPE   | TAILLE | CONTRAINTES |     REMARQUES   |
|      ------       |     ----------         |  -----    |-----   |    ---      |   -----------   |
| idNumPersonne     | Numéro de la personne  | Numérique |        | Identifiant |  Clef primaire  |
| NomPersonne       | Nom de la personne     | Texte     |   50   | Obligatoire |                 |
| NumTelephone      | Numéro de téléphone    | Texte     |   50   |             |                 |
| EstAdherente      | Personne est adhérente | Booleen   |        | Obligatoire |                 |
|                   |                        |           |        |             |                 |
## 2. Dépôt

|   NOM       | DESCRIPTION     |   TYPE    | TAILLE | CONTRAINTES |          REMARQUES              |
|-------------|-----------------|-----------|--------|-------------| --------------------------------|
| idNumDepot  | Numéro du dépôt | Numérique |        | Identifiant |    Clef primaire                |
| DateDepot   | Date du dépôt   | Date      |        | Obligatoire |                                 |
| ModeDepot   | Mode de dépôt   | Texte     |  50    | Obligatoire | Boutique ou collecte            |
|             |                 |           |        |             |                                 |
## 3. Catégorie

|     NOM        |  DESCRIPTION     |   TYPE    | TAILLE | CONTRAINTES | REMARQUES    |
|----------------|-------------     |-----------|--------|-------------|--------------|
| idNumCategorie | Numéro catégorie | Numérique |        | Identifiant |Clef primaire |
| NomCategorie   | Nom catégorie    | Texte     | 50     | Obligatoire | Mobilier     |
|                |                  |           |        |             |              |
## 4. Objet

|     NOM          |    DESCRIPTION    |   TYPE    | TAILLE | CONTRAINTES |          REMARQUES                  |
|------------------|-------------------|-----------|--------|-------------|-------------------------------------|
| idNumObjet       | Numéro  objet     | Numérique |        | Identifiant | Clef primaire                       |
| DesignationObjet | Description objet | Texte     |   50   | Obligatoire |                                     |
| PoidsObjet       | Poids objet       | Numérique |        | Obligatoire |                                     |
| EtatArrivee      | État objet arrivée| Texte     |   50   | Obligatoire | Bon état, à réparer ou hors service |
| StatutObjet      | Situation objet   | Texte     |   50   | Obligatoire | Arrivé, réparation vendu ou recyclé |
| DateMiseEnRayon  | Date en rayon     | Date      |        |             | Renseignée lorsque en rayon         |
| PrixAffiche      | Prix à la vente   | Numérique |        |             |                                     |
|                  |                   |           |        |             |                                     |

## 5. Réparation

|      NOM        |  DESCRIPTION     |   TYPE    |   TAILLE |  CONTRAINTES |           REMARQUES          |
|-----------------|----------------- |---------- |----------|--------------|------------------------------|
| idNumObjetRepar | Numéro objet     | Numérique |          | Identifiant  | Clef primaire                |
| NomBenevole     | Nom benevole     | Texte     |    50    | Obligatoire  |                              |
| HeureRéparation | Heure réparation | Numérique |          | Obligatoire  | Heure temps passé            |
| RéparationEchec | Réparation échoue| Texte     |    50    | Obligatoire  | Réparation échoue recyclage  |
|                 |                  |           |          |              |                              |

## 6. Boutique

|      NOM        | DESCRIPTION       |  TYPE     |  TAILLE  |  CONTRAINTES |          REMARQUES           |
|-----------------|-------------------|-----------|----------|--------------|------------------------------|
| idNumObjetVente | Numero objet vente| Numérique |          | Identifiant  | Clef primaire                |
| DateVente       | Date   vente      | Date      |          | Obligatoire  | Date de vente                |
| PrixBoutique    | Prix boutique     | Numérique |          | Obligatoire  | Prix de vente boutique       |
|                 |                   |           |          |              |                              |

## 7. Benevoles

|      NOM           | DESCRIPTION         |  TYPE     |  TAILLE  |  CONTRAINTES |          REMARQUES           |
|--------------------|---------------------|-----------|----------|--------------|------------------------------|
| idNumBénévoles     | Numero Bénévoles    | Numérique |          | Identifiant  | Clef primaire                |
| NomBénévoles       | Nom Bénévoles       | Texte     |    50    | Obligatoire  | Nom  Bénévoles               |
| AdresseBénévole    | Adresse Bénévole    | Texte     |    50    |              | Adresse des Bénévoles        |
|                    |                     |           |          |              |                              |

## 8.Atelier

|      NOM        | DESCRIPTION       |  TYPE     |  TAILLE  |  CONTRAINTES |          REMARQUES           |
|-----------------|-------------------|-----------|----------|--------------|------------------------------|
| idAnimAtelier   | Le nom animation  | Numérique |          | Identifiant  | Clef primaire                |
| NomBénévoles    | Nom Bénévoles     | Texte     |          | Obligatoire  | Nom  Bénévoles               |
| DateAtelier     | Date Atelier      | Date      |    50    | Obligatoire  | Adresse des Bénévoles        |
| TempAtelier     | Temps Atelier     | Numérique |    50    | Obligatoire  |  Compétence d'un bénévole    |
| NombrePlace     | Nombre de place   | Numérique |          | Obligatoire  | Nombre de place Atelier      |
| PrésenceAtelier | Présence Atelier  | Booléen   |          | Obligatoire  | Présent ou non présent       |
|                 |                   |           |          |              |                              |

## 9.Compétence

|      NOM          | DESCRIPTION         |  TYPE     |  TAILLE  |  CONTRAINTES |          REMARQUES           |
|-------------------|---------------------|-----------|----------|--------------|------------------------------|
| idCompétenceBénev | Compétence Bénévole | Texte     |    50    | Identifiant  | Clef primaire                |
|                   |                     |           |          |              |                              |


## 8. Explication des colonnes

- **Nom** : le nom qui désigne la donnée.
- **Description** : son rôle et ce qu'elle représente.
- **Type** : Texte, Numérique, Date ou Booléen.
- **Taille** : le nombre maximal de caractères ou la précision nécessaire.
- **Contraintes** : identifiant, automatique, obligatoire, unique, etc.
- **Remarques** : les précisions complémentaires.

