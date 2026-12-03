---
id: PC-PRO-ORD-001
titre: 'Procédure de réception, transmission et exécution des ordres'
type: Procédure
domaine: Marchés
version: '0.9'
statut: Projet
confidentialite: Interne
proprietaire: Directeur Général
redige_par: Directeur des Marchés de Capitaux
verifie_par: Responsable de la conformité et du contrôle interne (RCCI)
approuve_par: Directeur Général
date_approbation: null
date_effet: null
prochaine_revue: 12 mois après adoption
diffusion: 'Direction Générale, Direction des Marchés de Capitaux, Direction Commerciale, opérations (desk), RCCI'
public: false
resume: 'Le chemin d''un ordre, de l''intention du client à l''avis d''opéré — signature, couverture, vérifications, transmission à la BVMAC, au spécialiste en valeurs du Trésor ou à la société de gestion, exécution, affectation, règlement-livraison — avec les règles propres à chaque marché, les annulations, les erreurs et les contrôles.'
references:
  - ref: RG-COSUMAF-2023
    articles: 'Obligations des intermédiaires dans la réception et la transmission des ordres, primauté de l''intérêt du client'
  - ref: BVMAC-RM
    articles: 'Réception, horodatage et transmission des ordres par les membres du marché'
  - ref: BVMAC-AVIS-057-2023
    articles: Cotation journalière au fixing
  - ref: BVMAC-AVIS-058-2023
    articles: Introduction de l'ordre au marché
  - ref: BVMAC-INST-02
    articles: Seuils de variation et paramètres de négociation
  - ref: DC-RG
    articles: Règlement-livraison et inscription en compte
  - ref: REG-02-24
    articles: Surveillance des opérations et paiements
  - ref: OICV-PRINCIPES
    articles: 'Bonne pratique internationale : traitement équitable des ordres des clients'
historique:
  - version: '0.9'
    date: '2026-12-03'
    objet: mineur
    par: RCCI
  - version: '0.9'
    date: '2026-10-20'
    objet: 'Mise en forme : dates d''adoption et signatures reportées dans la fiche de maîtrise documentaire'
    par: RCCI
  - version: '0.9'
    date: '2026-10-19'
    objet: 'Projet initial, aligné sur les parcours d''ordres du Guichet et sur la Politique de meilleure exécution'
    par: Directeur des Marchés de Capitaux
notes_redaction:
  - 'La procédure met en œuvre la Politique de meilleure exécution (PC-POL-EXE-001), dont elle reprend les heures limites (Annexe [[annexe:PC-POL-EXE-001/A1]] de la politique) sans les répéter.'
  - 'Dans le Guichet, le parcours « Achat secondaire » indique que le desk « passe l''ordre à la société de bourse ». Purpose Capital étant membre de la BVMAC, elle transmet elle-même l''ordre au marché : corriger le libellé du Guichet.'
  - 'Confirmer avec la BVMAC l''heure de clôture de la pré-ouverture et les modalités de saisie des ordres par les membres, puis compléter l''annexe [[annexe:PC-POL-EXE-001/A1]] de la Politique de meilleure exécution.'
  - 'Le Code de bonne conduite (article 33) n''admet que des canaux enregistrés. La Société n''enregistre pas aujourd''hui ses lignes téléphoniques : tant que ce n''est pas le cas, un ordre ne peut être reçu par téléphone qu''en mode dégradé, selon le Plan de continuité d''activité.'
---

## Titre I — Dispositions générales

### Article 1 — Objet

La présente procédure décrit ce que fait Purpose Capital S.A. (la « Société ») entre le moment où un client exprime une intention d'investir ou de vendre et celui où il reçoit l'avis d'opéré : qui fait quoi, dans quel ordre, avec quels contrôles et quelles preuves.

Elle met en œuvre la Politique de meilleure exécution des ordres (PC-POL-EXE-001), le Code de bonne conduite et la convention d'ouverture de compte-titres (PC-CTR-004).

### Article 2 — Champ d'application

La procédure couvre :

- les **titres cotés à la BVMAC** : actions et obligations, à l'achat et à la vente ;
- les **titres publics** de la CEMAC : souscription aux adjudications et achat ou vente sur le marché secondaire, par l'intermédiaire d'un spécialiste en valeurs du Trésor (SVT) ;
- les **émissions par appel public à l'épargne** ;
- les **parts d'organismes de placement collectif** : souscription et rachat.

Elle s'applique aux ordres reçus par le Guichet comme aux ordres reçus en agence.

### Article 3 — Qui fait quoi

| Fonction | Rôle |
| --- | --- |
| Chargé de clientèle | Reçoit les intentions en agence ; informe le client ; ne transmet jamais lui-même un ordre au marché |
| Desk (opérations) | Confirme les intentions, vérifie les ordres, transmet, suit l'exécution et le règlement, émet les avis. Fonction tenue par le Directeur Général tant qu'aucun responsable des opérations n'est nommé |
| Directeur des Marchés de Capitaux | Saisit ou supervise la saisie des ordres sur la plateforme de la BVMAC ; sollicite les cotations des SVT ; arbitre les cas difficiles d'exécution |
| RCCI | Contrôle la qualité d'exécution, les erreurs et le respect de la procédure ; traite les alertes LBC/FT |

### Article 4 — Les règles de base

1. **Une intention n'est pas un ordre.** Elle n'engage ni le client ni la Société, et n'appelle aucun versement.
2. **Un ordre naît de la signature du client** : dans son espace du Guichet (code à usage unique, clef d'accès ou code de l'appareil), ou sur un bulletin signé en agence.
3. **L'argent ne précède jamais l'ordre** : il l'accompagne ou le suit, avec la référence de l'ordre, et vient d'un compte au nom du client.
4. **Seul le client donne ses ordres**, ou ses représentants déclarés au dossier. Aucune procuration n'est acceptée.
5. **Premier reçu, premier transmis.** Aucun ordre n'est retardé au profit d'un autre, ni d'un ordre pour compte propre ou d'un collaborateur.
6. **Seuls les canaux enregistrés** sont admis : Guichet, bulletin papier signé, messagerie professionnelle archivée. Les messageries personnelles sont exclues.

## Titre II — Réception de l'ordre

### Article 5 — De l'intention à l'ordre signé

1. **Intention** : le client indique dans le Guichet, ou au chargé de clientèle, ce qu'il souhaite : titre, sens, montant ou quantité, prix limite éventuel, durée de validité.
2. **Confirmation** : le desk vérifie l'intention (article 7) et la confirme dans l'heure ouvrée, ou rappelle le client si un point doit être précisé. Le Guichet produit alors le bulletin d'ordre et, pour un achat, l'appel de fonds.
3. **Signature** : le client signe le bulletin. Lorsque le prix n'est pas connu à la signature, il signe un **montant maximum** que la Société ne dépassera jamais.
4. **Couverture** : pour un achat ou une souscription, le client règle immédiatement par un moyen de paiement authentifié, ou vire les fonds avec la référence de l'ordre (article 8). Pour une vente, le desk vérifie que les titres sont disponibles et libres.

L'ordre est **horodaté** à sa signature. C'est cet horodatage qui fixe son rang.

### Article 6 — Contenu d'un ordre

Tout ordre mentionne au minimum : le client et son numéro de compte, le titre (nom et code), le sens, la quantité ou le montant, le type d'ordre (à cours limité ou au marché) et la limite, la durée de validité, la date et l'heure de signature. Pour une vente de titres publics ou d'obligations, il porte l'attestation du client que les titres sont libres. Le modèle de bulletin papier figure à l'annexe [[annexe:A2]].

### Article 7 — Vérifications avant acceptation

Avant d'accepter un ordre, le desk vérifie, au moyen de la liste de l'annexe [[annexe:A1]] :

- que le **dossier du client est approuvé, à jour**, et que la convention en vigueur a été acceptée ;
- que le client n'est ni bloqué, ni concerné par une alerte de filtrage ;
- que l'ordre est **cohérent** : sens, quantité, limite, titre ; un ordre manifestement erroné est confirmé auprès du client avant transmission ;
- que l'opération est **en rapport avec le profil** du client ; sinon, le client est informé du décalage, l'information est tracée, et une opération inhabituelle est signalée au RCCI ;
- pour un ordre au marché sur la BVMAC, que le client a été informé du risque d'exécution à un cours éloigné du dernier cours ;
- pour une indivision, que le plafond de 25 000 000 FCFA de nominal n'est pas dépassé ;
- pour un ordre de taille significative au regard de la liquidité du titre, que le fractionnement sur plusieurs séances a été proposé.

### Article 8 — Couverture et fonds

Un ordre n'est transmis que **signé et couvert** :

- les fonds sont reçus sur le compte de règlement ségrégué de la Société, depuis un compte au nom du client, avec la référence de l'ordre ; un versement venant d'un tiers est refusé et restitué ;
- le desk rapproche chaque versement de l'ordre qu'il couvre ; un versement sans référence est mis en attente et le client est contacté ;
- le client peut utiliser la provision qu'il a constituée sur son compte de règlement ; il n'y est jamais obligé ;
- si les fonds ne sont pas reçus avant l'heure limite de l'opération, l'ordre devient caduc ; le client en est informé.

Aucun paiement en espèces n'est accepté.

## Titre III — Transmission et exécution

### Article 9 — Titres cotés à la BVMAC

La Société est membre de la BVMAC et transmet elle-même les ordres au marché.

1. Les ordres signés et couverts avant l'**heure limite interne** fixée à l'annexe [[annexe:PC-POL-EXE-001/A1]] de la Politique de meilleure exécution sont saisis pour la séance du jour ; les autres, pour la séance suivante.
2. Ils sont saisis dans l'**ordre chronologique** de leur horodatage. Le Directeur des Marchés de Capitaux, ou son suppléant habilité, saisit l'ordre ; une seconde personne vérifie la saisie avant la clôture de la pré-ouverture lorsque l'effectif le permet, sinon le jour même.
3. Après la séance, le desk récupère les résultats du fixing : exécution totale, partielle ou nulle.
4. Un ordre non exécuté reste sur le carnet jusqu'à la fin de sa validité, puis le client en est informé.

### Article 10 — Adjudications de titres publics

1. Le desk publie dans le Guichet l'adjudication à venir, d'après le calendrier d'émission, avec l'heure limite de réception des ordres de la Société.
2. Les clients signent leur bulletin de souscription et versent les fonds avant cette heure limite.
3. Le desk regroupe les souscriptions dans un **bordereau unique de soumission** adressé au SVT, qui reprend chaque client et son montant, et le transmet avant l'heure limite du SVT.
4. À la publication des résultats, le desk affecte les titres selon les règles de l'adjudication et la Politique de meilleure exécution. Les sommes non employées redeviennent disponibles dès le résultat connu.
5. Chaque client reçoit un avis d'allocation ou de non-allocation.

### Article 11 — Titres publics sur le marché secondaire

Pour chaque ordre, le desk sollicite des cotations auprès d'au moins deux SVT, trois pour un ordre de taille significative, les compare en rendement et en prix, frais inclus, et retient la meilleure cotation exécutable. Il consigne les cotations reçues, l'heure et le motif du choix sur la fiche de mise en concurrence (Annexe [[annexe:PC-POL-EXE-001/A4]] de la Politique de meilleure exécution). Si une seule cotation est disponible, le client en est informé avant exécution.

### Article 12 — Émissions par appel public à l'épargne

Les souscriptions sont transmises au chef de file pendant la période de souscription, sans délai ni modification. Si la Société est elle-même arrangeur ou membre du syndicat de placement, la Politique de gestion des conflits d'intérêts s'applique : les ordres des clients ne sont jamais servis après ceux de la Société ou de ses collaborateurs.

### Article 13 — Parts d'organismes de placement collectif

Le desk regroupe les ordres par société de gestion et les transmet avant l'**heure de centralisation** fixée par le prospectus du fonds, pour une exécution sur la première valeur liquidative possible. Les parts sont inscrites au nom du client au registre du fonds. La société de gestion confirme le nombre de parts et la valeur liquidative.

### Article 14 — Groupage et affectation

Les ordres de plusieurs clients sur un même titre et dans le même sens peuvent être transmis ensemble lorsque cela n'est défavorable à aucun d'eux. En cas d'exécution partielle, les titres sont affectés **au prorata** des quantités demandées, les rompus étant attribués dans l'ordre chronologique. L'affectation est faite avant de connaître le cours obtenu par chacun et ne peut être modifiée ensuite. Un ordre pour compte propre ou d'un collaborateur n'est jamais groupé avec un ordre de client.

## Titre IV — Après l'exécution

### Article 15 — Avis d'opéré

Le client reçoit un **avis d'opéré** au plus tard le jour ouvré suivant l'exécution : date et heure, lieu, titre, sens, quantité, cours ou valeur liquidative, coupon couru, détail des frais, montant net. Un ordre non exécuté à l'expiration de sa validité, ou non servi, fait l'objet d'un avis.

### Article 16 — Règlement-livraison et rapprochement

Le desk suit le règlement-livraison auprès du Dépositaire central, du SVT ou de la société de gestion. À la date de règlement, il vérifie que les titres sont inscrits au nom du client et que les espèces ont été débitées ou créditées, puis le mouvement est porté au journal des espèces du client. Chaque jour, il rapproche les ordres, les exécutions et les règlements au moyen de l'annexe [[annexe:A4]]. Tout écart est traité comme un incident.

### Article 17 — Modification et annulation

Le client peut modifier ou annuler son ordre **tant qu'il n'a pas été transmis**. Une fois transmis, l'ordre est irrévocable ; le desk tente une annulation sur le marché lorsque les règles le permettent, sans garantie de résultat. Toute modification ou annulation est horodatée et confirmée au client par écrit.

### Article 18 — Erreurs

Une erreur imputable à la Société (sens, quantité, titre, compte, délai) est corrigée dès sa détection, sans frais ni perte pour le client. Un gain éventuel lui revient. L'erreur est déclarée au RCCI dans les 24 heures sur la fiche d'incident de la Politique de gestion des risques, et analysée pour éviter qu'elle se reproduise.

### Article 19 — Réclamations

Une réclamation sur un ordre reçoit un accusé de réception sous deux jours ouvrés et une réponse sous trente jours, selon la procédure de traitement des réclamations.

## Titre V — Contrôle et conservation

### Article 20 — Registre des ordres

Le Guichet tient le registre de tous les ordres : horodatage de l'intention, de la signature, de la couverture, de la transmission et de l'exécution, auteur de chaque étape, documents produits. Les bulletins papier sont saisis le jour même et classés. En cas d'indisponibilité du Guichet, le registre de secours du Plan de continuité d'activité est utilisé.

### Article 21 — Contrôles

| Niveau | Qui | Quoi | Quand |
| --- | --- | --- | --- |
| Premier niveau | Desk (chargé des opérations) | Liste de vérification de l'annexe [[annexe:A1]] avant chaque transmission | À chaque ordre |
| Premier niveau | Desk (chargé des opérations) | Rapprochement des ordres, exécutions et règlements (Annexe [[annexe:A4]]) | Chaque jour |
| Second niveau | RCCI | Concordance ordre signé, ordre transmis, avis d'opéré sur un échantillon | Chaque mois |
| Second niveau | RCCI | Qualité d'exécution selon la grille de la Politique de meilleure exécution : délais, ordre chronologique, mise en concurrence des SVT, erreurs, réclamations | Chaque trimestre |

### Article 22 — Conservation

Les bulletins, signatures, preuves de paiement, bordereaux, cotations, avis et enregistrements sont conservés **dix ans**.

### Article 23 — Entrée en vigueur

La présente procédure entre en vigueur à la date de son approbation, indiquée dans la fiche de maîtrise documentaire. Elle est revue chaque année et à chaque changement des règles de marché.
