ÉLÉGANCE TISSU — site statique + panneau client /admin (Decap CMS)
====================================================================

STRUCTURE DES DOSSIERS / هيكل الملفات
--------------------------------------
index.html            Site principal en FRANÇAIS (langue par défaut à l'ouverture)
ar.html               Site en ARABE (bouton de langue en haut)
fr.html               Simple redirection vers index.html (anciens liens)
admin/index.html      Page du panneau de gestion (https://votre-site/admin) — Decap CMS + Netlify Identity
admin/config.yml      Champs modifiables dans le panneau (backend git-gateway, branch main)
data/content.json     Les données lues par le site (photos, horaires, occasions, contact)
                      -> les mêmes valeurs par défaut sont aussi intégrées dans index.html / ar.html
                         (le site s'affiche complet immédiatement, même si le fichier est lent à charger)
images/               Photos du design (hero, services, logo...) — ne pas toucher depuis le panneau
images/uploads/       Photos de la galerie et des tissus + photos envoyées depuis le panneau
fonts/                Polices locales (Montserrat, IBM Plex Sans Arabic)
_headers              Cache et sécurité Netlify (data/ et admin/ jamais mis en cache)
robots.txt            Interdit l'indexation de /admin
README.txt            Ce fichier

CE QUE LE CLIENT PEUT MODIFIER (uniquement ceci) / ما يمكن للزبون تعديله
-------------------------------------------------------------------------
1) Photos du magasin et réalisations (01)  : ajouter / supprimer / réordonner / remplacer
2) Photos des tissus (02 Nos Tissus)       : ajouter / supprimer / réordonner / remplacer
3) Horaires : ouverture, fermeture, jour(s) de fermeture -> le badge « Ouvert / Fermé » du haut du site
   et le tableau d'horaires se mettent à jour tout seuls (heure du Maroc)
4) Message du vendredi (activer/désactiver + textes FR/AR) et occasions / jours fériés
   (ajouter, modifier, désactiver ; dates MM-JJ chaque année ou AAAA-MM-JJ précise)
5) Contact : téléphone affiché, numéro WhatsApp, lien Google Maps (tous les boutons du site suivent)
Le design, les textes des services, l'ordre des sections et le formulaire de devis ne sont PAS modifiables
depuis le panneau (le client ne peut pas casser la mise en page).

MISE EN LIGNE : GitHub -> Netlify / النشر
------------------------------------------
1. Créer un dépôt GitHub et y envoyer TOUT le contenu de ce dossier (branche « main »).
2. Netlify > Add new site > Import from Git > choisir le dépôt.
   Build command : (vide)    Publish directory : /   (racine)
3. Netlify > Site configuration > Identity > Enable Identity.
   - Registration preferences : « Invite only »
   - Services > Git Gateway > Enable Git Gateway
4. Identity > Invite users : inviter l'e-mail du client. Il clique sur le lien reçu, choisit son mot de passe,
   puis travaille sur https://www.elegancetissu.ma/admin
5. Chaque « Publier » dans le panneau crée un commit sur GitHub ; Netlify republie le site en ~1 minute.
6. Domaine : Domain management > Add custom domain > www.elegancetissu.ma

NOTES
-----
- Photos : largeur conseillée 900 à 1400 px, JPG, moins de 400 Ko si possible (site plus rapide).
- Les fêtes religieuses dépendent de l'observation de la lune : vérifier les dates chaque année
  (section « Occasions et jours fériés » du panneau).
- Les liens WhatsApp / appel / Maps des boutons du site sont mis à jour par le fichier data/content.json.
  Le formulaire de devis et la visionneuse de photos utilisent aussi le numéro WhatsApp du panneau.
- Test en local : ouvrir un petit serveur dans ce dossier (ex. « python3 -m http.server ») ; ouvrir index.html
  directement par double-clic fonctionne aussi, mais la lecture de data/content.json nécessite un serveur.
- Cartes « Nos services » (9) : images/svc-villa, svc-apt, svc-tissus, svc-romi, svc-rideaux, svc-baldi,
  svc-dressing, svc-tv, svc-chambre .jpg (800x1000, ratio 4:5 identique).
