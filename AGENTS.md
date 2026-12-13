# DestriPDF — consignes communes

Sous Windows, `destripdf/app.py` lance pywebview (Edge WebView2),
`server.py` sert la SPA vanilla et `document.py` gère le PDF.
Environnement Python 3.12 et architecture dans `README.md`.

## Partir du parcours concerné

Avant le code, lire `plan.md` (périmètre, architecture, critères) et
`task.md` (avancement). Suivre l’action de `destripdf/static/js/` à sa route
puis au moteur PDF. Après le code, synchroniser les deux fichiers avec
les validations et la suite avant de conclure.

## Préserver le document

- Tout appel MuPDF passe sous `document.FITZ_LOCK`, même dans `signing/pades.py`.
  Ouvrir en mémoire sans verrouiller la source. Écrire via `document.atomic_write`.
- PDF déjà signé → une seule mise à jour incrémentale avec
  `PdfSession._incremental_bytes`. Aucune réécriture complète.
- Annuler et rétablir par instantanés de `History`. Proscrire `journal_*`.
  Pour le texte modifiable, `_contents_textpage` exclut annotations et champs.
  Préserver les lignes voisines, images et tracés.
- Assemblage et images → refuser le lot entier si un élément est illisible,
  garder les sources intactes. Compression → refuser un PDF signé ou sans gain.

## Signature et confidentialité

- La clé privée reste chez le fournisseur. Seul `wincert.CertStore.sign_digest`
  signe, avec saisie du PIN dans la fenêtre du fournisseur.
- Réseau uniquement à la signature pour OCSP/CRL aux adresses de la chaîne
  (`sign_ltv` actif par défaut) et l’horodatage TSA réglé par l’utilisateur.
  Certificat révoqué → refus avant PIN. État de révocation indisponible avant
  signature → signer sans LTV. Jamais de deuxième PIN. En cas d’annulation,
  expliquer l’arrêt sans laisser de fichier partiel.
- En développement, ne jamais lire, afficher ni exporter les clés ou certificats
  de l’utilisateur. Simuler localement certificats, révocation et horodatage.
  La recette substitue un PFX de test au magasin Windows (`DESTRIPDF_TEST_PFX`).

## Serveur et interface

- Écouter sur `127.0.0.1` avec jeton dans le chemin et contrôle de `Host`.
  Toute mutation contrôle `X-DestriPDF` et `Origin`. Tester succès et refus
  de chaque nouvelle route. Conserver la CSP stricte, sans script ni style
  en ligne, sans ressource externe. Afficher les données du PDF par
  `textContent`, jamais par `innerHTML`.
- DestriMix « Le Plan » pour toute production visuelle. Consulter le README
  publié de la charte. Reprendre les jetons de `static/app.css`, aplats bleu
  foncé et doré, rayons de 3 px, repères, `ui.cote`, `ui.cartouche`, `ui.etat`.
  Explications en infobulle `data-tip` uniquement. Utiliser `ui.modal`,
  jamais `window.alert` ou `window.confirm`.
- Dans `startup.py`, une fenêtre absente après le délai déclenche le relevé
  des piles et une seule relance (environnement nettoyé, dossier WebView2 de
  secours). En cas d’échec, afficher un message et terminer le processus.

## Vérifier et livrer

- Cibler la régression dans `tests/`, puis exécuter
  `.venv\Scripts\python.exe -m pytest tests -q -p no:cacheprovider`.
- Interface → `.\scripts\recette.ps1` dans Edge sans fenêtre. Examiner les
  captures dans `recette_output\` de 1024×680 à 1920×1080.
- Paquet → `.\build.ps1` (tests, exécutable figé, test de fumée, installateur).
  Rapporter commandes, résultats, échecs et limites.
- Branche, commit, push, tag et publication exigent une demande explicite.
  Pour publier, aligner `destripdf/__init__.py`, `installer.iss` et
  `build_version.txt`. Sur `main` propre, utiliser uniquement
  `.\scripts\release.ps1 -Publish` pour joindre l’installateur vérifié à
  la release GitHub `vX.Y.Z`.
