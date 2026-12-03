# Changelog

All notable changes to this project will be documented in this file.

## [4.2.0](https://github.com/mahmoud-nb/surge.ui/compare/v4.1.0...v4.2.0) (2026-12-03)


### ✨ Features

* plugin à la carte, CSS par composant et correctifs des retours sur 4.1.0 ([a1b13bb](https://github.com/mahmoud-nb/surge.ui/commit/a1b13bb45376e41406cbdfd8d8360e638a555a3a))


### 📚 Documentation

* toutes les props documentées, vérification stricte ([4d2a068](https://github.com/mahmoud-nb/surge.ui/commit/4d2a0689c041611e158d4593e5fca4bd7d0c3ca5))


### 🐛 Bug Fixes

* **docs:** barre latérale sous l'en-tête, sa barre de défilement ne passe plus dessous ([5b437fa](https://github.com/mahmoud-nb/surge.ui/commit/5b437fa96f07c341d32be9949ad0f8ff8ca63025))
* **docs:** le menu mobile de l'en-tête s'ouvre de nouveau ([9826d15](https://github.com/mahmoud-nb/surge.ui/commit/9826d1533b2ee815d1f7614b362e087332202917))
* remove emoji ([22f4f3c](https://github.com/mahmoud-nb/surge.ui/commit/22f4f3c4a9ec134d5fe52f4afb980af357e58078))
* **types:** props sans effet marquées obsolètes ([c9f75e5](https://github.com/mahmoud-nb/surge.ui/commit/c9f75e50f706083e0607131f28c57b1fd16fc71e))

## [4.1.0](https://github.com/mahmoud-nb/surge.ui/compare/v4.0.0...v4.1.0) (2026-11-27)


### ✨ Features

* guide AGENTS.md pour les assistants IA, livré dans le paquet ([656d004](https://github.com/mahmoud-nb/surge.ui/commit/656d004cd51638fa817b26513b505daacfc52576))
* manifeste d'API `dist/api.json` généré depuis les types ([e767af5](https://github.com/mahmoud-nb/surge.ui/commit/e767af50de1630949f018a69a2a2b934d60509bd))


### 📚 Documentation

* corrige les props documentées absentes du code ([c87d755](https://github.com/mahmoud-nb/surge.ui/commit/c87d7557aa695bfe5acc2cb7209773d55085fe67))
* llms.txt, llms-full.txt et pages Markdown pour les assistants IA ([6db0007](https://github.com/mahmoud-nb/surge.ui/commit/6db000771bd1361701af10d9486ae6d43fdae4a4))
* publie /api.json et le signale aux assistants IA (llms.txt, page Assistants IA) ([1b95d9f](https://github.com/mahmoud-nb/surge.ui/commit/1b95d9f458fd03b137ade7c0094a5f170d36f6c2))

## [4.0.0](https://github.com/mahmoud-nb/surge.ui/compare/v3.3.0...v4.0.0) (2026-11-27)


### ⚠ BREAKING CHANGES

* API retirées, avec leur remplacement :
- useTheme().toggleTheme() : toggleMode() ;
- setTheme('light' | 'dark') et le type DeprecatedThemeName : setTheme('default')
  puis setThemeMode(), types ThemeName et ThemeMode ;
- accessibility.trapFocus() : createFocusTrap() ou useFocusTrap() ;
- accessibility.announceToScreenReader() : announce() ou useAnnouncer() ;
- option separator: true de SuDropdown : { type: 'separator' } ou
  separatorBefore: true ;
- prop zIndex de SuDialog (sans effet) : à supprimer.

### ♻️ Code Refactoring

* déplace la bibliothèque dans package/vue ([672c0cd](https://github.com/mahmoud-nb/surge.ui/commit/672c0cd39a1eb01d3fb542eee0f0daecfec1edc4))
* retire les API dépréciées pendant la 3.x ([dc78f00](https://github.com/mahmoud-nb/surge.ui/commit/dc78f003f1dd9ce9196850a2e83daf3ff4f32afc))


### ✨ Features

* composants de données et de contenu (Stat, Timeline, Rating, Prose, CopyButton, CodeBlock) ([13dd89e](https://github.com/mahmoud-nb/surge.ui/commit/13dd89ec530ea6b87d3367ab7c23a4945a3d358c))
* composants de structure d'application (AppShell, NavMenu, PageHeader, ThemeToggle, SkipLink) ([138623f](https://github.com/mahmoud-nb/surge.ui/commit/138623fc500a0d2967b06aca2692182f4c203342))
* publie la bibliothèque sous le nom `@surgeui/vue` ([fd73ac8](https://github.com/mahmoud-nb/surge.ui/commit/fd73ac8494cf51ea7d78f6f63a8336bde9917611))


### 📚 Documentation

* migre la documentation vers `@surgeui/vue` et ajoute le guide de migration vers la 4.0 ([abfa3b2](https://github.com/mahmoud-nb/surge.ui/commit/abfa3b240ebb631667cc1b0b7e886e2fbf60f8d1))
* nouveau thème de la documentation ([b4abbd6](https://github.com/mahmoud-nb/surge.ui/commit/b4abbd61b1d06b217cf80dcc314fe8850665ec9e))
* pages AppShell, NavMenu, PageHeader, ThemeToggle et SkipLink (FR et EN) ([ab63939](https://github.com/mahmoud-nb/surge.ui/commit/ab6393934df32f5c69f5ca0e28e8e30d85558033))
* pages Stat, Timeline, Rating, Prose, CopyButton, CodeBlock et useClipboard (FR et EN) ([727e0d3](https://github.com/mahmoud-nb/surge.ui/commit/727e0d3afbc1328405ca6c4ea6557e720ba3144c))
* **storybook:** page d'accueil, ordre de la barre latérale et version ([3c8d3c3](https://github.com/mahmoud-nb/surge.ui/commit/3c8d3c3eadc62fe6e19e5e167b105eceb5677271))
* **storybook:** vitrines Global lisibles en sombre et en RTL ([c3b44f8](https://github.com/mahmoud-nb/surge.ui/commit/c3b44f8f4889cb567f9d284ca310629d7899c588))


### 🐛 Bug Fixes

* entrée CommonJS `dist/index.umd.cjs` et vérification des types ([918911d](https://github.com/mahmoud-nb/surge.ui/commit/918911d5541f5bae3891d45dd866d65a54b0ba58))

## [3.3.0](https://github.com/mahmoud-nb/surge.ui/compare/v3.2.0...v3.3.0) (2026-11-26)


### ✨ Features

* **Badge:** pastille de statut `dot` et `pulse` ([ddfc191](https://github.com/mahmoud-nb/surge.ui/commit/ddfc191ee16a0425b0bdcdc534e8b3969ac5fe13))
* **links:** prop `to` pour les liens du routeur ([3866e69](https://github.com/mahmoud-nb/surge.ui/commit/3866e691c6b88c1959fdaf54ba3a8b7276219b76))
* **rtl:** positions start / end du Toaster et du FloatButton, classe su-flip-rtl ([9624545](https://github.com/mahmoud-nb/surge.ui/commit/96245456ec3c5ba468e10208f930641560bcb307))
* **styles:** préréglage Tailwind 4 (`@surgeui/ds-vue/tailwind.css`) ([0cce9c2](https://github.com/mahmoud-nb/surge.ui/commit/0cce9c2e55e7275113d163ecc7b0bdb663111900))
* **Tabs:** onglets par identifiant, panneau unique et navigation ([5e89d12](https://github.com/mahmoud-nb/surge.ui/commit/5e89d123274a30993abf6412361b7b4faf10d0d0))


### 🐛 Bug Fixes

* **rtl:** propriétés logiques dans Avatar, Price, ToggleGroup, Collapse et Progress ([0ce779b](https://github.com/mahmoud-nb/surge.ui/commit/0ce779b8246621da66086cc8167e26f8f56d44a1))
* **Slider:** fonctionne en lecture de droite à gauche ([5b50dba](https://github.com/mahmoud-nb/surge.ui/commit/5b50dba73aa715ba496646d43db08cadcd11d824))
* **styles:** retire la règle charset de style.layer.css ([abe6772](https://github.com/mahmoud-nb/surge.ui/commit/abe6772ac3a75b7633d8fa884a9d1035743552f4))


### 📚 Documentation

* guides RTL et Nuxt ([d6d945a](https://github.com/mahmoud-nb/surge.ui/commit/d6d945ad6b2e8117a71cc684885ca81591b765ee))
* liens du routeur, onglets, Badge, positions logiques et préréglage Tailwind ([8e4b1d2](https://github.com/mahmoud-nb/surge.ui/commit/8e4b1d2c7e0afc4823a6bc47cf614ad7c04259cd))
* répare les tableaux de la prop teleport ([a2285a5](https://github.com/mahmoud-nb/surge.ui/commit/a2285a5c85fc274c6f5a061e154fc533760a2777))

## [3.2.0](https://github.com/mahmoud-nb/surge.ui/compare/v3.1.0...v3.2.0) (2026-11-26)


### ⚡ Performance Improvements

* **package:** déclare sideEffects (CSS seulement) ([0a75933](https://github.com/mahmoud-nb/surge.ui/commit/0a75933cc3ff7e60aef732d96fa0fd0ab0334a45))


### ✨ Features

* **locale:** option locale 'auto' qui suit <html lang> ([b855e36](https://github.com/mahmoud-nb/surge.ui/commit/b855e36500d733d93a534f05c499ecaaacca333a))
* **locales:** ajoute la locale arabe (locales.ar) ([2a4cad4](https://github.com/mahmoud-nb/surge.ui/commit/2a4cad48e0fc0e670231e71c056b8ef281ba1117))
* **styles:** publie style.layer.css, la feuille dans la couche CSS surgeui ([806e49a](https://github.com/mahmoud-nb/surge.ui/commit/806e49a213b305f065e288eb9c467f17e0777bf2))
* **types:** types des composants globaux (`@surgeui/ds-vue/global`) ([37e72cd](https://github.com/mahmoud-nb/surge.ui/commit/37e72cd6a5fc1c60602c6cd725c968f1d85c21de))


### 🐛 Bug Fixes

* **a11y:** n'annonce plus chaque bouton comme une bascule ([a520bf5](https://github.com/mahmoud-nb/surge.ui/commit/a520bf5bb2a7f3513ea97a98faef7785d0e496ca))
* **DatePicker:** relit les dates en chiffres arabes-indiens ([067592f](https://github.com/mahmoud-nb/surge.ui/commit/067592f6a587c8ebbb22b499c634ce88986f4727))
* **Dialog:** rend le <dialog> dans <body>, à l'abri du CSS du parent ([ca09d65](https://github.com/mahmoud-nb/surge.ui/commit/ca09d65880e714041a493998319dfb6b905b09c5))
* **Dropdown:** un seul id, sur le déclencheur, et séparateurs explicites ([c515b82](https://github.com/mahmoud-nb/surge.ui/commit/c515b82f120e578fba66a64f7d6b81d00cc9b4a5))
* exporte et enregistre SuPopover ([9c2e7b9](https://github.com/mahmoud-nb/surge.ui/commit/9c2e7b9689d73a43591e567457479e211b549227))
* **Price:** formate dans la langue des composants ([92edc94](https://github.com/mahmoud-nb/surge.ui/commit/92edc94888ea255c144903bd1709502ee4878609))
* **Tabs:** recale l'indicateur quand le sens de lecture change ([9ccd40b](https://github.com/mahmoud-nb/surge.ui/commit/9ccd40b987e7a757a0db7392d9f1b6f89fa7adf4))
* **theme:** replis sans data-theme ou data-theme-mode, classe .dark ([643f0d7](https://github.com/mahmoud-nb/surge.ui/commit/643f0d7e13a98036dafc2db96507ff4df2f77870))


### 📚 Documentation

* affiche la version et les notes de version dans la navigation ([55fcd9f](https://github.com/mahmoud-nb/surge.ui/commit/55fcd9fdceb82a623c52943660c5772bc75c9d74))
* corrige les incohérences de l'accueil et de l'installation ([09abc4a](https://github.com/mahmoud-nb/surge.ui/commit/09abc4ac6c9b8276e970ab22720e25bb483ad32e))
* Tailwind, mode sombre, types globaux et langue auto ([93ff0b2](https://github.com/mahmoud-nb/surge.ui/commit/93ff0b26ebe8f396d742db8487fe4df5f1206313))
* teleport, séparateurs du Dropdown, locale arabe et Price ([42b1d03](https://github.com/mahmoud-nb/surge.ui/commit/42b1d030344e5d218017122101bc93f3d88683a3))

## [3.1.0](https://github.com/mahmoud-nb/surge.ui/compare/v3.0.2...v3.1.0) (2026-11-05)


### 🐛 Bug Fixes

* **Dialog:** applique la prop role sur l'élément <dialog> ([fc7da53](https://github.com/mahmoud-nb/surge.ui/commit/fc7da53bbdb43ccf89ad00a0be0a8b2b29451844))


### 📚 Documentation

* affiche les démos des pages /en avec la locale anglaise ([4a8894e](https://github.com/mahmoud-nb/surge.ui/commit/4a8894e3cc2bac03bef2a14c8542f2ce4c0cb4bd))


### ✨ Features

* ajoute Checkbox, Tooltip, Toast, Skeleton, Breadcrumb et Pagination ([b83ac51](https://github.com/mahmoud-nb/surge.ui/commit/b83ac51d7b9e5babb6bd70d995e03948c74ae6c8))
* ajoute DataTable, Calendar, DatePicker, TreeView et CommandPalette ([4700583](https://github.com/mahmoud-nb/surge.ui/commit/47005837e28e779eeb6ca7c021a12a0724bceac8))
* ajoute NumberInput, Autocomplete, Stepper, ConfirmDialog, Tag et utilitaires ([0d12305](https://github.com/mahmoud-nb/surge.ui/commit/0d1230536ecd9adc09e775d4c9c02ac2e43c63c7))
* **Calendar:** choix du mois et de l'année depuis le titre ([7b8979e](https://github.com/mahmoud-nb/surge.ui/commit/7b8979e020e772776ab88262874e0f8ca6bfa109))

### [3.0.2](https://github.com/mahmoud-nb/surge.ui/compare/v3.0.1...v3.0.2) (2026-10-26)


### ♻️ Code Refactoring

* rename `SurgeUpDS` to `SurgeUI` across documentation and codebase ([4dbc9bf](https://github.com/mahmoud-nb/surge.ui/commit/4dbc9bf98d1dd42f913de9184b8f8178b28b2285))

### [3.0.1](https://github.com/mahmoud-nb/surge.ui/compare/v3.0.0...v3.0.1) (2026-10-26)


### 📚 Documentation

* **CLAUDE:** procédure de release et publication automatique ([5ec1684](https://github.com/mahmoud-nb/surge.ui/commit/5ec1684781d70fb8d100de41c742d2ca004760f6))
* **Dialog:** déclare l'état des démos pour qu'elles s'ouvrent ([df91fb8](https://github.com/mahmoud-nb/surge.ui/commit/df91fb826e653d16d95f2708018167368a021cdd))
* imports et prérequis corrigés dans les guides et exemples ([d0eb010](https://github.com/mahmoud-nb/surge.ui/commit/d0eb010f4c1cadc90230da578553b41a757ede57))
* **readme:** README de la librairie et du dépôt à jour pour la 3.0 ([2f43c66](https://github.com/mahmoud-nb/surge.ui/commit/2f43c66c6cceb870826f62839de695aac15007c4))


### 🐛 Bug Fixes

* **Dialog:** titre et description protégés des styles de la page hôte ([ce50d98](https://github.com/mahmoud-nb/surge.ui/commit/ce50d9853d2b7452c900ebe449adbeba3d802bb9))
* **package:** types TypeScript résolus via le champ exports ([0b9606f](https://github.com/mahmoud-nb/surge.ui/commit/0b9606f618a2a636c1841cc2bd4d6baf8bc03d01))
* **Price:** décimales en exposant réduites et alignées en haut ([b9cc9c6](https://github.com/mahmoud-nb/surge.ui/commit/b9cc9c6dbc3b9979b6008642e5647c5f3a4c167a))
* **Slider:** pas de halo au survol d'une poignée désactivée ou en lecture seule ([d9cd09a](https://github.com/mahmoud-nb/surge.ui/commit/d9cd09a1e74cb2ecd6cc1be76a41db884334bd73))

## [3.0.0](https://github.com/mahmoud-nb/surge.ui/compare/v2.3.0...v3.0.0) (2026-10-25)


### ⚠ BREAKING CHANGES

* **Dialog:** la prop `zIndex` est sans effet (le dialog s'ouvre dans la couche supérieure du navigateur) et l'overlay en `div` est remplacé par `::backdrop`.
* **ui:** SuButton a désormais `type="button"` par défaut : passer `type="submit"` pour soumettre un formulaire.
* **ui:** SuSwitch est rendu dans un `<button>` au lieu d'un `<div>`.
* **ui:** peer dependency `vue ^3.5.0` (utilisation de `useId`).
* **ui:** `styles/_main.scss` n'existe plus : importer `styles/abstracts`.


### 🗑️ Deprecations

* `accessibility.announceToScreenReader()` : utiliser `announce()` ou `useAnnouncer()` (l'ancienne fonction délègue au nouveau mécanisme).
* `accessibility.trapFocus()` : utiliser `useFocusTrap()` ou `createFocusTrap()` (l'ancienne fonction délègue au nouveau piège).

### ♻️ Code Refactoring

* **Slider,FileUpload:** nouveau style et suppression des styles dupliqués ([ff2ad4b](https://github.com/mahmoud-nb/surge.ui/commit/ff2ad4ba7ad770dc95eade5dd63fed4a24a22b10))
* **styles:** ajoute des motifs SCSS partagés pour boutons, popovers et menus ([949a159](https://github.com/mahmoud-nb/surge.ui/commit/949a159a87c39e462258864b0c2d2fcdf6afaabf))
* **ui:** centralise le SCSS, ajoute des tokens de surface et corrige les formulaires ([8237d89](https://github.com/mahmoud-nb/surge.ui/commit/8237d89b79d878b991e19789d3f18432bd06af5e))


### 🐛 Bug Fixes

* **FloatButton:** la prop offset s'applique à toutes les largeurs ([811748a](https://github.com/mahmoud-nb/surge.ui/commit/811748a13602bae32e98ea5e01cdf5b4890fffaf))
* **Popover:** déclenchement au focus, mode contrôlé et superposition modale ([23cf483](https://github.com/mahmoud-nb/surge.ui/commit/23cf4835e19cc48f69e7bb656c01328aa8423ee4))


### 📚 Documentation

* **CLAUDE:** tests, addon a11y et useFloatingPosition ([9fb434d](https://github.com/mahmoud-nb/surge.ui/commit/9fb434d3b2e4e58eca1dbce222a750b617749c1d))
* **composables:** useFocusTrap, useDismiss et useListNavigation ([46c874e](https://github.com/mahmoud-nb/surge.ui/commit/46c874e47955a237ff6bca30340baa6e171399a0))
* **composables:** useLocale, useFormField et useAnnouncer ([b5d966f](https://github.com/mahmoud-nb/surge.ui/commit/b5d966f6aafa46916f3d8dee73acdafd215c6b21))
* **layouts:** page GridLayout ([ebe072c](https://github.com/mahmoud-nb/surge.ui/commit/ebe072c15842c8f89cf83d178c0d107327d185d8))
* **layouts:** pages des layouts et cadre de démonstration ([6d1d90e](https://github.com/mahmoud-nb/surge.ui/commit/6d1d90eb00de989513b1c2dc890795002b05fe6c))
* **storybook:** stories des layouts ([a963c47](https://github.com/mahmoud-nb/surge.ui/commit/a963c47371c6dd5c5ded6ea980a8716ae656090a))
* **storybook:** story du GridLayout ([b0b3cd1](https://github.com/mahmoud-nb/surge.ui/commit/b0b3cd1b39b9edc257ad7e8eef8246a03114bd5c))


### ✨ Features

* **Accordion:** ajoute le mode attaché et revoit le style ([27453e7](https://github.com/mahmoud-nb/surge.ui/commit/27453e77d06fe3fed228a833c55c893e8c7dfa1f))
* **actions:** nouveau style de Dropdown, FloatButton et OtpInput ([b792264](https://github.com/mahmoud-nb/surge.ui/commit/b7922647508058e122790f347c0b4d1cdb462767))
* **Avatar,Progress:** nouveau style des avatars et barres de progression ([b1e6a4c](https://github.com/mahmoud-nb/surge.ui/commit/b1e6a4cd642d38dc7f2909fdbcd7a23d58d4a636))
* **Badge,Alert:** nouveau style des étiquettes et des alertes ([cf86a33](https://github.com/mahmoud-nb/surge.ui/commit/cf86a33c8d03f4631e6a9bbfd3bcc3019faad502))
* **Card,Dialog:** nouveau style des conteneurs ([328b61f](https://github.com/mahmoud-nb/surge.ui/commit/328b61f80af5192de5c8d031b35891923ad82aad))
* **components:** libellés traduisibles et liaison automatique aux champs ([a740099](https://github.com/mahmoud-nb/surge.ui/commit/a7400992c8aeae3c9c319d7517f98c98d3d85ea2))
* **components:** navigation clavier et fermeture unifiées ([5452894](https://github.com/mahmoud-nb/surge.ui/commit/545289416d2a4fb5f04137e28041f7232659b2fc))
* **composables:** ajout de useFloatingPosition ([f3c2c79](https://github.com/mahmoud-nb/surge.ui/commit/f3c2c79f5fd53a2dd76466b8d7d312b51b2c676a))
* **composables:** annonces, locale et contexte de champ ([84d22b6](https://github.com/mahmoud-nb/surge.ui/commit/84d22b610f075966c61c8cd55911e30c541097de))
* **composables:** piège à focus, fermeture par couches et navigation clavier ([9eb5163](https://github.com/mahmoud-nb/surge.ui/commit/9eb5163d8c0a137d92c38fbb3ed2fe9c0bc5a4ca))
* **Dialog:** passage à l'élément natif <dialog> ([81fd4c8](https://github.com/mahmoud-nb/surge.ui/commit/81fd4c81ce5656dce24e55ae6315631e2cf8d2e2))
* **display:** alignement de Image, Heading, Panel, Price et Spinner sur les tokens ([57386c8](https://github.com/mahmoud-nb/surge.ui/commit/57386c8a6150da479d381d399242055b67f02ee7))
* **forms:** nouveau style des boutons, champs et listes de sélection ([83ee376](https://github.com/mahmoud-nb/surge.ui/commit/83ee376f1c6cf96e8ef26115cc56e390df8f967e))
* **forms:** nouveau style des cases à cocher et boutons radio ([30ef1a9](https://github.com/mahmoud-nb/surge.ui/commit/30ef1a93b0be1c02ca5d4a6ee339d8d2345b7d23))
* **Link,LinkGroup:** nouveau style et annonce des liens externes ([0d85699](https://github.com/mahmoud-nb/surge.ui/commit/0d85699b24e3b76333588369ec62180d7dd80c7c))
* **Popover,Dropdown:** positionnement flottant avec retournement automatique ([63c546f](https://github.com/mahmoud-nb/surge.ui/commit/63c546f7d829f1acd5539f9a2bb7828d06d26e0c))
* **SelectBox:** motif combobox accessible, saisie rapide et liste flottante ([0324d19](https://github.com/mahmoud-nb/surge.ui/commit/0324d19ecef87b49aab7570bb7a7ae9eea58a30c))
* **styles:** requêtes de conteneur et motifs communs des layouts ([55fdafe](https://github.com/mahmoud-nb/surge.ui/commit/55fdafe224c96c29f3dc75d34aada91eddec42a9))
* **Switch,Toggle:** nouveau style et option de marge du Switch ([f714489](https://github.com/mahmoud-nb/surge.ui/commit/f7144895022728774af1f5b3f0cd306bb153ffeb))
* **Tabs:** indicateur animé et variantes revues ([17ea0ce](https://github.com/mahmoud-nb/surge.ui/commit/17ea0ce89c9cd2e216a2f38edabd3ff28af36a89))
* **templates:** ajout de huit layouts mobile first ([b19d3e3](https://github.com/mahmoud-nb/surge.ui/commit/b19d3e39a2c709ddd68f515a0bb210ec44f614f9))
* **templates:** GridLayout remplace l'ancien Grid ([45b1a7c](https://github.com/mahmoud-nb/surge.ui/commit/45b1a7c0b0be0554f565db93d1427cbd23e5d447))

## [2.3.0](https://github.com/mahmoud-nb/surge.ui/compare/v2.2.0...v2.3.0) (2026-06-09)


### ✨ Features

* add Card component with various features and documentation ([d9bd6c6](https://github.com/mahmoud-nb/surge.ui/commit/d9bd6c6741d50c12ae42c4395cb7812e5fc28b7e))
* add documentation for useBreakpoint, useCustomTheme, and useTheme composables in both French and English ([f110915](https://github.com/mahmoud-nb/surge.ui/commit/f110915b9475f0061629d9ef5a5eabf31ff48af7))
* add launch configuration for Storybook and update parentId for formulaires ([2f02b9c](https://github.com/mahmoud-nb/surge.ui/commit/2f02b9c0bcc0e643a0353474905d73c974a56ac7))
* add OtpInput and OtpInputField components with customizable features ([59104e8](https://github.com/mahmoud-nb/surge.ui/commit/59104e81991355aa734cfdb7b81be3103c7f2c71))
* add usePrice composable and Price component for reactive price formatting ([4d93bed](https://github.com/mahmoud-nb/surge.ui/commit/4d93bed5c82d9517db8135ec4de913b4314b596b))
* update components documentation for Card component with detailed architecture, props, and accessibility features ([d841cc5](https://github.com/mahmoud-nb/surge.ui/commit/d841cc54d3809851933b4128d1004d0f959306f1))
* update composables documentation and add Price component details ([8ad4d5a](https://github.com/mahmoud-nb/surge.ui/commit/8ad4d5ac774c681eedff9cbcdffaae072e9b1afe))

## [2.2.0](https://github.com/mahmoud-nb/surge.ui/compare/v2.1.0...v2.2.0) (2026-05-20)


### 🐛 Bug Fixes

* fix mcp windows settings ([0f5b4a2](https://github.com/mahmoud-nb/surge.ui/commit/0f5b4a2f17af3181dded6e193a687a7554923686))
* mcp settings ([c2667fc](https://github.com/mahmoud-nb/surge.ui/commit/c2667fc1fe1ec80b81f75df505680cf37d911fd3))
* reset deprecated themes ([9359cb1](https://github.com/mahmoud-nb/surge.ui/commit/9359cb1795fb4012bf25a8de24e09e40765ffa08))
* standardize default values in documentation across components ([c866271](https://github.com/mahmoud-nb/surge.ui/commit/c866271128ff16a32aedb972baedcfa2c7e06d22))


### ✨ Features

* add 'Getting Started' and 'Démarrage rapide' guides with navigation updates ([321129c](https://github.com/mahmoud-nb/surge.ui/commit/321129c4d090f94c84a37f120fd5c4dc2296abee))
* add commands for generating component stories and synchronizing documentation ([f878fa3](https://github.com/mahmoud-nb/surge.ui/commit/f878fa36fc067e13bf71c0286ecf9bccd1b942f1))
* add component thrad ([844f695](https://github.com/mahmoud-nb/surge.ui/commit/844f6959463bed3a28bffd4e5a905876fecca261))
* add metadata for new themes (default, forest, ocean, sunset) and update theme system documentation ([2c22ef5](https://github.com/mahmoud-nb/surge.ui/commit/2c22ef52f1d8f55076ac84f6aa9c907d01afeacf))
* add new AI agents and skills ([0b9f4c9](https://github.com/mahmoud-nb/surge.ui/commit/0b9f4c911a57d33f66e6af9328c8b2cf9bcd439a))
* add publish script to package.json for public access ([5459311](https://github.com/mahmoud-nb/surge.ui/commit/54593111f9bda794631b0bca284d007555d337dc))
* add Toggle and ToggleGroup components with documentation and stories ([337e143](https://github.com/mahmoud-nb/surge.ui/commit/337e143c76a6fbc1d4e90691f746abdb4ae98410))
* add useBreakpoint composable for responsive design and update project structure ([b0142a7](https://github.com/mahmoud-nb/surge.ui/commit/b0142a776168c0c32105217de13d96601a8c0969))
* enhance documentation with new components and structure updates ([b3c9d93](https://github.com/mahmoud-nb/surge.ui/commit/b3c9d932be18dce8865d9dd8d12ea2ba9a35b271))
* update theme statistics and documentation; increment update counts and adjust content lengths ([4f3e097](https://github.com/mahmoud-nb/surge.ui/commit/4f3e097c3fbde5343cd700b3898f21a1f61da1a3))
* update theme styles and tokens for forest, ocean, and sunset themes; remove dark and light theme files ([648d191](https://github.com/mahmoud-nb/surge.ui/commit/648d191abcc5354e8ed91b61459721ce222e22ec))

## [2.1.0](https://github.com/mahmoud-nb/surge.ui/compare/v2.0.0...v2.1.0) (2026-05-09)


### 📚 Documentation

* add CLAUDE.md for Claude Code onboarding ([30c6da9](https://github.com/mahmoud-nb/surge.ui/commit/30c6da93e0f011e052559ae1794b1b0cb08ba582))


### 🐛 Bug Fixes

* **a11y:** implement WCAG contrast ratio, i18n required label, fix dialog aria conflict ([43130ef](https://github.com/mahmoud-nb/surge.ui/commit/43130ef322c608f3a3532c67bd2b0e33899a3659))
* add formulaires metadata and update SliderField styles for improved UI consistency ([1f64dba](https://github.com/mahmoud-nb/surge.ui/commit/1f64dbae201d71c062d72c95e39c8a04ad18b6f7))
* use import.meta.env for Vite compat, kebab-case slot props, formatting ([095b989](https://github.com/mahmoud-nb/surge.ui/commit/095b9898a4d50961321cf448e46f06d95b4d2618))


### ✨ Features

* add default, forest, ocean, and sunset themes with light and dark modes ([1087498](https://github.com/mahmoud-nb/surge.ui/commit/10874984156eaf7dc0d7ad0b0a6c800f5bece4c7))
* add formulaires sub thread ([8c4c9c8](https://github.com/mahmoud-nb/surge.ui/commit/8c4c9c865b11479133b51f948bd5078c0036ac5c))
* add settings for thread-mind MCP, update package version to 2.0.0, and refactor environment variable loading in config files ([9812635](https://github.com/mahmoud-nb/surge.ui/commit/98126352062b3f63d9d9e422b9090ae14a25f6a8))
* add size prop to form fields and update inputRef accessors for better compatibility ([47c6e80](https://github.com/mahmoud-nb/surge.ui/commit/47c6e8003ba96d1af0dd9f330ac63bb87172e274))
* add themes section to the thread structure and create themes metadata file ([430fd12](https://github.com/mahmoud-nb/surge.ui/commit/430fd1277a4dd7321616269dc7a742a9d7230c70))
* enhance accessibility for input components by adding aria labels and roles for prefix/suffix elements ([d465483](https://github.com/mahmoud-nb/surge.ui/commit/d465483256f9e72344d70e95cb7ad23f8bf53def))
* quality improvements — i18n props, stable IDs, a11y fixes, stories & docs ([c902a01](https://github.com/mahmoud-nb/surge.ui/commit/c902a01becd1313c40b36d5a659e7dadd80a2159))
* update .gitignore, add Claude context management files, and refactor environment variable loading ([bd823df](https://github.com/mahmoud-nb/surge.ui/commit/bd823df2a47e05322fe712a777d663654da930d1))
* update readme file ([edcc1dd](https://github.com/mahmoud-nb/surge.ui/commit/edcc1dd3df632dabf32c38ad18c6e5bbdefd06c6))
* update theme mode options to include 'system' and remove 'auto' ([2545792](https://github.com/mahmoud-nb/surge.ui/commit/25457927130e94f239afc266f3151ed7610487e1))

## [2.0.0](https://github.com/mahmoud-nb/surge.ui/compare/v1.0.5...v2.0.0) (2026-03-07)


### ♻️ Code Refactoring

* **FormField:** update class naming convention and improve structure ([3b72762](https://github.com/mahmoud-nb/surge.ui/commit/3b72762087e28c8d805db6e0eb63858208bf0d17))
* **SelectBox:** update class naming convention and remove unused dir prop ([da2079a](https://github.com/mahmoud-nb/surge.ui/commit/da2079a0d207387123d5843047f7854911e22082))


### 🐛 Bug Fixes

* (theme) somes fixies ([7eba59d](https://github.com/mahmoud-nb/surge.ui/commit/7eba59d640e7fa11f52f87900192b79f8914ab1b))
* **docs:** fix use of slot props on vitepress pag ([e1d8b99](https://github.com/mahmoud-nb/surge.ui/commit/e1d8b9950c01e3c28e5bbf7bd354926ef3dafb53))
* **docs:** Update docs ([6d6fd00](https://github.com/mahmoud-nb/surge.ui/commit/6d6fd007afb224f9e8c5fa0188b8da2282067435))
* **docs:** Update docs ([6147408](https://github.com/mahmoud-nb/surge.ui/commit/614740863bec1cf2de9ce625da9c0e17a762eeba))


### ✨ Features

* (Accordion) migrate to new design systeme ([8306c0c](https://github.com/mahmoud-nb/surge.ui/commit/8306c0c065df57bc5535f0a75675a349fc80c759))
* (migrate) Avatar, accordion, AvatarGroup ([9ca3039](https://github.com/mahmoud-nb/surge.ui/commit/9ca3039e2b39b882fb86cc82ecb7a97a4fb35dc2))
* add and configure environment variables ([044df7d](https://github.com/mahmoud-nb/surge.ui/commit/044df7dbbd42a25ab4d0820dc03ab9a6b0061f16))
* add exemple + docs theme ([609c9ef](https://github.com/mahmoud-nb/surge.ui/commit/609c9efb2f656d78a96c6c04c9ee10517d5f9d98))
* add focus states for primary and secondary colors in dark, forest, ocean, sunset themes ([4e93ae3](https://github.com/mahmoud-nb/surge.ui/commit/4e93ae3b463ba200ce5e9f14aabc614d43fa8504))
* add Input component with full HTML type support, prefixes/suffixes, and accessibility features ([bceb065](https://github.com/mahmoud-nb/surge.ui/commit/bceb065d4d442845a8cf4211636075f7c8c053c6))
* add Slider component with dual-range support, tooltips, and accessibility features ([446c778](https://github.com/mahmoud-nb/surge.ui/commit/446c7780954219df8988dc08daeab21df4916d62))
* add SuTextarea component with advanced features and accessibility support ([93a404e](https://github.com/mahmoud-nb/surge.ui/commit/93a404e7b02a598f6e1cd8fd9bbd40d2b37fe327))
* **docs:** update component documentation with new SelectBox, RadioGroup, and CheckboxGroup components ([be55f91](https://github.com/mahmoud-nb/surge.ui/commit/be55f91ffebedcb7783557b04ccf5268332b60ed))
* enhance Icon component with dynamic loading and accessibility improvements ([40275be](https://github.com/mahmoud-nb/surge.ui/commit/40275bec7e0a6d41e5b4e297014cd2715e2123ca))
* **FormField:** add slot support for label and message rendering ([818f941](https://github.com/mahmoud-nb/surge.ui/commit/818f941039355bab747f9a26e0259437396d28d0))
* **formFieldGroup:** rename FormFields to FormFieldGroup and update documentation ([c169a50](https://github.com/mahmoud-nb/surge.ui/commit/c169a502b226cebb48a0c20a713a6877ff08ce10))
* **Icons:** bind args to Icon component in InButton story for improved flexibility ([bbace28](https://github.com/mahmoud-nb/surge.ui/commit/bbace2844229b0c173578a339744c6afbd8d1034))
* Implement comprehensive design system with themes and tokens ([032ac65](https://github.com/mahmoud-nb/surge.ui/commit/032ac65bc53a0f70b93265821f6395f5458d9c05))
* implement global theme management with dynamic preview and theme selector components ([87f96c8](https://github.com/mahmoud-nb/surge.ui/commit/87f96c80dce9d27685d94d71a9ff125815ab8119))
* **input:** add name attribute to Input component and update documentation examples ([cdb9282](https://github.com/mahmoud-nb/surge.ui/commit/cdb92828cdc67fd3c9c8a8582501258419aeca19))
* **Link:** add external link handling and improve story examples ([8556fbb](https://github.com/mahmoud-nb/surge.ui/commit/8556fbb9d353ca7c56535926b6eb2428170b9f06))
* **link:** update Link component to support 'top' icon display option and enhance documentation examples ([e5df58e](https://github.com/mahmoud-nb/surge.ui/commit/e5df58e67d443e80d185a675d66fbe568a91d975))
* Refactor Heading and Panel components for improved structure and add shadow variables ([15889c3](https://github.com/mahmoud-nb/surge.ui/commit/15889c3e3f71b9fb358aaaa819bfb7118ed0cd84))
* rename style folder ([3717ee5](https://github.com/mahmoud-nb/surge.ui/commit/3717ee5e32a9d3f38159534e188e4d53b8766559))
* update .gitignore ([affc039](https://github.com/mahmoud-nb/surge.ui/commit/affc0396e76d4ce55295b588ef4ae6094996c835))
* update components theme ([438069f](https://github.com/mahmoud-nb/surge.ui/commit/438069f2e6a90c92a60d71eae56fe29adba39c56))
* update components to use new design tokens and improve styling consistency across Button, SliderField, Alert, Dialog, Tabs, Grid, and GridCell ([2782517](https://github.com/mahmoud-nb/surge.ui/commit/2782517b770080e2d52daddc38d24dbf500eb700))
* update styles in ButtonGroup, Collapse, Dropdown, and FloatButton components to use new design tokens and improve responsiveness ([823ace4](https://github.com/mahmoud-nb/surge.ui/commit/823ace4bc2ad9f910219ca98e314df20ca88a4de))
* update styles in FileUploadField, FormFieldGroup, LinkGroup, Password, and Popover components to use new design tokens and improve responsiveness ([ce9b909](https://github.com/mahmoud-nb/surge.ui/commit/ce9b90956fd8bec9929d3c8fbdc0df80ef42650d))
* update styles to use new design tokens and improve responsiveness ([8d56de3](https://github.com/mahmoud-nb/surge.ui/commit/8d56de3ca7c0dac5d163a812e4dfb52f563b0ea7))

## [1.2.0](https://github.com/mahmoud-nb/surge.ui/compare/v1.0.5...v1.2.0) (2025-12-20)


### 🐛 Bug Fixes

* **docs:** Update docs ([6d6fd00](https://github.com/mahmoud-nb/surge.ui/commit/6d6fd007afb224f9e8c5fa0188b8da2282067435))
* **docs:** Update docs ([6147408](https://github.com/mahmoud-nb/surge.ui/commit/614740863bec1cf2de9ce625da9c0e17a762eeba))


### ♻️ Code Refactoring

* **FormField:** update class naming convention and improve structure ([3b72762](https://github.com/mahmoud-nb/surge.ui/commit/3b72762087e28c8d805db6e0eb63858208bf0d17))
* **SelectBox:** update class naming convention and remove unused dir prop ([da2079a](https://github.com/mahmoud-nb/surge.ui/commit/da2079a0d207387123d5843047f7854911e22082))


### ✨ Features

* add and configure environment variables ([044df7d](https://github.com/mahmoud-nb/surge.ui/commit/044df7dbbd42a25ab4d0820dc03ab9a6b0061f16))
* add Input component with full HTML type support, prefixes/suffixes, and accessibility features ([bceb065](https://github.com/mahmoud-nb/surge.ui/commit/bceb065d4d442845a8cf4211636075f7c8c053c6))
* add Slider component with dual-range support, tooltips, and accessibility features ([446c778](https://github.com/mahmoud-nb/surge.ui/commit/446c7780954219df8988dc08daeab21df4916d62))
* add SuTextarea component with advanced features and accessibility support ([93a404e](https://github.com/mahmoud-nb/surge.ui/commit/93a404e7b02a598f6e1cd8fd9bbd40d2b37fe327))
* enhance Icon component with dynamic loading and accessibility improvements ([40275be](https://github.com/mahmoud-nb/surge.ui/commit/40275bec7e0a6d41e5b4e297014cd2715e2123ca))
* **FormField:** add slot support for label and message rendering ([818f941](https://github.com/mahmoud-nb/surge.ui/commit/818f941039355bab747f9a26e0259437396d28d0))
* **formFieldGroup:** rename FormFields to FormFieldGroup and update documentation ([c169a50](https://github.com/mahmoud-nb/surge.ui/commit/c169a502b226cebb48a0c20a713a6877ff08ce10))
* **Icons:** bind args to Icon component in InButton story for improved flexibility ([bbace28](https://github.com/mahmoud-nb/surge.ui/commit/bbace2844229b0c173578a339744c6afbd8d1034))
* implement global theme management with dynamic preview and theme selector components ([87f96c8](https://github.com/mahmoud-nb/surge.ui/commit/87f96c80dce9d27685d94d71a9ff125815ab8119))
* **Link:** add external link handling and improve story examples ([8556fbb](https://github.com/mahmoud-nb/surge.ui/commit/8556fbb9d353ca7c56535926b6eb2428170b9f06))
* **link:** update Link component to support 'top' icon display option and enhance documentation examples ([e5df58e](https://github.com/mahmoud-nb/surge.ui/commit/e5df58e67d443e80d185a675d66fbe568a91d975))

## [1.1.0](https://github.com/mahmoud-nb/surge.ui/compare/v1.0.5...v1.1.0) (2025-12-01)


### 🐛 Bug Fixes

* **docs:** Update docs ([6d6fd00](https://github.com/mahmoud-nb/surge.ui/commit/6d6fd007afb224f9e8c5fa0188b8da2282067435))
* **docs:** Update docs ([6147408](https://github.com/mahmoud-nb/surge.ui/commit/614740863bec1cf2de9ce625da9c0e17a762eeba))


### ✨ Features

* add and configure environment variables ([044df7d](https://github.com/mahmoud-nb/surge.ui/commit/044df7dbbd42a25ab4d0820dc03ab9a6b0061f16))
* enhance Icon component with dynamic loading and accessibility improvements ([40275be](https://github.com/mahmoud-nb/surge.ui/commit/40275bec7e0a6d41e5b4e297014cd2715e2123ca))
* **Icons:** bind args to Icon component in InButton story for improved flexibility ([bbace28](https://github.com/mahmoud-nb/surge.ui/commit/bbace2844229b0c173578a339744c6afbd8d1034))
* implement global theme management with dynamic preview and theme selector components ([87f96c8](https://github.com/mahmoud-nb/surge.ui/commit/87f96c80dce9d27685d94d71a9ff125815ab8119))
* **Link:** add external link handling and improve story examples ([8556fbb](https://github.com/mahmoud-nb/surge.ui/commit/8556fbb9d353ca7c56535926b6eb2428170b9f06))
* **link:** update Link component to support 'top' icon display option and enhance documentation examples ([e5df58e](https://github.com/mahmoud-nb/surge.ui/commit/e5df58e67d443e80d185a675d66fbe568a91d975))

### [1.0.5](https://github.com/mahmoud-nb/surge.ui/compare/v0.0.1-beta.0...v1.0.5) (2025-11-22)


### 🐛 Bug Fixes

* lint fix ([85d5708](https://github.com/mahmoud-nb/surge.ui/commit/85d57088237face7818e5a6742ea3151443fdedb))
* **Panel:** Update Panel type ([5d22b58](https://github.com/mahmoud-nb/surge.ui/commit/5d22b58c9f38829552dd6e98fe3d4be1e26e79f0))
* **storybook:** fix storybook config ([687054f](https://github.com/mahmoud-nb/surge.ui/commit/687054fe8d54f34d0e852b06409445a7349c697d))
* unify projects versions ([aaa5243](https://github.com/mahmoud-nb/surge.ui/commit/aaa524380d005801bf5023ee79b32da8207f0b5d))
* update Heading component styles and correct mixin naming ([4c387c5](https://github.com/mahmoud-nb/surge.ui/commit/4c387c51b0431b697f61008564219524075cc148))

### [0.0.1](https://github.com/mahmoud-nb/surge.ui/compare/v0.0.1-beta.0...v0.0.1) (2025-11-21)


### Bug Fixes

* lint fix ([85d5708](https://github.com/mahmoud-nb/surge.ui/commit/85d57088237face7818e5a6742ea3151443fdedb))
* update Heading component styles and correct mixin naming ([4c387c5](https://github.com/mahmoud-nb/surge.ui/commit/4c387c51b0431b697f61008564219524075cc148))

## [1.0.0] - 2025-11-15
### Added
- Initial beta release of the SurgeUI Vue Design System.
- Core component architecture following Atomic Design (Atoms, Molecules, Organisms).
- Base SCSS structure with semantic tokens and theming support.
- Vue 3 + TypeScript composables and internal utilities.
- Accessibility-first implementation (WCAG AA).

### Notes
- This release is intended entirely for testing and solution optimization. The goal is to explore different technical approaches in order to identify the best way to build and structure the design system.

- Therefore, this is not a **stable** release. The first officially stable version will be **2.0.0**