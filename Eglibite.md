
> Dans ce module, vous pouvez gérer les eligibilité

 # Test Eligibilité Echecs
  
  ## Echecs
   
  ### Obtenir toutes les Echecs:

  | Route  | Method |
  |------ |-----|
  | api/v1/eligibilite/echecs/datatables | GET \| POST |

  *Example (response)* :

  ```json
  [
       {
            "commandes_pro_id": "2000",
            "created_at": "2023-02-09 15:26:25",
            "date_creation_commande": "2023-01-14 19:56:22",
            "contact_nom": "Maurice",
            "contact_prenom": "Besnard",
            "contact_societe": "Alphonse de la Aubry",
            "contact_tel": "+33 3 73 28 14 61",
            "date_livraison_souhaitee": "2023-02-14 13:40:33",
            "typologie_immeuble": "12",
            "type_liaison": "Itaque.",
            "jeton": "00000X00011 - 7509",
            "nro_name": "BAS33",
            "id_commande_oc": "HgGbkFTdVvzt6jQhqX",
            "previsite": 0,
            "grand_compte": "1",
            "ws_first_connect_ok": null,
            "commandes_pro_state_name": "Production DE Op\u00e9rationnel"
        },
  ]
  ```

  ### Recherche a Echecs :

  > en cas de recherche, utiliser la même route précedente avec les paramètres du "body" suivant
 

  *Example (body)* :

  ```json
  {
   "commandes_pro_state":"3",
   "contact":"0702558750",
   "contact_societe":"cj",
   "contact_tel":"ijdjd",
   "created_at":"10-02-2023",
   "date_creation_commande":"09-02-2023",
   "date_livraison_souhaitee":"04-01-2023",
   "grand_compte":"1",
   "id_commande_oc":"d",
   "jeton":"ee",
   "nro_name":"e"
 }
  ```
  ## Echecs à réalisés
  ### Obtenir toutes les Echecs à réalisés :
  
  | Route  | Method |
  |------ |-----|
  | api/v1/eligibilite/echecs-a-realiser/datatables | POST \| GET|

  *Example (response)* :
   
  ```json
  [
       {
            "commandes_pro_id": "2000",
            "created_at": "2023-02-09 15:26:25",
            "date_creation_commande": "2023-01-14 19:56:22",
            "contact_nom": "Maurice",
            "contact_prenom": "Besnard",
            "contact_societe": "Alphonse de la Aubry",
            "contact_tel": "+33 3 73 28 14 61",
            "date_livraison_souhaitee": "2023-02-14 13:40:33",
            "typologie_immeuble": "12",
            "type_liaison": "Itaque.",
            "jeton": "00000X00011 - 7509",
            "nro_name": "BAS33",
            "id_commande_oc": "HgGbkFTdVvzt6jQhqX",
            "previsite": 0,
            "grand_compte": "1",
            "ws_first_connect_ok": null,
            "commandes_pro_state_name": "Production DE Op\u00e9rationnel"
        },
  ]
  ```
 
 
  ### Traite Echecs
   
   > Nous effectuons ce traitement afin d'associer **Echecs** à une adresse.
   ![img](uploads/36c63df6ce5c48563eb90bcd6e037b02/img.jpg)
       
  | Route  | Method |
  |------ |-----|
  | api/v1/commande_pro_adresses_traite/store | POST |

  *Example (body)* :

  ``` json
 {
   "adresse":"City Hall Plaza, Quartier Saint-Merri,4th Arrondissement, Paris",
   "adresse_complement":"djdj",
   "coord_x":"2.351437665442285",
   "coord_y":"48.85659475",
   "code_postal":"75004",
   "ville":"Paris",
   "commande_pro_id":"1984"
  }
  ```
  ## Echecs réalisés
 ### Obtenir toutes les Echecs réalisés:

  | Route  | Method |
  |------ |-----|
  | api/v1/eligibilite/echecs-realiser/datatables | POST \| GET |

   *Example (response)* :

  ```json
  [
      {
            "commandes_pro_id": "2000",
            "created_at": "2023-02-09 15:26:25",
            "date_creation_commande": "2023-01-14 19:56:22",
            "contact_nom": "Maurice",
            "contact_prenom": "Besnard",
            "contact_societe": "Alphonse de la Aubry",
            "contact_tel": "+33 3 73 28 14 61",
            "date_livraison_souhaitee": "2023-02-14 13:40:33",
            "typologie_immeuble": "12",
            "type_liaison": "Itaque.",
            "jeton": "00000X00011 - 7509",
            "nro_name": "BAS33",
            "id_commande_oc": "HgGbkFTdVvzt6jQhqX",
            "coordonnee_x": "2.35143767",
            "coordonnee_y": "48.85659475",
            "adresse_complete": "Place de l&#039;H\u00f4tel-de-Ville - Esplanade de la Lib\u00e9ration",
            "batiment": "42",
            "escalier": "7",
            "etage": "1",
            "previsite": 0,
            "grand_compte": "1",
            "ws_first_connect_ok": null,
            "commandes_pro_adresses_traites_adresse": "City Hall Plaza,",
            "commandes_pro_adresses_traites_adresse_complement": null,
            "commandes_pro_adresses_traites_coord_x": "2.35143767",
            "commandes_pro_adresses_traites_coord_y": "48.85659475",
            "commandes_pro_state_name": "Production DE Op\u00e9rationnel"
        },
  ]
  ```

  ### Recherche a Echecs réalisés:

 
  > en cas de recherche, utiliser la même route précedente avec les paramètres du "body" suivant
 
   *Example (body)* :

  ```json
  {
   "commandes_pro_state":"3",
   "contact":"0702558750",
   "contact_societe":"cj",
   "contact_tel":"ijdjd",
   "created_at":"10-02-2023",
   "date_creation_commande":"09-02-2023",
   "date_livraison_souhaitee":"04-01-2023",
   "grand_compte":"1",
   "id_commande_oc":"d",
   "jeton":"ee",
   "nro_name":"e"
 }
  ```
# Test Eligibilité Rendus
## Éligibilité Rendus 
 ### Obtenir toutes les éligibilité rendus:

  | Route  | Method |
  |------ |-----|
  | api/v1/eligibilite/rendus/datatables | GET \| POST |

  *Example (response)* :

  ```json
  [
       {
              {
            "commandes_pro_id": "2000",
            "date_creation_commande": "2023-01-14 19:56:22",
            "contact_nom": "Maurice",
            "contact_prenom": "Besnard",
            "contact_societe": "Alphonse de la Aubry",
            "contact_tel": "+33 3 73 28 14 61",
            "date_livraison_souhaitee": "2023-02-14 13:40:33",
            "typologie_immeuble": "12",
            "type_liaison": "Itaque.",
            "jeton": "00000X00011 - 7509",
            "nro_name": "BAS33",
            "id_commande_oc": "HgGbkFTdVvzt6jQhqX",
            "created_at": "2023-02-09 15:26:25",
            "coordonnee_x": "2.35143767",
            "coordonnee_y": "48.85659475",
            "adresse_complete": "Place de l&#039;H\u00f4tel-de-Ville ,France",
            "batiment": "42",
            "escalier": "7",
            "etage": "1",
            "previsite": 0,
            "grand_compte": "1",
            "ws_first_connect_ok": null,
            "commandes_pro_adresses_traites_adresse": "City Hall Plaza,France",
            "commandes_pro_adresses_traites_adresse_complement": null,
            "commandes_pro_adresses_traites_coord_x": "2.35143767",
            "commandes_pro_adresses_traites_coord_y": "48.85659475",
            "commandes_pro_state_name": "Production DE Op\u00e9rationnel",
            "commandes_pro_state_id": "3"
        },
  ]
  ```
   ### Recherche a les Eligibilité Rendus :

  > en cas de recherche, utiliser la même route précedente avec les paramètres du "body" suivant
 
   *Example (body)* :

  ```json
  {
   "commandes_pro_state":"3",
   "contact":"0702558750",
   "contact_societe":"cj",
   "contact_tel":"ijdjd",
   "created_at":"10-02-2023",
   "date_creation_commande":"09-02-2023",
   "date_livraison_souhaitee":"04-01-2023",
   "grand_compte":"1",
   "id_commande_oc":"d",
   "jeton":"ee",
   "nro_name":"e"
 }
  ```
 
  ### Validation Eligibilité Rendus
   
   > Nous Validation  cette **Rendus** pour envoye on **OT Production**
   ![img__2_](uploads/48dfa945effc33fc6d556b99dab141f9/img__2_.jpg)
       
  | Route  | Method |
  |------ |-----|
  | api/v1/eligibilite/validation | POST |

  *Example (body)* :

   ```json
  {
   "commandes_pro_id" : 1948
  }
  ```