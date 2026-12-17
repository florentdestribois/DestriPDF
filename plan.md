# Plan — DestriPDF

## Objectif

Demande de Florent du 12 octobre 2026 : « un équivalent d'Adobe Acrobat » pour
modifier facilement du texte, poser des notes et surtout signer avec sa clé
numérique (certificat eIDAS sur clé USB, exigé pour les marchés publics). Le
logiciel doit être rapide, se charger vite, rester simple et logique.

## Périmètre

- Lecture interactive en mode Sélection. Suivre les liens internes vers leur
  destination et confirmer les adresses HTTP ou HTTPS dans une boîte de dialogue.
  Les outils d’édition restent prioritaires sur les liens.

Inclus :

- ouvrir un PDF (dialogue, glisser-déposer, ligne de commande, « Ouvrir avec »,
  fichiers récents), PDF protégé par mot de passe ;
- afficher vite : rendu à la demande des pages visibles, vignettes, zoom,
  ajustement largeur/page, recherche, sélection et copie du texte ;
- modifier le texte existant ligne par ligne (même position, police
  approchante, taille, couleur, gras, italique) ;
- ajouter du texte, des notes, surligner/souligner/barrer, dessiner à main
  levée, rectangle, ellipse, flèche, effacer une zone (caviardage réel) ;
- signature électronique PAdES avec le certificat de la clé (magasin Windows,
  code PIN saisi dans la fenêtre du fournisseur de la clé), visible ou
  invisible, image manuscrite facultative ; vérification des signatures à
  l'ouverture ;
- signature présentée comme dans Acrobat (nom à gauche, « Signature numérique
  de … » et date au format d'Acrobat à droite) et, comme Acrobat, état de
  révocation du certificat intégré au document (validation à long terme,
  « compatible LTV ») ; demande de Florent du 12 octobre après-midi ;
- signature manuscrite simple (image), signalée comme sans valeur électronique ;
- signature manuscrite et tampon en images (demande de Florent du 20 novembre
  2026) : deux images distinctes, tout format d'image accepté, enregistrées à la
  première utilisation, modifiables dans les Réglages, apposées d'un clic depuis
  la barre d'outils ;
- pages : pivoter, supprimer, déplacer, insérer depuis d'autres PDF ; plusieurs
  pages choisies (Ctrl+clic, Maj+clic, Ctrl+Maj+clic) déplacées ensemble par
  glisser, dans les vignettes comme dans la vue « Organiser » (toutes les pages
  en grille) ;
- assembler des PDF (demande de Florent du 4 novembre 2026) : bouton « Ajouter
  des PDF » (sélection multiple) ou glisser-déposer depuis l'Explorateur, à
  l'endroit montré entre deux pages ; nouveau document assemblé depuis l'accueil
  (bouton ou plusieurs PDF déposés), fichiers rangés par nom, un signet par
  fichier, jamais enregistré à la place d'une source ;
- convertir et assembler des images (demande de Florent du 9 novembre 2026) :
  JPG, PNG, TIFF multipage, BMP, GIF, JPEG 2000, WebP acceptés partout où un PDF
  l'est (ouvrir, ajouter, assembler, glisser-déposer) ; une image ouverte devient
  un nouveau PDF à enregistrer, jamais écrit à la place de l'image ;
- compresser un PDF (même demande) : trois niveaux (qualité élevée 300 ppp,
  équilibrée 150 ppp, taille minimale 100 ppp), taille estimée avant
  d'enregistrer, copie compressée dans un nouveau fichier ; refusée pour un
  document signé (ses signatures seraient invalidées) ;
- annuler/rétablir, enregistrer, enregistrer sous, imprimer ;
- imprimer par le pilote de l'imprimante, comme Acrobat : boîte Imprimer de
  DestriPDF (imprimante, pages, copies), « Préférences de l'imprimante »
  (fenêtre du pilote) ;
- choisir le papier A4 ou A3 et le recto verso (recto seul, bord long, bord
  court) des pages normales dans la boîte Imprimer, proposés d'après les
  réglages en cours du pilote (demande de Florent du 27 octobre 2026) ;
- imprimer en livret (demandes de Florent du 19 octobre, la dernière : « revoit
  complètement cette fonction afin de garantir que ça marche ») : feuilles
  composées par DestriPDF (deux pages par face, ordre du pliage), aperçu, A4 ou
  A3, envoyées comme un document Word recto verso (portrait, bord long, faces
  tournées par DestriPDF) ; jamais la fonction Livret de l'imprimante (papier
  « A4R » réclamé par la Canon), jamais le bord court en paysage (recto verso
  non appliqué par la Canon) ;
- exporter en JPG la page affichée ou toutes les pages (150 ou 300 ppp), telles
  qu'affichées (annotations, champs, signatures visibles) ;
- installateur Windows pour tous les utilisateurs du poste (Program Files,
  droits d'administrateur ; `/CURRENTUSER` pour les essais), entrée « Ouvrir
  avec ».

Exclus de cette version : OCR, formulaires XFA, édition de paragraphes avec
recomposition, horodatage par défaut (réglage facultatif), PAdES-LTA
(horodatage de document), lecteurs PKCS#11 hors magasin Windows.

## Architecture

- Python 3.12, serveur HTTP de la bibliothèque standard sur `127.0.0.1`,
  port aléatoire, jeton secret dans le chemin, contrôle `Host`/`Origin`.
- Fenêtre pywebview (Edge WebView2) ; mode navigateur `--serve` pour la
  recette. Démarrage surveillé (`startup.py`) : PATH hérité d'une autre
  application PyInstaller nettoyé ; sans fenêtre après 20 s, piles des fils
  d'exécution, relance unique dans un environnement nettoyé avec un dossier
  WebView2 de secours, sinon message et fin du processus.
- Moteur PDF : PyMuPDF (MuPDF). Document ouvert depuis la mémoire (le fichier
  d'origine n'est jamais verrouillé). Un verrou global sérialise MuPDF.
- Annuler/rétablir : instantanés complets du document après chaque opération,
  sous un budget mémoire (le journal MuPDF s'est montré incompatible avec
  plusieurs fonctions de PyMuPDF).
- Modification d'une ligne : l'unité modifiable est le segment (ligne MuPDF
  coupée aux écarts de plus de 0,9 corps : une cellule de tableau se modifie
  seule, l'alignement à droite d'une colonne de montants est détecté). Texte
  extrait du seul contenu de page (`fz_run_page_contents`), jamais des
  annotations ni des champs. Caviardage d'une bande centrée sur la ligne
  (texte seul, ni images ni tracés), contrôle que les segments voisins sont
  intacts (repli sur une bande plus fine), puis réécriture avec une police
  réduite aux glyphes utiles (fontTools) : police Windows du même nom, puis
  police de remplacement selon les attributs. Pages pivotées : écriture à plat
  puis rotation autour de l'origine.
- Enregistrement : réécriture complète et propre d'un document non signé ;
  document déjà signé : une seule mise à jour incrémentale contenant les seuls
  objets modifiés, pour préserver les signatures existantes.
- Signature : pyHanko (PAdES B-B, `ETSI.CAdES.detached`, SHA-256) avec un
  signataire qui délègue la signature brute à Windows (CryptoAPI/CNG par
  ctypes), chaîne de certification construite par Windows. Apparence visible
  dessinée par PyMuPDF (présentation d'Acrobat) puis importée par pyHanko.
- Validation à long terme : si le certificat publie un état de révocation,
  pyHanko le demande à l'autorité (OCSP/CRL, aiohttp) avant le PIN — un
  certificat révoqué est refusé — puis l'écrit dans le DSS par une seconde mise
  à jour. Autorité injoignable : signature sans LTV, un seul PIN. La
  vérification juge « LTV » une signature dont la chaîne se vérifie hors ligne
  avec le seul DSS, à la date de signature.
- Pages déplacées ensemble : `move_page` successifs (le `select()` de MuPDF
  retire le formulaire /AcroForm), ordre final contrôlé par les xref des pages,
  une seule étape d'annulation.
- Assemblage : sources toutes contrôlées avant la moindre modification (PDF
  lisible, sans mot de passe, au moins une page), insérées en une étape ;
  fichiers déposés envoyés bout à bout dans un seul corps (`sizes`, `names`),
  fichiers choisis dans le dialogue Windows lus par leur chemin. Document
  assemblé : nouveau, sans fichier, « à enregistrer » (jamais perdu sans
  question), signets par fichier comme Acrobat.
- Images : reconnues par leur signature (`image_kind`), converties par MuPDF
  (`convert_to_pdf` : orientation EXIF appliquée, JPEG gardé en DCT, masque de
  transparence) puis posées par `show_pdf_page` sur une page à la taille réelle
  si elle tient dans un A3, sinon réduite dans un A4 de même orientation.
  Conversion dans `_open_sources` (ajout, assemblage) et `AppState.open_bytes`
  (ouverture : document neuf sans fichier, dossier de l'image proposé).
- Compression : `pdf_rewrite_images` de MuPDF sur une copie de l'état courant ;
  images au-delà du seuil rééchantillonnées en bicubique à la résolution visée
  (la moyenne de MuPDF divise par puissances de 2 et laisse jusqu'au double),
  JPEG seulement si l'image devient plus petite, noir et blanc recompressé en
  G4 sans rééchantillonnage ; objets dédoublonnés et regroupés (`garbage=4`,
  flux d'objets) ; mot de passe conservé. Copie gardée en mémoire jusqu'à la
  modification suivante (estimation puis enregistrement sans recalcul).
- Images de l'utilisateur (`settings.USER_IMAGES`) : emplacements « signature »
  (`signature.png`, fichier d'avant conservé) et « tampon » (`tampon.png`) dans
  %APPDATA%\DestriPDF ; routes `api/user-image/(signature|tampon)` (GET, POST,
  DELETE), emplacement choisi par une liste fermée. Toute image reconnue par
  `image_kind` convertie en PNG par `user_image_png` sous `FITZ_LOCK` (EXIF
  appliqué, transparence conservée, 1600 px et 2 Mo au plus) ; fond blanc d'une
  image opaque rendu transparent si le réglage `image_white_transparent` est
  actif. Apposée en annotation Stamp (`stamp_image`, champ `slot`) : MuPDF réduit
  et centre l'image dans le cadre sans la déformer ; cadre par défaut aux
  proportions de l'image. Le cadre de la signature électronique n'emploie que
  l'image de signature.
- Annotations sur page pivotée : coordonnées échangées dans l'espace affiché ;
  quadrilatères de surlignage transformés coin par coin ; image de signature
  pré-tournée ; texte libre composé avec `rotate`.
- Interface : SPA vanilla (modules ES), charte DestriMix « Le Plan » (refonte
  du 15 novembre 2026, à l'image du plan B de DestriCenter) : fonds blanc et
  gris-bleu très clair, bleu foncé pour le texte et l'action, doré pour les
  filets, tout à plat, rayons de 3 px ; vocabulaire du plan (cote, repères,
  cartouche, crochet de sélection, état en un signe et deux mots) ; aucune
  phrase d'explication à l'écran (infobulles) ; mouvements de 140, 220 et
  360 ms, annulés si Windows réduit les animations ; thème sombre décliné du
  bleu foncé. Polices locales (Abhaya Libre 500, Roboto, Barlow Condensed 500),
  aucune ressource externe. Barre
  d'outils à libellés courts, pastille de navigation et de zoom en bas du
  document, barre d'options propre à l'outil actif. Sélection de pages
  partagée (`PageSelection`) par les vignettes et « Organiser » (`PageSorter` :
  clics, clavier, glisser HTML5 des pages, fichiers déposés à l'endroit montré).
- Impression (`printing.py`) : boîte Imprimer de l'interface ; préférences du
  pilote par `DocumentProperties` ; pages rendues par MuPDF et envoyées par GDI
  (`StretchDIBits`). La boîte d'impression de Windows n'est pas utilisée : sur
  Windows 11, `PrintDlgEx` ouvre une boîte moderne sans accès sûr au pilote.
  Papier (A4, A3 ordinaires, jamais tournés) et recto verso des pages normales
  imposés par le schéma d'impression comme pour le livret (`page_settings`,
  seuls les réglages qui diffèrent, puis relus ; refus → message) ;
  l'orientation reste celle du pilote.
- Livret (`booklet.py`) : faces composées en PDF (`show_pdf_page` d'une copie où
  annotations et champs sont intégrés par `bake`, rotation de la page
  compensée), une page PDF par face. Réglages d'un document Word recto verso :
  format ordinaire décrit en portrait (jamais un papier « tourné » A4R),
  `psk:Portrait`, `psk:TwoSidedLongEdge` (bord court seulement si le pilote
  n'a que lui), `psk:JobBindAllDocuments` et agrafage à `psk:None`, une page par
  feuille ; seuls ceux qui diffèrent sont changés par le schéma d'impression de
  Windows (System.Printing de .NET, déjà chargé par pywebview), puis tous relus.
  Chaque face est posée sur tout le papier (taille réelle, pli au milieu
  exact), tournée d'un quart de tour vers la gauche ; versos d'un demi-tour de
  plus en bord long (`backs_half_turn`), marge de composition au moins égale à
  la marge non imprimable du pilote.
- Recette et fumée : impression dans un fichier (`DESTRIPDF_TEST_PRINT_DIR`),
  jamais sur une imprimante.
- Recette : Edge sans fenêtre piloté par le protocole DevTools
  (`scripts\cdp.py`, `scripts\recette.ps1`), certificat de test en mémoire.
- Paquet : PyInstaller en mode dossier (démarrage rapide) et Inno Setup.
- Release : `scripts\release.ps1` ; chaque release GitHub `vX.Y.Z` porte son
  installateur, construit et vérifié par `build.ps1` (demande de Florent).

## Phases

1. Socle : document, rendu, texte, historique, serveur, sécurité HTTP.
2. Signature : magasin Windows, signataire pyHanko, apparence, vérification.
3. Interface : visionneuse, outils, panneaux, raccourcis, dialogues.
4. Recette : tests unitaires et HTTP, parcours réels dans un navigateur,
   mesures de démarrage.
5. Paquet : exécutable, installateur, « Ouvrir avec ».

## Critères d'acceptation

- Un clic ou une activation au clavier suit un lien interne sans modifier
  le PDF, y compris sur une page tournée. Le sommaire et les renvois du
  manuel SolidWorks fonctionnent. Annuler un lien web ne lance rien.
  Aucun script ou fichier lié au document ne doit être lancé.

- Un PDF de 60 pages s'affiche en moins de 2 s après le lancement ; la page
  visible apparaît avant le rendu des autres.
- Une ligne modifiée remplace exactement l'ancienne ; les lignes voisines, les
  images et les tracés restent intacts (test automatisé).
- Notes, surlignage, dessin et texte ajouté s'enregistrent comme annotations
  standard lisibles par Acrobat et Edge.
- Une signature produite avec un certificat dont la clé est gérée par Windows
  (CNG) est valide pour pyHanko (intégrité, couverture complète) ; une
  annulation de saisie du PIN produit un message clair sans fichier partiel.
- Signer un document déjà signé conserve la première signature valide.
- Le cadre visible reproduit la mise en page d'Acrobat : nom à gauche rempli au
  plus grand (coupé dans le mot si besoin), « Signature numérique de … » et
  « Date : AAAA.MM.JJ HH:MM:SS +HH'MM' » à droite remplis au plus grand, noir,
  Segoe UI ; comparé au cadre d'un PDF signé par Acrobat (mêmes retours à la
  ligne). Ni logo ni police d'Adobe (marque et licence d'Adobe).
- Comme Acrobat, une contresignature laisse la signature précédente « valide » ;
  une annotation, une valeur de champ ou une métadonnée modifiée ensuite la rend
  « à vérifier » en nommant le champ (tests). Une signature d'Acrobat (PKCS#7,
  état archivé dans la signature) est reconnue « LTV » comme dans Acrobat.
- Export JPG : une image par page à 150 ou 300 ppp, résolution inscrite dans le
  fichier, très grande page réduite et signalée (tests, recette).
- Impression : pages envoyées au pilote Windows (essai réel avec « Microsoft
  Print to PDF ») ; copies assemblées par le pilote ; page paysage tournée vers
  la gauche, page pivotée imprimée droite (tests, recette, fumée).
- Papier et recto verso : chaque format et chaque recto verso proposé par un
  pilote du poste (Canon comprise) accepté et relu tel quel ; A3 imprimé
  réellement en feuilles A3 par « Microsoft Print to PDF » ; boîte Imprimer
  ouverte sur les réglages en cours (Canon : A4, bord long) (tests, recette).
- Livret : pour 8 pages, faces (8|1), (2|7), (6|3), (4|5) ; chaque page une
  seule fois ; reliure à droite inversée ; imprimé réellement par un pilote
  Windows, chaque page reconnue à sa place et droite ; versos retournés sur
  demande ; réglages du livret acceptés et relus sur chaque pilote du poste,
  Canon comprise, sans jamais `psk:Booklet` ni papier tourné ; sur la Canon,
  ticket du livret identique à celui d'une impression normale ; feuille
  simulée (recto, verso selon la définition du retournement, lecture autour du
  pli) lue juste pour 4 et 8 pages, et fausse si le demi-tour des versos manque
  (tests, recette, fumée de l'exécutable figé).
- Plusieurs pages choisies se déplacent ensemble, dans l'ordre du document, en
  une étape d'annulation ; formulaire, annotations, liens et signets suivent
  leurs pages (tests, recette par vrai glisser-déposer).
- Plusieurs PDF ajoutés ou assemblés en une étape, à l'endroit du dépôt ; un
  fichier illisible ou protégé refuse tout l'ajout sans rien modifier ; un
  document assemblé n'est jamais perdu sans question et ne remplace jamais une
  source (tests, recette, fumée).
- Images : une page par image (TIFF multipage compris), orientation de l'appareil
  photo appliquée, JPEG non recompressé, transparence conservée, scan à sa taille
  réelle, photo réduite dans un A4 ; une image illisible refuse tout l'ajout ;
  l'image ouverte n'est jamais remplacée (tests, recette, fumée).
- Compression : texte, annotations, champs et mot de passe conservés, images à
  la résolution du niveau, document ouvert intact ; refus pour un document signé
  ou sans gain (tests, recette, fumée).
- Signature et tampon : deux images indépendantes (supprimer l'une garde
  l'autre) ; JPEG, PNG, TIFF acceptés et stockés en PNG, fichier illisible ou trop
  gros refusé ; première utilisation : enregistrement demandé (dessin ou image
  pour la signature, image pour le tampon) ; tampon carré posé carré, droit sur
  une page pivotée ; Réglages : remplacer, supprimer (tests, recette).
- Aucune release GitHub sans son installateur vérifié (`scripts\release.ps1`).
- Jamais d'instance sans fenêtre : fenêtre absente après 20 s → relance unique,
  puis message et fin (tests, recette `surveillance_demarrage.py` sur
  l'exécutable figé) ; démarrage journalisé avec le programme lanceur.
- Avec une autorité qui publie ses listes de révocation, le document signé
  contient leur état et la chaîne se vérifie hors ligne ; autorité injoignable :
  signature sans LTV après un seul PIN ; certificat révoqué : refus sans PIN
  (tests, et test de fumée de l'exécutable figé avec autorité simulée).
- Annuler/rétablir couvre toutes les opérations de modification.
- Aucune requête externe hors du moment de signer (état de révocation auprès
  de l'autorité du certificat, horodatage réglé) ; API inaccessible sans jeton
  ou avec un `Host` étranger.
