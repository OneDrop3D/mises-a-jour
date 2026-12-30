# Règles de confidentialité — OneDrop3D

*Dernière mise à jour : 30 décembre 2026*

OneDrop3D édite **Multibook** (application de notes), l'**application ClickDeck**, le
firmware **ClickOS**, et **OneDrop PrintForge** avec son firmware pour imprimante 3D. Cette page dit quelles données sont traitées, pourquoi, et comment
les faire supprimer.

## Vos notes et vos documents

Multibook enregistre vos cahiers, feuilles et documents **sur votre appareil uniquement**.
OneDrop3D n'y a jamais accès : rien n'est envoyé sur nos serveurs. Les fonctions d'IA, de
dictée et de lecture à voix haute tournent sur votre appareil.

## Licence de Multibook

Quand vous achetez Multibook, nous conservons, pour gérer votre licence :

- votre **nom** et votre **adresse e-mail** (inscrits dans la licence et utilisés pour vous
  l'envoyer) ;
- pour chaque appareil activé (3 au plus) : un **identifiant aléatoire**, le **nom de
  l'appareil** (par exemple « MacBook de Camille ») et son **système**, ainsi que les dates
  d'activation et de dernière vérification.

Ces informations servent uniquement à vérifier la licence et à respecter la limite
d'appareils. Elles sont conservées dans un registre privé (GitHub) et transitent par un
service de vérification (Cloudflare). Elles ne sont ni vendues, ni partagées, ni utilisées
à des fins publicitaires. Un appareil inactif depuis 60 jours est retiré automatiquement.

## Rapports d'erreur de PrintForge

Quand le firmware OneDrop3D de votre imprimante plante ou s'arrête sur une erreur, PrintForge
peut envoyer un rapport. **Rien ne part sans votre accord** : le rapport vous est montré en
entier. Une fois l'accord donné, les suivants partent seuls ; vous le retirez dans les
Réglages de PrintForge.

**Le rapport devient public** : il est publié dans un ticket GitHub
([OneDrop3D/erreurs-firmware](https://github.com/OneDrop3D/erreurs-firmware)), que tout le
monde peut lire, pour que chacun puisse aider à corriger l'erreur.

- **Il contient** : le code et le type de l'erreur, son endroit dans le programme, son message
  technique, sa date, la version du firmware, le modèle de l'imprimante, la version de
  PrintForge et votre système (par exemple « macos aarch64 »).
- **Il ne contient jamais** : la clé de l'imprimante, votre Wi-Fi, son numéro de série, ses
  adresses réseau (IP, MAC), son nom, ni le nom de vos fichiers. Aucun nom de personne ni
  compte n'y est attaché.

Le rapport passe par un service de Cloudflare. Comme tout serveur, ce service voit l'adresse IP
qui l'appelle ; il s'en sert pour limiter les abus pendant une minute, et ne la garde pas. Un
rapport publié peut être retiré sur demande.

## E-mails

Nous utilisons Gmail (Google) pour vous envoyer votre clé de licence. L'application de
gestion des licences de OneDrop3D a seulement le droit d'**envoyer** des e-mails depuis
l'adresse de OneDrop3D ; elle ne lit aucune boîte de réception.

## Mises à jour

Les applications vérifient l'existence d'une nouvelle version en lisant un fichier public
sur GitHub. Aucune donnée personnelle n'est envoyée lors de cette vérification.

## Vos droits

Vous pouvez demander à consulter, corriger ou supprimer les données liées à votre licence,
ou retirer un appareil, en écrivant à **onedrop3d@gmail.com**. La suppression des données
d'une licence met fin à son utilisation sur vos appareils.

## Contact

OneDrop3D — onedrop3d@gmail.com
