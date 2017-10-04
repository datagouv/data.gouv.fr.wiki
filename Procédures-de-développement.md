Cette page contient quelques procédures pour les développeurs.

## Récupérer le livrable d'un build CircleCI

Si vous avez besoin de tester le resultat d'un build ou de le déployer sur un plateforme,
vous pouvez récupérer le [wheel](https://wheel.readthedocs.io/) produit directement sur CircleCI.

Rendez-vous sur la page de CircleCI qui correspond à l'organisation souhaitée ([opendatateam](https://circleci.com/gh/opendatateam) ou [etalab](https://circleci.com/gh/etalab)) et:

1. Cliquez sur **Workflow**
2. Choisissez le project qui vous intéresse (**ex:** `udata`)
3. Cliquez sur le workflow qui vous intéresse (typiquement `{master|pull/xxx|feature/xxx}/n°build build`)
4. Cliquez sur l'étape **dist**
5. Affichez l'onglet **Artifacts**
6. Déroulez l'arborescence pour découvrir l'artefact à télécharger

[[/images/screenshots/circleci-download-artifact-1.png]]

[[/images/screenshots/circleci-download-artifact-2.png]]

[[/images/screenshots/circleci-download-artifact-3.png]]
