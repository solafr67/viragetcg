# Virage TCG : guide d'installation et d'entretien

## 1. Les fichiers à mettre en ligne

```
index.html            le jeu complet (apparence, cartes, jeu, mode en ligne)
admin.html            la page d'administration (réservée aux comptes admin)
legal.html            mentions légales, confidentialité, conditions d'utilisation
favicon.svg, apple-touch-icon.png, icon-192.png, icon-512.png   les icônes
og.png, site.webmanifest                                       l'aperçu de partage et l'installation sur téléphone
sw.js, offline.html, badge-72.png, icon-maskable-512.png       l'appli installable et les notifications
assets/credits.js     tes crédits photo (déjà chez toi)
assets/players/       tes photos de joueurs (déjà chez toi)
```

Les fichiers `.sql`, `supabase-fonction-push.ts` et ce guide ne sont pas à mettre en ligne : ils servent seulement à Supabase.

Le site doit être servi en **https** (Netlify, Cloudflare Pages ou GitHub Pages le font gratuitement). Un compte est obligatoire pour jouer : à l'arrivée, un écran demande de s'inscrire ou de se connecter. Il faut donc que Supabase soit joignable.

## 2. Supabase : les scripts

Dans **SQL Editor**, colle chaque script en entier puis clique sur **Run** :

1. `supabase.sql` : comptes, profils et classement (une seule fois).
2. `supabase-securite.sql` : le serveur de jeu complet. **Relance-le à chaque nouvelle version** que je te donne : il met à jour les fonctions et les cartes sans effacer les parties.

`supabase-echanges.sql` n'est plus nécessaire : le script de sécurité le remplace.

`supabase-patch-31.sql` n'est plus nécessaire : sa fonction (« Qui possède cette carte ? ») est maintenant dans `supabase-securite.sql`.

## 3. Supabase : les réglages

**Authentication → URL Configuration**
- *Site URL* : l'adresse de ton jeu, par exemple `https://virage-tcg.netlify.app`.
- *Redirect URLs* : ajoute la même adresse suivie de `/**`.

**Authentication → Sign In / Providers → Email**
- Laisse **Confirm email** activé. C'est la première protection contre les comptes créés en série.

**Captcha anti-robots (recommandé dès que le jeu est public)**
1. Crée un widget *Turnstile* gratuit sur le tableau de bord Cloudflare (Turnstile → Add widget), avec le domaine de ton jeu.
2. Dans Supabase : **Authentication → Attack Protection** → active *Captcha protection*, choisis *Turnstile*, colle la **clé secrète**.
3. Dans `index.html`, cherche `const CAPTCHA_SITEKEY='';` (Ctrl+F) et colle la **clé de site** entre les apostrophes.

Fais les deux dernières étapes en même temps : si Supabase exige un captcha que le jeu n'envoie pas, plus personne ne peut se connecter.

## 4. Devenir administrateur

Une fois ton compte créé dans le jeu, exécute dans SQL Editor (avec ton adresse) :

```sql
insert into public.admins (user_id)
select id from auth.users where email = 'ton-adresse@exemple.fr';
```

Un bouton **Administration** apparaît alors dans ton profil. La page permet de :
- voir l'économie (pièces créées et détruites sur 7 jours) ;
- chercher un joueur par pseudo ou e-mail, voir son journal de pièces et ses partenaires d'échange (utile pour repérer des comptes multiples) ;
- ajuster ses pièces avec un motif (le joueur le voit) ;
- suspendre ou réactiver son compte.
- voir qui possède une carte (rubrique « Qui possède cette carte ? ») : toutes ses versions (normale et équipe de la semaine), le nombre d'exemplaires de chaque joueur, s'il l'aligne dans son onze, s'il l'a en favorite et s'il en a en vente. Touche un pseudo pour ouvrir sa fiche. Une carte en vente ou en échange n'apparaît plus chez son vendeur.

## 5. Sauvegardes

Le plan gratuit de Supabase ne garde pas de sauvegardes que tu peux restaurer toi-même, et met en pause un projet resté inactif une semaine (vérifie ces deux points sur ta page de facturation, ils peuvent changer). Une sauvegarde par semaine suffit au début :

1. Installe PostgreSQL (pour l'outil `pg_dump`) ou la Supabase CLI.
2. Récupère la chaîne de connexion : bouton **Connect** en haut du tableau de bord, onglet *Session pooler*, avec ton mot de passe de base.
3. Lance :
   ```
   pg_dump "COLLE-ICI-LA-CHAINE" --schema=public --schema=auth -Fc -f virage-2026-11-11.dump
   ```
   Avec la CLI : `supabase db dump --db-url "COLLE-ICI-LA-CHAINE" -f virage.sql`.

Garde ces fichiers hors de ton ordinateur (clé USB, cloud). Ils contiennent les e-mails des joueurs : ne les partage pas.

## 6. Réglages de l'économie

Ils sont regroupés dans la fonction `v_cfg` de `supabase-securite.sql` :

| Réglage | Valeur | Rôle |
|---|---|---|
| `bank_cap` | 4000 | pièces maximum par jour en vente rapide |
| `tax` | 0.10 | taxe sur les ventes et les pièces échangées entre joueurs |
| `max_listings` | 10 | annonces en cours par joueur |
| `max_trades` | 5 | offres d'échange ouvertes par joueur |
| `match_cap` | 15 | matchs contre les clubs récompensés par jour |
| `match_cooldown` | 6 | secondes minimum entre deux matchs |
| `pvp_cap` / `pvp_same` | 10 / 3 | matchs entre joueurs récompensés par jour / contre le même joueur |
| `trade_min_level` / `trade_min_days` | 5 / 0 | niveau et ancienneté (en jours, 0 = aucune) requis pour vendre et échanger |

**Départ et niveaux.** Un nouveau compte commence avec 0 pièce et 10 boosters gratuits. Passer du niveau L au niveau L+1 demande 150 × L XP (niveau 5 = 1 500 XP, niveau 10 = 6 750 XP). Atteindre le niveau L rapporte 50 × L pièces (1 000 maximum). XP gagnée : nouvelle carte 10, doublon d'un booster payant 3, victoire 20, nul ou défaite 5, achat dans l’offre du jour 10. Ces valeurs sont dans `g_xp`, `v_level`, `open_pack` et `play_match`.

**Cadeau du jour.** Série de 7 jours : 100, 150, 200, 250, 300, 400 puis 500 pièces et une carte Épique. Un jour manqué remet la série à 1 (fonction `claim_daily`).

**Taux des boosters (par booster).** La rareté se tire une fois par booster : c'est celle de la meilleure carte (la 5e). Booster Monde (ancien « Europe », 500 pièces) et boosters de championnat : Commune 35 %, Peu commune 35 %, Rare 20 %, Épique 7 %, Légendaire 2,5 %, Mythique 0,5 %. Les 4 autres cartes sont de rareté égale ou inférieure, tirées avec les poids habituels (50/30/13/5/1,7/0,3) limités à cette rareté. Booster Élite : meilleure carte Rare ou mieux (mêmes proportions au-delà). Booster Légendes : meilleure carte Épique ou mieux, les 4 autres Rares ou mieux. Booster TOTY : meilleure carte Épique ou mieux. Garanties inchangées : Épique ou mieux après 9 boosters sans Épique, Mythique au 200e sans Mythique. La carte spéciale éventuelle (TOTY, joueur du mois, semaine) remplace la 4e carte. Réglages : `g_pack_roll` et `g_roll_in` dans `supabase-securite.sql`, `PACKP` dans `index.html`.

**Boutique.** Les boosters sont rangés en onglets : *Gratuits* (pack du jour et stock de boosters Monde gratuits, avec une pastille), *Événements* (équipe de l'année, joueurs du mois, équipe de la semaine ; visible seulement quand il y en a un), *Championnats* (les 10 boosters à 750 pièces) et *Classiques* (Collection, Monde, Élite, Légendes). Fonction `boDraw` dans `index.html`, dessin des boosters dans `packHTML`.

**Bandeau « à la une ».** En haut de la boutique, un bandeau défile toutes les 7 secondes (`HE_MS` dans `index.html`) : annonce libre, équipe de l'année, pack du jour (tant qu'il n'est pas ouvert), pronostics (tant qu'il reste des matchs à pronostiquer), équipe de la semaine, joueurs du mois. Chaque diapo n'apparaît que si l'événement est en cours ; sans rien à montrer, le bandeau disparaît. Il s'arrête au survol, au clavier et pendant l'ouverture d'un booster ; on peut glisser au doigt ou toucher les traits. Diapos dans `heSlides`. La diapo Pronostics montre la plus belle affiche des 7 prochains jours que le joueur n'a pas encore pronostiquée (d'abord les matchs avec cotes, puis la force des deux clubs, bonus Ligue des champions) : `g_prono_top`.

**Annonce du bandeau.** Dans `admin.html`, panneau « Annonce du bandeau » : titre (50 caractères), texte (140), petit titre, emoji, couleur (or, bleu, vert, rouge, violet), bouton facultatif (écran du jeu, code cadeau prérempli ou lien https), début et fin facultatifs, version anglaise facultative, aperçu en direct. Une seule annonce en ligne à la fois : en publier une remplace la précédente. On peut modifier, retirer ou remettre. Les joueurs la voient à leur prochaine ouverture du jeu ; elle revient à chaque visite (le pop-up « Quoi de neuf ? », lui, ne s'affiche qu'une fois). Table `site_banner`, fonctions `admin_banner_list`, `admin_banner_save`, `admin_banner_active`, `g_une`.

**Pack du jour.** Un booster gratuit par joueur et par jour, dans un championnat qui change à minuit (heure de Paris) : le même pour tous, tiré au hasard, les 10 championnats passent avant qu'un ne revienne, jamais deux jours de suite le même. 5 cartes de ce championnat, dont une Épique ou mieux garantie (Épique 85 %, Légendaire 14 %, Mythique 1 % ; si le championnat n'a pas de carte de cette rareté, celle du dessous sort). Il n'utilise pas le stock gratuit et ne change pas les garanties ; les cartes spéciales peuvent y sortir comme dans un booster de championnat. Un pack non ouvert est perdu à minuit. Fonctions `g_day_league`, `g_day_roll`, `g_day_state`, colonne `players.dayp`.

**Booster Collection.** 300 pièces : 5 cartes Communes, Peu communes ou Rares (poids 50/30/13), dans les dix championnats, doublons possibles. Pas de carte spéciale, et il ne fait avancer ni ne remet à zéro les garanties.

**Booster Légendes.** 7 500 pièces : 4 cartes Rares ou mieux, puis une Épique ou mieux. La dernière carte a 10 % de chances d'être une Icône (42 cartes Mythiques de la ligue Légendes), garantie au 10e booster Légendes sans Icône ; cette Icône garantie est une nouvelle si possible. Les 39 Icônes ajoutées (colonne `excl` de la table `cards`) sortent aussi des boosters Monde et Élite, au taux Mythique normal (0,3 %), mais pas de l'offre du jour ni des cartes offertes. Prix, taux et garantie sont dans `open_pack` (serveur) et `PACKS.icon`, `ICON_P`, `PITY_ICON` (`index.html`) : garde les deux identiques.

**Garanties des boosters.** Une Épique ou mieux au 10e booster sans Épique. Une Mythique au 200e booster sans Mythique (compteur `pity_leg`, dans `open_pack` et `PITY_LEG` côté `index.html`) ; elle est honorée même dans un booster de championnat.

**Limites d'un onze.** Trois limites comptées à part : 5 Mythiques au plus (cartes normales seulement), 3 cartes TOTY au plus et 3 joueurs du mois au plus (`set_squad` et `g_team` côté serveur, via `g_myth_n`, `g_toty_n` et `g_totm_n` ; `MYTH_MAX`, `TOTY_MAX` et `TOTM_MAX` côté `index.html`). On peut donc aligner 5 Mythiques, 3 TOTY et 3 joueurs du mois. Une carte de l'équipe de la semaine ne compte jamais comme Mythique, même si sa note la classe Mythique (Haaland semaine par exemple) : elle compte comme Légendaire. Un même joueur ne peut être aligné qu'une fois, toutes versions confondues (normale, semaine, TOTY : erreur `joueur_en_double`) ; Cristiano Ronaldo Icône et Cristiano Ronaldo Al-Nassr comptent comme le même joueur (`g_pkey` côté serveur, `PSAME` côté `index.html`).

**Enchères.** Onglet Enchères du marché. Le vendeur choisit une mise de départ (mêmes bornes que les ventes) et une durée de 6, 12, 24 ou 48 heures ; la carte est mise de côté. Chaque mise est prélevée tout de suite et rendue dès qu'un joueur surenchérit (au moins +5 %, 10 pièces minimum). Une mise dans les deux dernières minutes prolonge l'enchère de deux minutes. À la fin, le gagnant reçoit la carte et le vendeur la mise moins la taxe ; sans mise, la carte revient au vendeur. Une enchère qui a reçu une mise ne peut plus être retirée. Les mises sont plafonnées au prix maximum des ventes, pour empêcher le transfert de pièces entre comptes. Annonces et enchères partagent la limite `max_listings`. Le règlement se fait à la première visite d'un joueur après la fin (fonction `g_expire`), sans tâche planifiée.

**Missions (bouton Missions).** Cinq onglets (Parcours et Défis d'équipe : voir plus bas). *Quotidiennes* : les 4 missions du jour. *Hebdomadaires* (remises à zéro le lundi) : 30 boosters (1 500), 40 nouvelles cartes (1 500), 12 victoires (2 000), 3 victoires contre des joueurs (1 500), 3 Épiques ou mieux (1 500). *Succès* (une seule fois, par paliers) : cartes différentes, niveau, matchs gagnés, boosters ouverts, Mythiques, albums, victoires contre des joueurs, et « Ta voix compte » (1 000 pièces pour avoir publié un avis, une seule fois ; un avis masqué par la modération ne compte pas) ; environ 121 000 pièces au total. Barèmes dans `claim_goal` et `v_ach` (serveur), `WEEK` et `ACH` (`index.html`) : garde-les identiques.

**Gros tirages.** Chaque Mythique, carte TOTY ou joueur du mois (TOTM) tiré est enregistré (table `big_pulls`, 14 jours) et affiché à tous les joueurs dans la boutique, avec le pseudo ; les TOTY et TOTM ont leur propre couleur et leur badge. Règle dans `g_big` (serveur) et `isBig` (`index.html`). Le fil se met à jour à chaque point de synchronisation (environ une minute).

**Avis des joueurs.** Un avis par joueur (1 à 5 étoiles, 10 à 280 caractères, niveau 2 requis, liens refusés), affiché en bandeau sur la page d'inscription et en bas de la boutique. Modération : page d'administration, rubrique « Avis des joueurs », bouton Masquer.

**Amis.** Onglet du marché « Amis » (et bouton « Mes amis » dans Profil) : ajout par pseudo, demandes reçues/envoyées, 100 amis et 20 demandes en attente au plus, une demande refusée ne peut pas être renvoyée avant 7 jours. On peut réserver une offre d'échange à un joueur : lui seul la voit et peut l'accepter (`trades.target`) ; hors amis, 20 offres réservées par jour au plus. Retirer un ami annule les offres réservées entre vous et rend les cartes. Fonctions `friend_request`, `friend_respond`, `friend_remove`, `friends_list`, `friend_view` ; notifications `ami_demande`, `ami_ok`, `echange_ami`.

**Profils des joueurs.** Toucher un pseudo (classement, marché, enchères, échanges, matchs en ligne, amis) ouvre la page profil du joueur (`#joueur/Pseudo`, lien partageable, bouton « ← Retour ») : niveau, date d'inscription, cartes uniques, valeur du classeur, meilleure note, Elo, son onze sur le terrain (formation et note), ses cartes favorites, ses envies (celles que tu as en premier, bouton « Lui proposer ») et ses doublons (celles qui te manquent en premier, bouton « Je la veux »). « Proposer un échange » ouvre le formulaire d'échange avec une offre réservée à ce joueur, ami ou non. Depuis le profil on peut aussi l'ajouter en ami, accepter sa demande ou le retirer. Bouton « Mon profil public » dans Profil pour voir le sien. Connexion requise ; les comptes suspendus n'ont pas de profil. Fonction `player_view` (pièces, e-mail et collection complète ne sont jamais exposés).

**Compos enregistrées.** Dans Effectif, panneau « Mes compos » : jusqu'à 5 compos (formation + titulaires) enregistrées, chargées d'un geste. La compo en place sur le terrain (`players.squad`) est celle qui joue les matchs et sert de défense en ligne. Bouton ⋯ : aperçu du terrain, renommer (24 caractères), remplacer par la compo actuelle, supprimer (avec confirmation). Une carte qui n'est plus dans la collection laisse son poste vide au chargement. Stockées dans `players.presets` (fonction `set_presets`, synchronisée avec la partie) ; hors ligne, dans la sauvegarde du navigateur.

**Codes cadeaux.** Dans `admin.html`, panneau « Codes cadeaux » : un code (3 à 24 caractères, lettres, chiffres, tirets ; bouton 🎲 pour en générer un) donne des pièces (100 000 au plus), des boosters gratuits (30 au plus, au-delà du stock normal de 10) et/ou une carte précise (recherche par nom). Options : nombre maximal d'utilisations, date d'expiration, note interne. Liste avec compteur d'utilisations, statut (actif, expiré, épuisé, désactivé), « Copier le lien », « Modifier », « Désactiver/Réactiver ». Côté joueur : panneau « Code cadeau » en haut de Profil, ou lien direct `viragetcg.com/#code/CODE` qui ouvre Profil avec le code rempli. Un code sert une fois par compte ; 10 codes faux par heure au plus (contre les essais au hasard). Les pièces apparaissent au journal sous « Code cadeau ». Tables `promo_codes`, `promo_uses`, `promo_fails` ; fonctions `redeem_code`, `admin_codes`, `admin_code_save`, `admin_code_active`, `admin_cards`.

**Partager une carte.** Bouton « Partager en image » sur la fiche d'une carte possédée, et « Partager ma carte Épique / Légendaire / Mythique » à la fin d'un booster qui en contient une. Le jeu dessine dans le navigateur une image story 1080 × 1920 (logo, rareté, la carte, « Joue gratuitement sur viragetcg.com ») : la carte y porte toujours la silhouette aux couleurs du club, jamais la photo du joueur (droit à l'image et licences des photos). Sur téléphone, « Partager l'image » ouvre le menu de partage (TikTok, Instagram, WhatsApp…) avec le lien de parrainage du joueur dans le texte ; partout, « Télécharger l'image » et « Copier mon lien de parrainage ». En anglais si le jeu est en anglais. Aucun envoi au serveur.

**Jeux (Missions › Jeux).** Un onglet « Jeux » en tête des Missions (connecté seulement), avec une pastille tant que le jeu du jour n'est pas joué ou qu'il reste des matchs à pronostiquer.

*Devine le joueur.* Un joueur mystère par jour, le même pour tous, qui change à minuit (heure de Paris). Il est tiré au hasard parmi les joueurs actuels notés 78 ou plus (pas d'Icônes), grâce à un sel secret créé par le script (table `guess_cfg`) : impossible de deviner le tirage. 6 essais ; chaque essai compare nation, championnat, club, poste (vert identique, orange même ligne) et note (vert identique, orange à 3 près, flèche plus haute/plus basse). Indice après 4 essais ratés : l'initiale du nom. Gains : 500 / 400 / 300 / 250 / 200 / 150 pièces selon le nombre d'essais, plus 50 par jour de série (500 au plus). La série compte les jours gagnés d'affilée ; un échec ou un jour sans jouer la remet à zéro. Bouton « Partager mon résultat » (grille d'emojis à coller). La réponse n'est envoyée au navigateur qu'une fois la partie finie. Colonne `players.guess`, fonctions `guess_play`, `g_guess_answer`, `g_guess_state`, réglages `v_guess_max`, `v_guess_gain`.

*Pronostics.* Dans `admin.html`, rubrique « Pronostics » : titre de la journée (ex. « Week-end du 2 au 4 janvier »), puis les matchs (domicile, extérieur, compétition, coup d'envoi ; les noms des clubs du jeu affichent leur écusson). « Ajouter des matchs » complète une journée existante ; un match pas encore joué peut être supprimé ; une journée peut être masquée. Les joueurs donnent le score de chaque match jusqu'au coup d'envoi (modifiable jusque-là). Après le match (sauf si l'automatisation s'en charge, voir plus bas), saisis le score final et confirme : les bons pronostics et les paris gagnants sont payés tout de suite (score exact 300 pièces et 3 points, bon résultat 100 pièces et 1 point), avec une notification (et un push si activé). « Annulé » ferme un match reporté sans points. Un match payé ne peut plus être changé. Les joueurs voient les 3 dernières journées, leurs points et le classement de la journée (10 premiers). Tables `prono_rounds`, `prono_matches`, `prono_bets`, fonctions `prono_state`, `prono_bet`, `admin_prono_list`, `admin_prono_save`, `admin_prono_result`, `admin_prono_del`, `admin_prono_hide`, gains dans `v_prono_gain`.

*Paris avec cotes.* Sur chaque match qui a des cotes, un joueur peut miser des pièces sur la victoire d'une équipe (1 ou 2) ou le nul (N) : de 10 à 1000 pièces, un pari par match, modifiable ou annulable (mise rendue) jusqu'au coup d'envoi. La cote est figée au moment du pari ; un pari gagné rapporte `mise × cote` (arrondi), un match annulé ou reporté rend la mise. Ce sont uniquement les pièces virtuelles du jeu, rien ne s'achète avec de l'argent réel. Les cotes viennent de The Odds API (médiane des bookmakers européens), ou se saisissent à la main dans `admin.html` (colonne « Cotes 1 · N · 2 » de chaque match pas encore joué ; laisser les trois cases vides retire les cotes). La liste des matchs montre aussi le nombre de paris, les pièces misées et versées. Table `prono_wagers`, fonctions `prono_wager`, `admin_prono_odds`, limites dans `v_wager_lim`. Raisons dans le journal des pièces : `pari`, `pari_gain`, `pari_rembourse`.

*Automatisation (pronostics, cotes, équipe de la semaine).* Rubrique « Automatisation » de `admin.html`. Il faut deux clés gratuites, que tu colles toi-même dans cette rubrique (ne les envoie à personne, moi compris) :
1. **football-data.org** : inscris-toi sur https://www.football-data.org/client/register (offre gratuite), la clé arrive par e-mail. Elle sert aux matchs, aux scores et aux buteurs des 7 championnats couverts (Premier League, LaLiga, Serie A, Bundesliga, Ligue 1, Eredivisie, Liga Portugal) et de la Ligue des champions. La Süper Lig n'y est pas : ses joueurs n'entrent pas dans l'équipe automatique.
2. **The Odds API** : inscris-toi sur https://the-odds-api.com (offre gratuite, 500 requêtes par mois), la clé est sur ton tableau de bord. Elle sert aux cotes : une requête donne tous les matchs d'un championnat, et le serveur relève les cotes deux fois par match (à la création de la journée, puis la veille, moins de 30 heures avant le coup d'envoi), soit environ 15 requêtes par semaine et 60 à 70 par mois. Un match pas encore proposé par les bookmakers est réessayé une fois par jour (toutes les 6 heures la veille).

Les clés sont rangées dans la table `auto_cfg`, que seules les fonctions du serveur lisent : la page admin ne les réaffiche jamais (elle indique seulement « clé enregistrée ✓ »). Champ vide = garder la clé, « supprimer » = l'effacer. Coche ensuite « Pronostics et paris automatiques » et/ou « Équipe de la semaine automatique », puis « Enregistrer ». Il faut que les extensions **pg_net** et **pg_cron** soient activées (Database → Extensions) ; la rubrique prévient sinon. La tâche `virage-auto` tourne toutes les 10 minutes :
- matchs et scores toutes les 6 heures, toutes les 25 minutes autour des matchs ;
- chaque lundi (ou dès qu'il y a au moins 3 matchs dans la semaine), une journée « Matchs du … au … » avec les 10 plus belles affiches de la semaine (force des clubs dans le jeu, bonus Ligue des champions, 3 matchs au plus par compétition) ;
- les cotes à la création de la journée puis la veille de chaque match ;
- à la fin de chaque match : pronostics et paris payés, notifications envoyées ; match reporté ou annulé : mises rendues après 3 heures ;
- les buteurs et passeurs une fois par jour, plus un relevé le lundi soir ;
- le lundi à 22 h (heure de Paris), l'équipe de la semaine est publiée seule, jusqu'au lundi suivant 22 h : buteurs et passeurs de la semaine (3 points par but, 2 par passe ; bonus +3 à +6, +6 pour un triplé), gardien et 2 meilleurs défenseurs des équipes qui ont gagné sans encaisser (+3 ou +4, +1 si victoire par 3 buts d'écart), onze en 4-3-3 avec 2 joueurs par club et 3 Mythiques au plus, puis 4 remplaçants. Un poste sans assez de candidats est complété par les meilleurs joueurs des clubs vainqueurs. Il faut deux relevés de buteurs à 6 jours d'écart : la première équipe automatique sort donc une semaine après la mise en route. Avec moins de 11 joueurs, rien n'est publié et le journal l'indique (publie-la alors à la main comme avant). « Aperçu de l'équipe de la semaine » montre ce qui serait publié maintenant.

La rubrique montre aussi les équipes de football-data reliées aux clubs du jeu (choisis le bon club pour celles qui restent « aucun » ; les équipes hors jeu, comme le Celtic en Ligue des champions, restent « aucun »), le nombre de requêtes de cotes restantes et un journal. « Synchroniser maintenant » redemande les matchs tout de suite ; les réponses arrivent quelques secondes plus tard, « Actualiser » les relève. Tu peux toujours créer des journées et saisir des scores à la main : un match saisi à la main est payé, l'automatisation n'y touche plus. Tables `auto_cfg`, `auto_req`, `fd_teams`, `fd_matches`, `fd_scorers`, `club_alias` (noms officiels → noms du jeu), fonctions `g_auto_tick`, `g_totw_pick`, `g_totw_auto`, `admin_auto_info`, `admin_auto_save`, `admin_auto_sync`, `admin_auto_map`, `admin_auto_totw`.

*Ligue des champions (simulation).* Missions › Jeux, entre « Devine le joueur » et les pronostics. Le joueur prend la place de la dernière équipe du vrai classement (Slovan Bratislava au 30 décembre 2026) et rejoue ses 8 matchs contre ses vrais adversaires avec son onze (note, collectif, attaque, défense, vitesse ; petit bonus à domicile). Les autres matchs gardent leur vrai score ; ceux pas encore joués sont simulés. Ensuite, format officiel : 1er-8e en huitièmes, 9e-24e en barrages, matchs aller-retour, prolongation, tirs au but, finale en un match. Dès que les vrais matchs à élimination directe sont joués, le vrai tirage et les vrais résultats sont repris (quand l'affiche est la même). Gratuit et illimité, sans XP ni points de mission ; la première coupe gagnée de la semaine (du lundi au dimanche) rapporte 1 500 pièces et une carte Épique (`v_ucl_rw`). Les vrais résultats arrivent de football-data.org deux fois par jour (la clé de la rubrique « Automatisation » suffit). Huit clubs absents du jeu (Chakhtar, LASK, Viking, Bodø/Glimt, Slavia Prague, AEK, Sabah, Slovan) ont une note estimée : colonne `est` de `ucl_teams`. Pour la saison 2027-28 il faudra remplacer les équipes et le calendrier. Tables `ucl_teams`, `ucl_games`, colonne `players.ucl`, fonctions `ucl_state`, `ucl_start`, `ucl_play`, `ucl_stop`, `g_ucl_*`.

**Ouverture des boosters.** Les cartes se révèlent une par une, en pile, de la moins rare à la plus rare : clic sur la carte, bouton « Carte suivante » ou touche Espace (maintenir Espace = avance rapide). En haut « Carte 9 / 15 · 6 passées », sous la carte la rareté, le nom et « Nouvelle ! », et une barre avec une case par carte (couleur de la rareté une fois vue, plus pâle si elle a été passée). Bouton « Passer à la prochaine Épique ou + » : il saute directement à la prochaine carte d'un cran de rareté au-dessus et change tout seul selon ce qui reste (Légendaire ou +, Mythique, carte TOTY, carte de la semaine) ; les cartes TOTY et de la semaine ne sont jamais sautées. Les Épiques et Légendaires se chargent avant de se retourner ; les Mythiques, les cartes TOTY et celles de la semaine ont une grande révélation (rayons, flash, onde, annonce). « Tout révéler » saute au résumé, qui affiche toutes les cartes obtenues (meilleures d'abord, nouvelles et doublons), le décompte par rareté et les boutons Rouvrir, Collection, Fermer et Partager.

**Équipe de la semaine.** Dans `admin.html`, panneau « Équipe de la semaine » : semaine (préremplie, format 2026-47), date de fin (lundi suivant par défaut, 15 jours au plus), jusqu'à 15 joueurs (11 conseillés, Icônes exclues) avec un bonus de +1 à +6 chacun (+3 par défaut). Chaque joueur reçoit une carte spéciale `<id>-sem202647` : note et statistiques + bonus (99 au plus), au moins Épique, cadre noir et or avec le badge « Semaine 47 ». Pendant la semaine, la 4e carte d'un booster a une chance d'être une carte de la semaine (Europe 2 %, Championnat 3 % et seulement celles de ce championnat, Élite 6 %, Légendes 12 %) ; après la date de fin, plus jamais. Republier la même semaine ajoute des joueurs et change la date de fin sans toucher aux cartes existantes ; « Terminer maintenant » arrête les tirages. Liste des semaines avec le nombre de joueurs qui possèdent chaque carte. Côté joueur : vitrine dans la Boutique (cartes, compte à rebours, nombre obtenu), cartes en tête de la Collection, fiche « Semaine 47 · +3 sur la carte normale », révélation « Équipe de la semaine ! » à l'ouverture, image de partage dédiée. Les cartes spéciales restent à vie, se vendent et s'échangent comme les autres, peuvent jouer dans le onze (jamais avec la carte normale du même joueur : erreur `joueur_en_double`), ne comptent pas dans les cartes uniques, les albums ni les tirages ordinaires (`cards.active = false`, colonnes `base`, `sp`, `sp_week`, `sp_end`, table `tw_weeks`, fonctions `admin_tw_publish`, `admin_tw_list`, `admin_tw_end`).

**Équipe de l'année (TOTY).** Dans `admin.html`, panneau « Équipe de l'année (TOTY) » : année (2026), début et fin (1er janvier à midi et deux semaines par défaut ; 31 jours au plus), bonus de +1 à +12 par joueur, jusqu'à 23 joueurs (pas d'Icônes). Les cartes ont leur propre fond bleu nuit animé et le badge « TOTY 2026 ». Rareté : Légendaire au minimum (une Mythique reste Mythique), ou toutes en Mythique avec la case à cocher (une Mythique compte dans la limite de 5 par équipe). On peut tout préparer à l'avance : avant le début, personne ne voit l'équipe, on peut changer les bonus, retirer un joueur, modifier les dates ou tout annuler. Pendant l'événement : bloc « Équipe de l'année » en haut de la Boutique avec le compte à rebours, et booster TOTY (5 000 pièces, 5 cartes dont une Épique ou mieux, 10 % de chances d'une carte TOTY), en vente seulement pendant l'événement. Les cartes TOTY sortent aussi, plus rarement, en 4e carte des autres boosters : Légendes 8 %, Élite 4 %, championnat 2 %, Europe 1,5 %. Une notification push part au début de l'événement (entre 8 h et 22 h). Après la fin, les cartes restent à leurs propriétaires et s'échangent normalement. Le prix et les taux se changent dans `v_toty_cost` et `v_toty_rate` (script SQL). Table `toty_events`, colonnes `cards.sp_start`, `push_cfg.toty`, fonctions `admin_toty_list`, `admin_toty_publish`, `admin_toty_remove`, `admin_toty_end`, tâche `virage-toty`.

**Joueurs du mois (TOTM).** Dans `admin.html`, panneau « Joueurs du mois (TOTM) » : mois récompensé (prérempli avec le mois précédent, par exemple 2027-01 pour les joueurs de janvier, publiés début février), début et fin (fin par défaut le 1er du mois suivant ; 45 jours au plus après le début), puis un joueur par championnat (10 au plus ; en ajouter un deuxième du même championnat remplace le premier) avec un bonus de +1 à +6 (+4 par défaut : plus fort qu'une carte de la semaine, moins fort qu'une TOTY). Chaque carte (identifiant `joueur-totm202701`) est au moins Épique, a un cadre argent et sarcelle avec une aurore animée et le mois en filigrane, et le badge « TOTM · Janv. ». Les joueurs du mois s'affichent dans la Boutique et sortent de tous les boosters jusqu'à la fin, puis plus jamais : 4e carte, après la chance TOTY et avant celle de la semaine (Légendes 9 %, Élite 4,5 %, TOTY 3 %, championnat 2,5 % avec le joueur du mois de ce championnat, Europe 1,5 % ; `v_totm_rate` dans `supabase-securite.sql`). On peut préparer le mois à l'avance (personne ne le voit avant le début), changer les dates, retirer un joueur tant que le mois n'a pas commencé, annuler ou terminer plus tôt. Fonctions `admin_totm_list`, `admin_totm_publish`, `admin_totm_remove`, `admin_totm_end`, table `totm_events`. Dans un onze : 3 joueurs du mois au plus, en plus des 5 Mythiques et des 3 TOTY.

**Cartes garanties.** Dans `admin.html`, panneau « Cartes garanties » : une liste de pseudos et un type (TOTY ou TOTM). Le prochain booster de chacun (n'importe lequel, Collection comprise ; le premier d'un lot ×5 ou ×10) contient une carte de ce type, une seule fois, à la place de la 4e carte. Hors événement, la garantie attend. Le championnat du booster et les cartes que le joueur n'a pas passent d'abord. On peut annuler tant que le booster n'est pas ouvert. Table `sp_gifts`, fonctions `g_gift`, `admin_gift_list`, `admin_gift_add`, `admin_gift_del`.

**Parcours de saison (Missions › Parcours).** Gratuit, 30 paliers, remis à zéro le 1er de chaque mois (heure de Paris, comme la saison en ligne) : 40 points par palier, 1 200 pour tout finir. Points : booster ouvert 1, match gagné 3 (5 contre un joueur), mission ou succès encaissé 5, cadeau du jour 5, défi d'équipe réussi 10, match amical contre un ami 2 (5 par jour). Récompenses : pièces (300 à 4 000), boosters gratuits (1 à 5), cartes Rare/Épique/Légendaire (nouvelles si possible) et une Icône au palier 30 ; environ 17 000 pièces, 23 boosters et 11 cartes par mois. Bouton « Tout récupérer » ; les paliers non pris à la fin du mois sont perdus. Barème dans `v_pass_def` (serveur), points dans `g_bump`, `g_pass` et les fonctions `claim_*` ; colonne `players.pass`, fonction `claim_pass`.

**Défis d'équipe (Missions › Défis d'équipe).** Comme les SBC de FIFA : on donne des cartes (elles disparaissent) contre une récompense, pour écouler les doublons. Neuf défis : Recyclage (10 Communes → 1 booster, 5 fois par jour), Montée en gamme (5 Peu communes → 1 Rare, 10/jour), Le grand saut (5 Rares → 1 Épique, 5/jour), Collectionneur (4 Épiques → 1 Légendaire, 3/jour), Club fétiche (5 cartes du même club → 1 000 pièces + 1 booster, 2/semaine), Onze tricolore (11 Français, moyenne 75 → 2 000 pièces + 2 boosters, 1/semaine), Championnat uni (11 du même championnat, moyenne 78 → 1 500 pièces + 1 Épique), Tour du monde (11 cartes, 6 nationalités, moyenne 72 → 1 500 pièces + 1 booster), Défi des champions (11 cartes, moyenne 84, dont 2 Légendaires ou mieux → 1 Icône, 1 par mois). L'atelier montre les conditions en direct, « Remplir avec mes doublons » choisit d'abord des copies en trop, puis des cartes uniques hors onze et favorites ; avertissement si on donne une dernière copie (une carte du onze en sort), confirmation avant l'envoi. Barème dans `v_sbc` (modifiable : clés `n`, `r`, `nat`, `club`, `lg`, `nats`, `ovr`, `top`, `rep` day/week/month, `lim`, récompense `rw`) ; fonction `sbc_submit`, colonne `players.sbc`. Les pièces apparaissent au journal sous « Défi d'équipe ».

**Mode Draft (page Matchs, connecté seulement).** Ticket de 1 000 pièces, débité quand le joueur choisit sa formation (3-5-2, 4-3-3, 4-4-2 ou 4-2-3-1). Il choisit ensuite son capitaine parmi 5 cartes Épiques ou mieux (à un poste de la formation), puis chaque poste parmi 5 joueurs de ce poste exact, tirés dans tous les championnats (pas d'Icônes ni de cartes spéciales ; raretés des propositions : 24 % Commun, 34 % Peu commun, 26 % Rare, 14 % Épique, 2 % Légendaire). Sous chaque carte, le jeu affiche ce qu'elle ajoute au collectif. Le onze complet joue 4 matchs à élimination directe (huitième, quart, demi, finale) contre des clubs choisis autour de sa note : environ −6, −3, 0 et +2. Même moteur de match que la tournée des clubs (bonus de collectif compris) ; en cas de nul, tirs au but. Récompense selon le nombre de victoires, versée à l'élimination, après la finale ou en abandonnant : 0 V = 200 pièces + 1 Rare, 1 V = 500 + 2 Rares, 2 V = 1 000 + Épique et Rare, 3 V = 1 800 + 2 Épiques et Rare, 4 V = 3 000 + Légendaire et 2 Épiques (cartes nouvelles pour le joueur si possible). Un seul draft à la fois ; il reste en cours si on ferme la page. Tout se décide côté serveur (colonne `players.draft`, fonctions `draft_start`, `draft_pick`, `draft_play`, `draft_abandon`) ; pour changer le ticket, les récompenses, l'écart des adversaires ou les raretés proposées, modifier `v_draft_cfg()` dans `supabase-securite.sql`.

**Défier un ami.** Bouton « ⚔ Défier » dans la liste d'amis et sur le profil d'un ami : match contre son onze, sans Elo ni pièces ni points de saison, avec le bilan entre vous (victoires, nuls, défaites). Les 5 premiers matchs amicaux du jour donnent 2 points de parcours. L'ami reçoit une notification avec le score. Il faut un onze complet des deux côtés ; même délai entre deux matchs que les autres. Fonction `friend_match` (`pvp_log.friendly`).

**Pop-up « Quoi de neuf ? ».** À la connexion, une fenêtre présente les nouveautés, une seule fois par compte : dès que le joueur la ferme (bouton, croix ou clic à côté), elle ne revient plus, même sur un autre appareil. Seuls les comptes créés avant sa publication la voient (les nouveaux joueurs ont déjà le tutoriel). Le premier pop-up (parcours, défis d'équipe, défis entre amis, équipe de la semaine, appli et notifications, profils et compos) est créé par le script SQL. Pour les suivants : administration › « Pop-up Quoi de neuf ? » : titre, 1 à 8 nouveautés (une par ligne, un emoji au début devient l'icône), bouton facultatif vers un écran du jeu, version anglaise facultative, aperçu puis publication ; le précédent est retiré. La liste indique combien de joueurs l'ont vu et fermé. Table `site_news`, colonne `players.news_seen`, fonctions `news_seen`, `admin_news_list`, `admin_news_save`, `admin_news_active`.

**Mon activité.** Onglet du marché : ventes, enchères, mises et échanges en cours, puis les 60 dernières opérations terminées (fonction `market_activity`).

**Parrainage.** Chaque joueur a un lien `viragetcg.com/?parrain=SonPseudo` (Profil). Un nouveau compte créé avec ce lien enregistre son parrain ; quand le filleul atteint le niveau 5, les deux reçoivent 1 500 pièces. Limites : parrain enregistré dans les 7 jours suivant l'inscription, 20 filleuls récompensés par parrain (fonctions `set_referrer` et `g_ref_pay`).

Pour changer une valeur : modifie-la dans le script et relance-le. Regarde l'onglet « Pièces créées et détruites » de l'administration après quelques semaines. Si les créations dépassent nettement les retraits, baisse `bank_cap` ou monte `tax`.

## 6 bis. Appli et notifications push

**L'appli.** Le site s'installe comme une appli (icône sur l'écran d'accueil, plein écran, raccourcis Boutique / Missions / Marché) : sur Android et ordinateur, bouton « 📲 Installer l'appli » dans Profil › Appli et notifications (ou menu du navigateur) ; sur iPhone, Safari › Partager › « Sur l'écran d'accueil ». Le fichier `sw.js` (service worker) affiche une page « Pas de connexion » quand le réseau manque ; il ne garde jamais le jeu en cache, donc chaque mise en ligne est visible tout de suite. Fichiers : `sw.js`, `offline.html`, `badge-72.png`, `icon-maskable-512.png`, `site.webmanifest`.

**Ce que reçoivent les joueurs** (chacun choisit ses catégories dans Profil) :
- *Ventes, échanges, enchères* : carte vendue, échange accepté, surenchère, enchère gagnée ou vendue.
- *Envies* : une carte de ses envies mise en vente, aux enchères ou en échange.
- *Amis, défis, matchs* : demande d'ami, ami accepté, offre réservée, défi amical, match d'un joueur contre son onze, parrainage.
- *Rappels* (entre 9 h et 21 h) : cadeau du jour pas pris à 18 h, boosters gratuits pleins (joueur absent depuis 3 h), dernier jour du parcours à 18 h s'il reste des paliers.
- *Nouveautés* : nouvelle équipe de la semaine (automatique à la publication) et tes annonces.
Par défaut, rien entre 22 h et 8 h (réglable), 15 notifications par jour au plus par joueur. Le texte suit la langue du jeu (FR/EN). Sur iPhone, les notifications ne marchent qu'une fois l'appli installée sur l'écran d'accueil (iOS 16.4 ou plus).

**Comment ça marche.** Chaque notification du jeu (table `notices`) et chaque rappel passe par une file (`push_queue`). Chaque minute, une tâche planifiée (`pg_cron`, tâche `virage-push`, fonction `g_push_tick`) prépare les rappels puis envoie la file par lots à la fonction Edge `push` (extension `pg_net`). Cette fonction chiffre chaque message (standard Web Push) et l'envoie aux navigateurs. Les appareils désinstallés sont retirés tout seuls.

**Installation (une seule fois, environ 10 minutes).**
1. Relance `supabase-securite.sql`. Il active `pg_net` et `pg_cron` et crée la tâche. Si l'administration signale une extension absente : Supabase › Database › Extensions, active `pg_net` et `pg_cron`, puis relance le script.
2. Page d'administration › Notifications push › Installation et réglages › **Générer les clés**. Trois valeurs apparaissent : `VAPID_PUBLIC`, `VAPID_PRIVATE`, `PUSH_SECRET`.
3. Supabase › Edge Functions › **Secrets** : ajoute ces trois secrets avec exactement ces noms (bouton Copier). **Ne m'envoie jamais `VAPID_PRIVATE` ni `PUSH_SECRET`** : ils restent entre la page d'administration et Supabase.
4. Supabase › Edge Functions › **Deploy a new function** › Via Editor : nom `push`, colle tout le contenu de `supabase-fonction-push.ts`, déploie. Dans les réglages de la fonction, désactive **Verify JWT** (la base s'authentifie avec `PUSH_SECRET`).
5. Retour dans l'administration : vérifie l'adresse (`https://…supabase.co/functions/v1/push`), coche « Activer l'envoi », **Enregistrer**.
6. Dans le jeu, sur ton téléphone : Profil › Appli et notifications › Activer, puis « Envoyer un test ». La notification arrive en moins d'une minute.

**Suivi.** Le panneau affiche joueurs et appareils abonnés, file d'attente, envois, échecs, dernière erreur et l'heure de la dernière exécution de la tâche. Bouton « M'envoyer une notification de test » et formulaire **Annonce** (titre, texte, version anglaise facultative, écran à ouvrir) envoyé à tous les abonnés qui ont gardé « Nouveautés ». Régénérer les clés désabonne tous les appareils (une confirmation le rappelle) : à éviter une fois le jeu lancé. Tables `push_subs`, `push_queue`, `push_cfg` ; fonctions `push_subscribe`, `push_unsubscribe`, `push_prefs`, `push_test`, `admin_push_info`, `admin_push_save`, `admin_push_send` ; textes dans `g_push_msg`.

## 6 ter. Performances sur téléphone

Sur écran tactile, le jeu passe en **mode économie** (classe `eco` sur la page) : les cartes gardent leurs couleurs et leur lueur, mais ne bougent en continu que dans la fiche d'une carte et pendant l'ouverture d'un booster ; dans la boutique, un booster visible fait un petit bond toutes les 4 secondes environ. Réglage du joueur : Profil › Réglages › « Effets » (automatique, économie, complets), gardé dans le navigateur (`virage-gfx`, fonction `gfxSet`).

Pour tous les appareils : les effets en boucle s'arrêtent derrière une fenêtre, quand la page est cachée, et après 20 secondes sans toucher l'écran (60 sur ordinateur) ; seul l'écran affiché est redessiné (`renderAll`, `VDRAW`, `DIRTY`) ; la sortie audio est coupée 5 secondes après le dernier son. **Pour un nouvel effet animé :** n'animer que `transform`, `translate`, `rotate`, `scale` ou `opacity` (jamais `box-shadow`, `background-position`, `width` ni `filter`), et le couper sous `html.eco` s'il est en boucle.

## 7. Mercato et mises à jour des cartes

**Version des données.** `index.html` contient `const BUILD=…` et le script SQL la même valeur (`v_build`). Si le serveur est plus récent que la page d'un joueur (cache du navigateur, ancienne page encore servie), le jeu se recharge tout seul ; si ça ne suffit pas, un bandeau l'explique. Si c'est le serveur qui est en retard, l'administrateur voit un message lui demandant de relancer `supabase-securite.sql`. D'où la règle : **à chaque livraison, mets le site en ligne et relance le script SQL dans la foulée.**

**Barème de rareté** (d'après la note) : Commun moins de 73, Peu commun 73 à 77, Rare 78 à 80, Épique 81 à 84, Légendaire 85 à 92, Mythique 93 et plus (depuis le build 41 ; avant : Épique dès 82, Légendaire dès 86). Répartition actuelle : 2 572 / 1 202 / 487 / 247 / 96 / 44. Les cartes spéciales ne descendent jamais sous la rareté de leur carte de base (remise à niveau à chaque relance du SQL). Le barème est dans `rarOf` (`index.html`) et dans `rarOf` de l'outil `newlg/tools/gen.py` qui génère les lignes SQL ; le serveur reçoit la rareté de chaque carte par `supabase-securite.sql`.

**Défis de la semaine.** Le défi « Onze 100 % d'un championnat » oppose désormais un club de ce même championnat (moitié haute), pour rester jouable avec les championnats moins cotés. Le changement s'applique aux défis tirés à partir du lundi suivant la mise à jour.

**Championnats.** Le jeu couvre 10 championnats (saison 2026-27) : Premier League, LaLiga, Serie A, Bundesliga, Ligue 1, Liga Portugal, Eredivisie, Süper Lig, Saudi Pro League et Jupiler Pro League (Belgique), soit 4 648 cartes et 186 clubs. Les effectifs portugais, néerlandais et turcs viennent des pages d'effectif FotMob relevées le 14 novembre 2026 ; leurs notes partent de la valeur marchande et de l'âge, corrigées à la main pour les joueurs connus. Les 18 clubs saoudiens et les 18 clubs belges (1 013 cartes ajoutées le 26 décembre 2026) reprennent les effectifs, postes, nationalités et notes EA SPORTS FC 27 des pages officielles de notes d'EA (mises à jour de décembre 2026) ; seul Al-Faisaly, absent de ces pages, vient de l'effectif ESPN avec des notes estimées. Les joueurs notés sous 62 sont gardés (beaucoup de cartes Communes). Neuf joueurs déjà dans le jeu ont changé de club et gardent leur carte (Moussa Diaby, Malang Sarr, Souffian El Karouani, Lawrence Agyekum, Filip Krastev, Cedric Hatenboer, Maxime Delanghe, Moncef Zekri, Hugo Gambor). Cristiano Ronaldo à Al-Nassr est une carte à part (`cristiano-ronaldo-al-nassr`, 84), l'Icône CR7 ne change pas ; Otávio (Al-Qadsiah) et Idrissa Gueye (Al-Diriyah) sont enregistrés sous « Otávio Monteiro » et « Idrissa Gana Gueye » pour ne pas prendre l'identifiant des homonymes de Francfort et d'Udinese. Chaque nouveau championnat a son booster (750 pièces, codes `sa` et `be`), ses albums et peut sortir dans les défis « Onze 100 % d'un championnat ». Les clubs portent des noms français (Club Bruges, La Gantoise, Malines, Saint-Trond, OH Louvain, Courtrai, Cercle Bruges) et des écussons originaux ; pas de photos pour l'instant (silhouette aux couleurs du club). football-data.org ne couvre pas ces deux championnats : ils n'entrent pas dans les pronostics ni dans l'équipe de la semaine automatique.

La base des cartes existe en deux endroits qui doivent rester identiques : `index.html` (le jeu) et la table `cards` (le serveur, remplie par `supabase-securite.sql`). Pour un mercato, envoie-moi la liste des transferts : je régénère les deux d'un coup.

- **Changement de club** : la carte garde son identifiant, les joueurs qui la possèdent la gardent.
- **Joueur parti des 10 championnats** : sa carte reste dans les collections mais ne sort plus des boosters, de la boutique ni des équipes adverses.

## 7 bis. Anglais

Un bouton FR / EN (en-tête du jeu et page de connexion) change la langue ; le choix est gardé dans le navigateur, et un visiteur dont le navigateur est en anglais arrive directement en anglais. Le jeu reste écrit en français : la version anglaise remplace chaque texte à l'affichage d'après un dictionnaire (`data/i18n/en_*.txt`, une ligne « français, tabulation, anglais », les nombres étant écrits `#`). Un texte sans traduction reste en français. Ne sont pas traduits : les noms de clubs et de pays, les pages légales, les e-mails de Supabase et les avis des joueurs. Après un changement de texte en français, il faut ajouter sa traduction (demande-moi : `python3 data/i18n/check.py` liste les textes manquants).

## 8. Données personnelles

Chaque joueur peut télécharger toutes ses données et supprimer son compte depuis son profil (rubrique « Mes données personnelles »). La suppression efface aussi son journal de pièces.

Si le jeu devient public, ajoute un moyen de te contacter (une adresse e-mail dédiée) dans le texte de cette rubrique, dans `index.html` (cherche « Mes données personnelles »).

## 9. Avant d'ouvrir au public

- **Mentions légales** : remplies (éditeur Sola, contact viragetcg@gmail.com, hébergeurs, photos Wikimedia). À relire une fois.
- **E-mails d'inscription (Brevo)** : voir `emails-supabase.md` pour les réglages SMTP et les modèles d'e-mails en français.
- **Captcha** : voir la section 3. La clé de site se colle dans `index.html` (`const CAPTCHA_SITEKEY='';`) ou tu me la donnes.
- **Crédits photo à compléter** : auteur et licence sur leur page Wikimedia Commons pour Iniesta, Cafu, Roberto Carlos, Cannavaro, Casillas, Nedvěd, Militão et Salah ; source inconnue pour Maradona, George Weah, Çalhanoğlu, Musiala (portrait de type officiel de club), Tah, Osimhen, Van Dijk, et Ementa, Lepaul, Van Bergen, Orban, Pavlidis (portraits de type officiel de club). Toney : auteur déduit de la série de photos du même match, à vérifier. À remplir dans `assets/credits.js` et `credits.html`, ou à remplacer par une photo libre.
- **Après un changement de `assets/credits.js`** : change aussi le numéro `?v=` de son appel dans `index.html`, sinon les joueurs gardent l'ancienne liste de photos jusqu'à une heure.
- **Photos** : parcours `credits.html` et signale les erreurs (mauvais joueur, image floue).
- **Test réel** : deux comptes sur viragetcg.com, une vente, un échange, un match entre joueurs.

## 9 bis. Sécurité

- **Base de données** : RLS sur toutes les tables ; aucun accès direct en écriture ; lecture publique limitée aux colonnes du classement de `profiles` (`id, pseudo, level, cards, value, best_ovr, wins`) ; seules les fonctions du jeu sont appelables, les fonctions internes (`g_*`, `v_*`) et les déclencheurs ne le sont pas ; toutes les fonctions `security definer` fixent leur `search_path` ; chaque action passe par `g_lock` (verrou par joueur) et toutes les pièces par `g_coins` (journal `ledger`).
- **Page** : politique de contenu (CSP) dans une balise meta, avec l'empreinte de chaque script intégré, calculée par `build_site.py` : seuls le site, Supabase et Cloudflare Turnstile sont autorisés. **Ne modifie pas à la main un script dans `index.html`, `admin.html`, `legal.html` ou `credits.html` : reconstruis avec `build_site.py`, sinon le script est bloqué.** Les photos n'utilisent plus d'attributs `onload/onerror`. La page refuse de s'afficher dans le cadre d'un autre site. La bibliothèque Supabase est servie par le site (`assets/supabase.js`, version 2.99.0), plus par un CDN.
- **Si le domaine passe par Cloudflare (nuage orange)** : désactive Rocket Loader et l'obfuscation des e-mails, qui réécrivent les scripts et casseraient la CSP.
- **Réglages Supabase à vérifier** : Authentication → Sign In / Providers → Email : « Confirm email » activé, longueur minimale du mot de passe laissée à **6** (le minimum de Supabase, aucune règle de plus côté site) ; Authentication → Attack Protection : captcha Turnstile activé avec la clé secrète ; Authentication → URL Configuration : Site URL `https://viragetcg.com` et uniquement ce domaine dans les Redirect URLs ; ne jamais mettre la clé `service_role` / `sb_secret` dans le site.
- **Tests** : `sec3` (près de 90 tentatives de triche : prix et montants négatifs ou énormes, cartes d'un autre joueur, double encaissement, fonctions admin, accès direct aux tables, colonnes privées, parrainage croisé) et `csp` (aucune violation, photos, anti-cadre).

## 10. Ce qui a été vérifié

Le serveur a été testé sur une copie locale de PostgreSQL avec 101 vérifications, dont les tentatives de triche :
- modifier ses pièces ;
- s'ajouter des cartes ;
- acheter deux fois la même annonce ;
- dépenser en parallèle ;
- accepter un échange sans posséder la carte ;
- utiliser les fonctions d'administration sans en avoir le droit.

30 décembre 2026 (site seul, pas de SQL) : boosters animés dans la boutique (flottement décalé, reflet, rebond sur les boosters gratuits ; `boFloat`, `boPop`, `pkSheen`). Coupé si l'appareil demande moins d'animations.

Build 44 (bandeau : pronostics et annonce libre) : 22 vérifications de plus (droits admin, textes, couleurs et liens invalides refusés, une seule annonce en ligne, modification, retrait, choix de l'affiche, annonces gardées à la relance).

30 décembre 2026 (site seul, pas de SQL) : bandeau défilant en haut de la boutique.

Build 43 (boutique en onglets, pack du jour) : 14 vérifications de plus (rotation des championnats sur 400 jours, un seul pack par jour, version payante et ×5 refusées, garanties et stock inchangés, 400 packs ouverts dans les 10 championnats : toujours une Épique ou mieux, jamais une carte d'un autre championnat).

Build 42 (gros tirages : Mythiques, TOTY et TOTM seulement) : 7 vérifications de plus sur 600 boosters ouverts (toutes les Mythiques, TOTY et TOTM enregistrées, aucune Légendaire, anciennes lignes Légendaires effacées à la relance du SQL).

2 janvier 2027 (site seul, pas de SQL) : optimisation mobile. Charge mesurée au repos sur un téléphone simulé (part d'un cœur de processeur) : Boutique 94 % → 9 %, Collection 114 % → 1 %, onze rempli 99 % → 1 %, fiche d'une carte 140 % → 12 %. Résumé d'un booster défilable sur petit écran.

31 décembre 2026 (site seul, pas de SQL) : l'ouverture d'un booster prend les couleurs de la carte spéciale qu'il contient (TOTY bleu et or, TOTM sarcelle et lilas, semaine or ; `teaseTo` et `SPC` dans `index.html`). Dans `admin.html`, les dates TOTY et TOTM se modifient sur place.

Build 45 (Ligue des champions simulée) : vérifications sur environ 200 compétitions complètes (points du vrai classement, affiches selon les rangs, vainqueurs, une récompense par semaine, reprise du vrai tableau, noms officiels des 36 clubs).

30 décembre 2026 (site seul, pas de SQL) : 6 photos ajoutées pour la TOTM de décembre (Ementa, Lepaul, Van Bergen, Orban, Toney, Pavlidis).

29 décembre 2026 (site seul, pas de SQL) : 17 photos ajoutées (Roberto Carlos, Cannavaro, Casillas, Nedvěd, Luis Díaz, Çalhanoğlu, Diogo Costa, Militão, Eze, Musiala, Tah, Bellingham, Salah, Leão, Rúben Neves, Osimhen, Van Dijk).

29 décembre 2026 (site seul, pas de SQL) : la cloche des notifications restait sur « Chargement… » dès qu'une notification « Pari gagné » existait ; corrigé, une notification illisible ne bloque plus le panneau, et un message s'affiche si le serveur ne répond pas en 12 secondes. Photos ajoutées pour 7 Icônes : Puskás, Di Stéfano, Yachine, Maradona, Iniesta, Weah, Cafu.

Build 41 (barème de rareté : Épique dès 81, Légendaire dès 85 ; 78 cartes passent de Rare à Épique, 27 d'Épique à Légendaire) : 7 vérifications de plus.

Build 40 (7 nouvelles Icônes : Lev Yachine, Cafu, Roberto Carlos, Fabio Cannavaro, Pavel Nedvěd, Ferenc Puskás, Alfredo Di Stéfano ; 42 Icônes, 4 648 cartes) : 4 vérifications de plus (Icônes actives et Mythiques, garantie d'Icône).

Build 39 (taux par booster) : 11 vérifications de plus sur 2 100 boosters ouverts (Collection : raretés, prix, garanties inchangées ; Monde : distribution de la meilleure carte, autres cartes de rareté inférieure, garantie Épique ; Élite et Légendes : minimums).

Build 38 (joueurs du mois) : 21 vérifications de plus (droits, mois et bonus invalides, un joueur par championnat, 10 au plus, mois caché avant son début, cartes à +4 et au moins Épiques, tirage dans les boosters et dans le booster du bon championnat, 3 TOTM acceptés et 4 refusés, plus aucun tirage après la fin).

Builds 36-37 (limites d'un onze) : 10 vérifications de plus (5 Mythiques + cartes de la semaine Mythiques acceptées, 6e Mythique refusée, 5 Mythiques + 3 TOTY acceptées, 4e TOTY refusée, même joueur en deux versions refusé, CR7 Icône + CR7 Al-Nassr refusé, onze enregistré avec 4 TOTY refusé en match).

Build 35 (mode Draft) : 69 vérifications sur une copie locale (ticket débité, capitaines Épiques ou mieux, 5 propositions du poste exact sans doublon, choix hors liste refusés, un seul draft à la fois, adversaires de plus en plus forts, pas de nul grâce aux tirs au but, récompenses exactes selon les victoires, abandon).

Build 33 (paris et automatisation) : 52 vérifications de plus sur une copie locale, avec de fausses réponses de football-data et de The Odds API (reconnaissance des clubs, journée automatique, cotes médianes, mises, remplacement et annulation d'un pari, limites, paiements, match reporté, équipe de la semaine en 4-3-3, droits admin, erreur 429). Le vrai branchement aux deux services n'a pas pu être testé d'ici : regarde le journal de la rubrique « Automatisation » après avoir collé les clés.

Le jeu complet a été testé de bout en bout avec deux joueurs simulés, plus la page d'administration et le mode hors ligne. **Rien n'a encore été testé sur ton vrai projet Supabase** : fais un tour complet avec deux comptes après installation.
