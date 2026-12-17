# OLDVTT Dev 1.1 bêta 1 — Manuel d’utilisation / User guide

[Français](#français) · [English](#english) · [Préversion / Prerelease](https://github.com/pcaries/OLDVTT/releases/tag/v1.1-beta.1)

## Français

**OLDVTT est une application Android indépendante créée par Pierre, conçue exclusivement pour les vélos BH AtomX d’avant 2021 équipés d’un écran HUD.** Ce manuel couvre la préversion **OLDVTT Dev**. Elle s’installe à côté d’OLDVTT 1.0 et dispose de ses propres réglages et de son propre dossier de stockage par défaut.

### 1. Installer et connecter le vélo

1. Sur le téléphone, téléchargez le fichier **OLDVTT-Dev-1.1-beta.1.apk** depuis la [préversion GitHub d’OLDVTT Dev](https://github.com/pcaries/OLDVTT/releases/tag/v1.1-beta.1).
2. Ouvrez le fichier téléchargé et suivez les étapes d’installation. Si Android le demande, autorisez l’installation depuis le navigateur ou le gestionnaire de fichiers utilisé. Vous pouvez retirer cette autorisation après l’installation. [Aide Android](https://support.google.com/android/answer/9457058?hl=fr)
3. Allumez le vélo et son écran HUD, activez le Bluetooth du téléphone, puis ouvrez **BH ATOM X Dev** à proximité du vélo. L’accueil de cette application affiche **OLDVTT Dev**.
4. Appuyez sur **Vélo déconnecté** en haut de l’écran, puis sur **Connecter**. Autorisez **Appareils à proximité** sur Android 12 et versions ultérieures. Sur les versions antérieures, autorisez la localisation précise pour permettre la recherche Bluetooth.
5. Attendez que le bandeau passe au **vert** et que les premières mesures apparaissent. Si la liaison se coupe, l’application tente de se reconnecter. Dans le menu de connexion, **DÉCONNECTER** arrête aussi les tentatives de reconnexion. Appuyez à nouveau sur **CONNECTER** pour les réactiver.

### 2. Lire les écrans

| Onglet | Contenu |
| --- | --- |
| **ACCUEIL** | Vitesse actuelle, cadence, niveau d’assistance, batterie du vélo et aperçu de la séance. |
| **VÉLO** | Télémétrie détaillée par rubrique **Batterie**, **Moteur** et **Compteur / Trajet**. |
| **SÉANCE** | Mode d’enregistrement, état de la séance et statistiques de sortie. |
| **GPS** | Position, cartes hors ligne, tracés, repères et guidage. |
| **Réglages** | Thème Jour ou Nuit, langue, unités, intervalle d’enregistrement, dossier des fichiers, autorisations et alertes. |

Dans **Réglages**, choisissez **Français** ou **English**, les unités métriques ou impériales et un intervalle de **1, 2, 5 ou 10 secondes**. Les fichiers CSV restent en unités métriques.

### 3. Enregistrer une sortie

1. Dans **Réglages → Dossier des enregistrements → Choisir un dossier**, sélectionnez un dossier facile à retrouver dans l’application **Fichiers**, par exemple **Documents/OLDVTT**. Confirmez l’accès avec le sélecteur Android. Le choix s’applique aux prochains enregistrements. Par défaut, les fichiers vont dans le stockage propre à OLDVTT, dont l’accès peut être limité dans **Fichiers**.
2. Dans **SÉANCE**, choisissez le mode voulu.

   | Mode | Fichiers | Utilisation |
   | --- | --- | --- |
   | **Vélo + GPS** | CSV et GPX | Mesures du vélo et trace GPS. Connectez le vélo avant de partir. |
   | **Vélo sans GPS** | CSV | Mesures du vélo. Connectez le vélo avant de partir. |
   | **GPS seul** | GPX et CSV avec lignes horodatées sans télémétrie | Trace GPS sans connexion au vélo, par exemple à pied. |

3. Pour un mode avec GPS, activez la localisation du téléphone, autorisez la localisation précise et démarrez si possible à l’extérieur, avec une vue dégagée du ciel. La trace utilise le GPS du téléphone.
4. Appuyez sur **DÉMARRER** et vérifiez l’état dans **SÉANCE**. Si OLDVTT signale que l’économie d’énergie risque de couper le GPS écran éteint, ouvrez les réglages, désactivez ce mode, revenez dans OLDVTT et appuyez de nouveau sur **DÉMARRER**.
5. À l’arrivée, appuyez sur **ARRÊTER**, puis sur **Arrêter et enregistrer** pour finaliser les fichiers. Ouvrez le dossier choisi dans **Fichiers**.

Le CSV de mesures porte un nom du type `bh_atomx_session_<date_heure>.csv` et contient le bilan final à la ligne `# BILAN`. Le GPX `bh_atomx_track_<date_heure>.gpx` contient les points GPS acceptés et peut être ouvert dans une application de cartographie compatible. Les deux fichiers d’une même séance partagent le même identifiant de date et d’heure.

**Comprendre le bilan.** La distance vélo est calculée à partir du compteur du vélo. La vitesse moyenne totale inclut les arrêts. La moyenne en mouvement exclut les arrêts prolongés détectés et s’appuie sur les données moteur disponibles. Le bilan peut aussi afficher la vitesse max, la cadence, le courant moteur, la température moteur, le couple, la capacité consommée estimée d’après la télémétrie et les codes EBM reçus. `--` indique une mesure indisponible. En mode **GPS seul**, utilisez le GPX dans une application compatible pour calculer la distance à partir des points GPS.

### 4. Recevoir les appels et notifications sur le HUD

- **Appels entrants.** Dans **Réglages → Autorisations du téléphone**, accordez les permissions **Téléphone** et **Journal d’appels** si Android les propose. L’autorisation **Contacts** permet d’afficher un nom enregistré. Selon les informations transmises par Android, le HUD peut afficher le nom, le numéro ou une indication d’appel entrant.
- **SMS, WhatsApp, Signal et autres applications choisies.** Dans **Réglages → Accès aux notifications**, autorisez **BH ATOM X Dev** dans les réglages Android. Revenez dans **Réglages → Choisir les applications**, puis cochez celles à relayer. L’application SMS par défaut et les applications WhatsApp installées sont présélectionnées au premier lancement. Si un réglage Android est désactivé après l’installation de l’APK, consultez l’[aide sur les réglages restreints](https://support.google.com/android/answer/12623953?hl=fr).
- **Batterie du téléphone.** Dans **Réglages → Alerte batterie du téléphone**, activez l’alerte, saisissez un seuil de **1 à 100 %** et choisissez la répétition. L’alerte est transmise au HUD quand le vélo est connecté et que le téléphone, hors charge, atteint le seuil ou passe en dessous.

Les notifications sélectionnées sont relayées automatiquement tant que le vélo est connecté et que le service OLDVTT est actif. Le HUD peut tronquer les textes longs et certains caractères. Des messages rapprochés peuvent se remplacer sur le HUD. Sur le vélo testé, une pression brève sur un bouton de la commande du vélo ferme le message affiché.

### 5. Cartes hors ligne et guidage GPX

1. Dans **GPS → Cartes**, utilisez **Télécharger une carte** pour ouvrir le catalogue Mapsforge. Téléchargez le fichier régional `.map`, puis revenez dans OLDVTT et utilisez **Importer .map**. **Mes cartes** affiche les régions installées. Une carte installée s’affiche hors ligne, selon sa couverture.
2. Appuyez sur **Recentrer** pour afficher votre position sur la carte. Autorisez la localisation précise si Android la demande. Pendant un enregistrement avec GPS, le trajet s’affiche à mesure que les points GPS sont enregistrés.
3. Dans **GPS → Tracés**, importez ou choisissez un GPX pour l’afficher, consulter ses statistiques, le renommer ou le partager. Plusieurs tracés peuvent être affichés en même temps. **Repères** permet de mémoriser une position GPS et de retrouver un point sur la carte.
4. Appuyez sur **GPS → Suivre**, choisissez le tracé, puis **Suivre sur le vélo** pour le HUD ou **Suivre sur la carte** pour le téléphone. Choisissez ensuite le sens. Le guidage sur le HUD nécessite une connexion au vélo et une position GPS exploitable. Le fond de carte est facultatif.
5. Pour le HUD, choisissez un GPX formé d’un seul segment continu. Si le GPX est découpé en plusieurs segments, la fenêtre **Guidage vélo non démarré** indique le fichier concerné et vous demande d’appuyer sur **OK**. Vous pouvez afficher ce GPX sur la carte ou choisir un autre tracé pour le HUD. Vérifiez le démarrage du guidage avant de partir.

### 6. Résoudre un problème

| Symptôme | Vérification |
| --- | --- |
| Le bandeau ne devient pas vert | Réveillez le HUD, rapprochez le téléphone, vérifiez le Bluetooth et ses autorisations, puis appuyez sur **CONNECTER**. Si une autre application est connectée au vélo, déconnectez-la avant de réessayer. |
| Les mesures sont absentes | Attendez les premières données dans **VÉLO** et confirmez que le bandeau est vert. Pour le bilan, vérifiez que les mesures du compteur et du moteur sont reçues pendant la séance. |
| Aucun GPX, ou une trace incomplète | Vérifiez le mode choisi, la localisation précise et l’économie d’énergie. Faites un essai à l’extérieur. Le GPX peut contenir des coupures quand le téléphone ne reçoit pas de position exploitable. |
| Fichiers introuvables | Regardez le dossier indiqué dans **Réglages**. Terminez la séance avec **ARRÊTER**. Si Android a retiré l’accès au dossier, sélectionnez-le de nouveau, puis lancez un court essai. |
| Aucun message sur le HUD | Confirmez la connexion au vélo, l’accès aux notifications d’OLDVTT et les applications cochées. Pour les appels entrants, vérifiez les autorisations du téléphone. Essayez sur un HUD dont le message précédent a été fermé. |



## English

**OLDVTT is an independent Android app by Pierre, designed exclusively for pre-2021 BH AtomX bikes fitted with a HUD display.** This guide covers the **OLDVTT Dev** prerelease. It installs alongside OLDVTT 1.0 and has its own settings and default storage folder.

### 1. Install OLDVTT and connect the bike

1. On your phone, download **OLDVTT-Dev-1.1-beta.1.apk** from the [OLDVTT Dev GitHub prerelease](https://github.com/pcaries/OLDVTT/releases/tag/v1.1-beta.1).
2. Open the downloaded file and follow the installation prompts. If Android asks, allow your browser or file manager to install the APK. You can revoke this permission after installation. [Android Help](https://support.google.com/android/answer/9457058?hl=en)
3. Turn on the bike and its HUD, enable Bluetooth on the phone, and open **BH ATOM X Dev** near the bike. Its home screen shows **OLDVTT Dev**.
4. Tap **Bike disconnected** at the top of the screen and then **Connect**. Grant **Nearby devices** permission on Android 12 and later. On earlier versions, grant precise location permission to allow Bluetooth scanning.
5. Wait for the banner to turn **green** and the first readings to appear. If the connection drops, the app tries to reconnect. **DISCONNECT** in the connection dialog also stops reconnection attempts. Tap **CONNECT** again to resume them.

### 2. Read the screens

| Tab | What it shows |
| --- | --- |
| **HOME** | Current speed, cadence, assist level, bike battery and a ride summary. |
| **BIKE** | Detailed telemetry under **Battery**, **Motor** and **Odometer / Ride**. |
| **RIDE** | Recording mode, session status and ride statistics. |
| **GPS** | Position, offline maps, tracks, waypoints and guidance. |
| **SETTINGS** | Day or Night theme, language, units, recording interval, storage folder, permissions and alerts. |

In **SETTINGS**, choose **Français** or **English**, metric or imperial display units, and a recording interval of **1, 2, 5 or 10 seconds**. CSV files use metric units.

### 3. Record a ride

1. Go to **SETTINGS → Recording folder → Choose folder**. Select a folder that is easy to find in the phone’s **Files** app, such as **Documents/OLDVTT**, and confirm access in Android’s folder picker. This applies to future recordings. By default, files go to OLDVTT’s own app storage, which may be restricted in **Files**.
2. In **RIDE**, select the recording mode.

   | Mode | Files | When to use it |
   | --- | --- | --- |
   | **Bike + GPS** | CSV and GPX | Bike telemetry and a GPS track. Connect the bike before you start. |
   | **Bike without GPS** | CSV | Bike telemetry. Connect the bike before you start. |
   | **GPS only** | GPX and CSV with timestamped rows without telemetry | A GPS track without a bike connection, for example on a walk. |

3. For GPS modes, turn on phone location services, grant precise location access and, if possible, start outdoors with a clear view of the sky. The track uses the phone’s GPS.
4. Tap **START** and check the session status in **RIDE**. If OLDVTT warns that Battery Saver may stop GPS with the screen off, open the settings, turn off Battery Saver, return to OLDVTT and tap **START** again.
5. At the end of the ride, tap **STOP**, then **Stop and save** to finish the files. Open your chosen folder in **Files**.

The measurement CSV has a name like `bh_atomx_session_<date_time>.csv` and includes a final `# BILAN` summary row. The GPX `bh_atomx_track_<date_time>.gpx` contains accepted GPS points and can be opened in a compatible mapping app. Files from the same session share the same date and time identifier.

**Read the summary.** Bike distance comes from the bike’s odometer. Overall average speed includes stops. Moving average speed excludes detected longer stops and depends on available motor data. The summary can also report maximum speed, cadence, motor current, motor temperature, torque, estimated battery capacity used and any EBM codes received. `--` indicates an unavailable reading. In **GPS only** mode, use the GPX in a compatible app to calculate distance from GPS points.

### 4. Receive calls and notifications on the HUD

- **Incoming calls.** Go to **SETTINGS → Phone permissions** and grant **Phone** and **Call logs** permissions if Android offers them. **Contacts** permission lets OLDVTT show a saved name. Depending on the information Android provides, the HUD can show the name, the number or a generic incoming call alert.
- **Texts, WhatsApp, Signal and other selected apps.** Go to **SETTINGS → Notification access** and allow **BH ATOM X Dev** in Android settings. Return to **SETTINGS → Choose apps** and select the apps to forward. The default SMS app and installed WhatsApp apps are preselected on first launch. If Android disables a setting after APK installation, see [Android Help on restricted settings](https://support.google.com/android/answer/12623953?hl=en).
- **Phone battery.** In **SETTINGS → Phone battery alert**, enable the alert, set a threshold from **1 to 100%**, and select a repeat interval. The alert is sent to the HUD when the bike is connected and the phone, while unplugged, reaches or drops below the threshold.

Selected notifications are forwarded automatically while the bike is connected and the OLDVTT service is running. The HUD may truncate long text or some characters. Messages received close together may replace one another on the HUD. On the tested bike, a short press on a bike control button dismisses the displayed message.

### 5. Offline maps and GPX guidance

1. In **GPS → Maps**, select **Download a map** to open the Mapsforge catalogue. Download the regional `.map` file, return to OLDVTT and select **Import .map**. **My maps** lists installed regions. An installed map works offline within its coverage area.
2. Tap **Recenter** to show your position on the map. Grant precise location access if Android asks. When recording with GPS, the screen shows the track as GPS points are recorded.
3. In **GPS → Tracks**, import or select a GPX file to view it, check its statistics, rename it or share it. You can show several tracks at once. **Waypoints** lets you save a GPS location and find it on the map later.
4. Tap **GPS → Follow**, select the track, then choose **Follow on the bike** for the HUD or **Follow on the map** for the phone. Choose the direction. HUD guidance requires a bike connection and a usable GPS fix. A background map is optional.
5. For the HUD, choose a GPX track with one continuous segment. If a GPX has multiple segments, **Bike guidance did not start** names the file and stays visible until you tap **OK**. You can show that GPX on the map or select a different track for the HUD. Check that guidance starts before setting off.

### 6. Troubleshooting

| Symptom | What to check |
| --- | --- |
| The banner does not turn green | Wake the HUD, move the phone closer, check Bluetooth and its permissions, then tap **CONNECT**. If another app is connected to the bike, disconnect it and try again. |
| Readings are missing | Wait for the first readings in **BIKE** and confirm that the banner is green. If the ride summary is missing values, check that odometer and motor readings are received during the session. |
| No GPX, or the track has gaps | Check the recording mode, precise location access and Battery Saver. Try a short recording outdoors. The GPX may have gaps when the phone cannot get a usable GPS fix. |
| Files are missing | Check the folder shown in **SETTINGS**. Finish the session with **STOP**. If Android has revoked folder access, select it again and make a short test recording. |
| No message on the HUD | Check the bike connection, OLDVTT’s notification access and your selected apps. For incoming calls, check the phone permissions. Dismiss the previous message on the HUD before testing again. |
