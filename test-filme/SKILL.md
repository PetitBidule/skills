---
name: test-filme
description: Tester filmé — rejouer un parcours dans une installation Dolibarr locale (C:\Dev\<projet>) avec Playwright et en livrer la vidéo .webm. À utiliser pour vérifier un ticket ou un correctif dans le navigateur, ou quand l'utilisateur demande une vidéo, une démo ou une preuve du test.
---

# Test filmé Dolibarr

Outil commun à tous les projets : `C:\Dev\outils\playwright\` (Playwright + Chrome du poste, enregistrement vidéo). Mode d'emploi détaillé : `C:\Dev\outils\playwright\README.md` ; API : `lib/dolibarr.js`.

Uniquement sur une installation **locale** : le scénario crée et modifie de vraies données.

## Étapes

### 1. Cible

- URL et compte : `.env` pour l'ENMP (`http://enmp`, admin). Autre projet : URL dans son `CLAUDE.md` (souvent `http://localhost/<projet>`), compte à demander à l'utilisateur s'il n'est pas connu, puis passé à `scenario({ url, user, pass })`.
- Données réelles : choisir dans la base locale les enregistrements (ids) que le parcours va utiliser.

Terminé quand : URL, compte et ids sont connus.

### 2. Scénario

Fichier `C:\Dev\outils\playwright\scenarios\<projet>\<ticket>_<sujet>.js` :

```js
import { scenario } from '../../lib/dolibarr.js';

await scenario({ projet: 'enmp', nom: '142_enregistrement_examen' }, async (s) => {
  await s.legende('1. Connexion');
  await s.connexion();
  await s.legende('2. Modifier l\'examen');
  await s.aller('/custom/enmp/examen_card.php?id=12&action=edit');
  await s.page.fill('input[name="label"]', 'Examen test');
  await s.page.click('input[name="save"]');
  await s.page.waitForLoadState();
  await s.capture('apres_enregistrement');
});
```

- Une `legende` par étape, avec les libellés exacts affichés à l'écran (lire le `.lang`) : la vidéo sert à l'utilisateur et au client.
- Une `capture` après chaque résultat attendu : c'est ce que tu lis pour vérifier.
- Vérifier le résultat attendu dans le scénario (`expect`-like : `if (!(await s.page.locator(…).count())) throw new Error('…')`) pour que l'échec soit visible dans la vidéo.

Pièges Dolibarr :
- Boutons d'action : `a.butAction` / `input.button` — cibler par texte affiché (`s.page.click('a.butAction:has-text("Modifier")')`).
- Confirmations (popup jQuery UI) : `s.page.click('.ui-dialog-buttonpane button:has-text("Oui")')`. Confirmations natives : `s.page.on('dialog', d => d.accept())` avant le clic.
- Listes select2 : cliquer `#select2-<id>-container`, taper dans `.select2-search__field`, puis `Enter`.
- Messages après enregistrement : `.jnotify-notification` (erreur : `.jnotify-notification-error`), ou `div.error`.
- Après un clic qui recharge la page : `await s.page.waitForLoadState()`.

### 3. Exécution

```bash
cd C:/Dev/outils/playwright && node scenarios/<projet>/<fichier>.js
```

Sans fenêtre par défaut ; `HEADED=1` en variable d'environnement pour voir le navigateur. Code de sortie 1 = scénario en échec (vidéo conservée, bandeau « ÉCHEC », capture `echec`).

### 4. Vérification

Lire chaque capture listée en sortie et la confronter au résultat attendu. Si le scénario échoue à cause du scénario lui-même (sélecteur, attente), le corriger et relancer ; si c'est l'application, c'est un résultat de test.

Terminé quand : chaque étape a sa capture conforme, ou l'écart est identifié et expliqué.

### 5. Livraison

Donner à l'utilisateur le chemin complet de la vidéo (`C:\Dev\outils\playwright\videos\<projet>\….webm`) et le verdict, étape par étape.
