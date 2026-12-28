# Changelog

## [2.1.3](https://github.com/Studio-Lemon/2fa-login-security/compare/2.1.2...2.1.3) (2026-12-28)


### ⚙️ Miscellaneous Tasks

* **deps-dev:** bump the composer-minor group with 2 updates ([#22](https://github.com/Studio-Lemon/2fa-login-security/issues/22)) ([e7273d8](https://github.com/Studio-Lemon/2fa-login-security/commit/e7273d83ce8e5d98343e4a7255ffde3879dfd5de))
* **deps:** bump the composer-minor group with 2 updates ([#20](https://github.com/Studio-Lemon/2fa-login-security/issues/20)) ([4ba8676](https://github.com/Studio-Lemon/2fa-login-security/commit/4ba867664c99583f63b374186c127bd87a13060b))

## [2.1.2](https://github.com/Studio-Lemon/2fa-login-security/compare/2.1.1...2.1.2) (2026-12-13)


### 🐛 Bug Fixes

* publish as studiolemon/2fa-login-security (C9) ([#19](https://github.com/Studio-Lemon/2fa-login-security/issues/19)) ([ba9c1d2](https://github.com/Studio-Lemon/2fa-login-security/commit/ba9c1d2a96c2ba41557689552d7a5ed1ceeb1cc5))


### ⚙️ Miscellaneous Tasks

* limit GITHUB_TOKEN permissions (S12) ([#17](https://github.com/Studio-Lemon/2fa-login-security/issues/17)) ([6acc14d](https://github.com/Studio-Lemon/2fa-login-security/commit/6acc14dd7f29b6ff729d3a3e10c26c06456b3b82))

## [2.1.1](https://github.com/Studio-Lemon/2fa-login-security/compare/2.1.0...2.1.1) (2026-12-13)


### 🐛 Bug Fixes

* add Update URI header to keep wordpress.org updates out (S16) ([#9](https://github.com/Studio-Lemon/2fa-login-security/issues/9)) ([ead1397](https://github.com/Studio-Lemon/2fa-login-security/commit/ead1397706c83997ba18911c76a2fb8dc25fa202))


### ⚙️ Miscellaneous Tasks

* **deps-dev:** bump the composer-minor group with 5 updates ([#12](https://github.com/Studio-Lemon/2fa-login-security/issues/12)) ([1e83889](https://github.com/Studio-Lemon/2fa-login-security/commit/1e8388974458070d1e5ef1101481ce9a5f3d55ad))
* **deps-dev:** bump webpack ([#13](https://github.com/Studio-Lemon/2fa-login-security/issues/13)) ([172dc4d](https://github.com/Studio-Lemon/2fa-login-security/commit/172dc4d2523103194516fb56e94d43a576dcf1bb))
* raise PHP minimum to 8.3, bump Tested up to 7.2, add Dependabot (C18, C19, C20) ([#10](https://github.com/Studio-Lemon/2fa-login-security/issues/10)) ([48b94ed](https://github.com/Studio-Lemon/2fa-login-security/commit/48b94edccbaf00b3f85f8ee007fa0b44a8c54750))

## [2.1.0](https://github.com/Studio-Lemon/2fa-login-security/compare/2.0.0...2.1.0) (2026-12-12)


### ⛰️ Features

* add plugin update checker workflow ([ed52d8a](https://github.com/Studio-Lemon/2fa-login-security/commit/ed52d8a044d571cb18b8aa00e3fa181655568f0a))


### ⚙️ Miscellaneous Tasks

* pin Studio-Lemon/workflows to v1 ([#8](https://github.com/Studio-Lemon/2fa-login-security/issues/8)) ([c6ec71e](https://github.com/Studio-Lemon/2fa-login-security/commit/c6ec71e9ca70e24b0c5e09a917e9a2df03dadafe))

## [2.0.0](https://github.com/Studio-Lemon/2fa-login-security/compare/2.0.0-beta.5...2.0.0) (2026-11-24)


### ⚙️ Miscellaneous Tasks

* stop prereleasing, release stable 2.0.0 ([b48c74f](https://github.com/Studio-Lemon/2fa-login-security/commit/b48c74f6cb6b14c256887edf4f19bb8d75acdc0b))

## [2.0.0-beta.5](https://github.com/Studio-Lemon/2fa-login-security/compare/2.0.0-beta.4...2.0.0-beta.5) (2026-11-24)


### 🐛 Bug Fixes

* update PluginUpdateChecker to version 6 ([820d31c](https://github.com/Studio-Lemon/2fa-login-security/commit/820d31ce763d46ec775e464c34f949b31a11d3eb))


### ⚙️ Miscellaneous Tasks

* update to PUC v6 ([c1d5de4](https://github.com/Studio-Lemon/2fa-login-security/commit/c1d5de416dfefbc2bf2fbb332505df6bc0be7fd9))

## [2.0.0-beta.4](https://github.com/Studio-Lemon/2fa-login-security/compare/2.0.0-beta.3...2.0.0-beta.4) (2026-09-27)


### 🚜 Refactor

* **models:** remove underscores from helper methods ([1737ee4](https://github.com/Studio-Lemon/2fa-login-security/commit/1737ee49dbf6e3e5220fe5e94ab96ba51bcf4586))
* **request:** rename IP accessor to get_ip ([ebc61ab](https://github.com/Studio-Lemon/2fa-login-security/commit/ebc61abd524a7373d77c759b379555cb9f53426a))
* **settings:** remove underscores from cache helpers ([dca87e2](https://github.com/Studio-Lemon/2fa-login-security/commit/dca87e2753f63cc726ec2c54652ebbc982f5bd10))
* update method names to remove underscores for consistency ([c66feab](https://github.com/Studio-Lemon/2fa-login-security/commit/c66feabae68dc7ba2906fd8eac9362e2efe93c53))
* update method names to remove underscores for consistency ([5f34a26](https://github.com/Studio-Lemon/2fa-login-security/commit/5f34a26064db238668c49c89a66599bf1639d884))

## [2.0.0-beta.3](https://github.com/Studio-Lemon/2fa-login-security/compare/2.0.0-beta.2...2.0.0-beta.3) (2026-09-27)


### 🐛 Bug Fixes

* normalize action hook name for 2FA activation ([73ddd39](https://github.com/Studio-Lemon/2fa-login-security/commit/73ddd3907e259888d8fbc91caa617a620a2a21cc))
* update author URI to point to GitHub repository ([32f945f](https://github.com/Studio-Lemon/2fa-login-security/commit/32f945f6293982a09cd0f70171c43bdd978b91fe))
* update composer.json and composer.lock to include 10up/phpcs-composer and adjust PHP CodeSniffer ruleset ([d6f1957](https://github.com/Studio-Lemon/2fa-login-security/commit/d6f1957a481930341272328d0d75cd017bcc940a))


### 🚜 Refactor

* remove unused verification token methods ([d4918e3](https://github.com/Studio-Lemon/2fa-login-security/commit/d4918e378bdb13e7589806ecbde10002d525b480))
* simplify authentication logic by removing legacy 2FA check ([bb6adab](https://github.com/Studio-Lemon/2fa-login-security/commit/bb6adabbacba6de66d21a935cfb7c008991f7b94))


### ⚙️ Miscellaneous Tasks

* cleanup ([d3ccb77](https://github.com/Studio-Lemon/2fa-login-security/commit/d3ccb77bc3f59599bc0843346a95c67b8712cc37))
* cleanup unused view ([de73c6a](https://github.com/Studio-Lemon/2fa-login-security/commit/de73c6a8acb804cd3dfc63bf939d523321e68e62))
* docs ([b952f19](https://github.com/Studio-Lemon/2fa-login-security/commit/b952f197a4bfbc58f2b2880d7e93e11fe207f971))
* more phpcs ([47a0902](https://github.com/Studio-Lemon/2fa-login-security/commit/47a090215506c529a823cc0df0fe9480c7df64e7))
* phpcs everything ([20c318e](https://github.com/Studio-Lemon/2fa-login-security/commit/20c318e9c9ab1f00410fd24ea3187c8fcf113dd3))
* remove legacy code for old PHP versions ([ebd7861](https://github.com/Studio-Lemon/2fa-login-security/commit/ebd786123ad722e5124edc76c4046c49031aef65))
* update phpcs rules ([c7bae8a](https://github.com/Studio-Lemon/2fa-login-security/commit/c7bae8a602eab8db08e2e4366b0120f7953d2002))

## [2.0.0-beta.2](https://github.com/Studio-Lemon/2fa-login-security/compare/2.0.0-beta.1...2.0.0-beta.2) (2026-09-25)


### 🐛 Bug Fixes

* add extra section for WordPress installation directory in composer.json ([0020b8d](https://github.com/Studio-Lemon/2fa-login-security/commit/0020b8dd5364250cec3e4429df40e6a443a0a40e))
* add missing build:ci script to package.json ([16184b5](https://github.com/Studio-Lemon/2fa-login-security/commit/16184b59d1cda55425d5217373395dcdfcaded15))
* add missing stable version badge to README ([033d140](https://github.com/Studio-Lemon/2fa-login-security/commit/033d1408a7d86a73acd56624852a424ed7e61491))
* add optimize-autoloader and preferred-install settings to composer.json ([f4cf253](https://github.com/Studio-Lemon/2fa-login-security/commit/f4cf2532d1b722cb05602191039d572ede38258a))
* add phpstan configuration files to .gitattributes export-ignore ([8217b30](https://github.com/Studio-Lemon/2fa-login-security/commit/8217b30fff669c4f636d346d1cdb0b936ffc3af2))
* add versioning configuration for prerelease in release-please config ([0802c12](https://github.com/Studio-Lemon/2fa-login-security/commit/0802c128bd8e40a82e4f5cd94d311a7549591e87))
* add yarn.lock to .gitattributes export-ignore ([e816c2c](https://github.com/Studio-Lemon/2fa-login-security/commit/e816c2c767a287d2370386fe7d20467729274159))
* remove deploy_to_satispress option from release workflow ([8f8f767](https://github.com/Studio-Lemon/2fa-login-security/commit/8f8f767407e2a285c416835483e62cb11dc6152e))
* set deploy_to_satispress to false in release workflow ([03db19d](https://github.com/Studio-Lemon/2fa-login-security/commit/03db19dd51751d8114cb63184e8e5dfe906811fb))
* update composer.json and composer.lock to include composer/installers dependency ([fa9c246](https://github.com/Studio-Lemon/2fa-login-security/commit/fa9c24610d0dec514d66ba623baa0ab07363ea2e))
* update remote_host variable syntax in release workflow ([541f2b7](https://github.com/Studio-Lemon/2fa-login-security/commit/541f2b72ebd02deba431aec38ee9c7881219b0fd))
* update type in composer.json to wordpress-plugin ([d48a97c](https://github.com/Studio-Lemon/2fa-login-security/commit/d48a97ca7c701ba9c3e34ae3006c9f905f0102be))


### 📚 Documentation

* add section on how to install via composer ([b0ebc9e](https://github.com/Studio-Lemon/2fa-login-security/commit/b0ebc9ee77a750c47406e569b783e7e213100915))


### ⚙️ Miscellaneous Tasks

* add health files ([be79593](https://github.com/Studio-Lemon/2fa-login-security/commit/be79593c8e13620984d573a066424bc6168d7ccc))
* migrate to yarn ([ba48d98](https://github.com/Studio-Lemon/2fa-login-security/commit/ba48d98dd0476be701d81bb941f86ee0917e40be))
* update workflow ([07bcd5a](https://github.com/Studio-Lemon/2fa-login-security/commit/07bcd5adf63e9681cc0821be400c736b8dd1915c))

## 2.0.0-beta.1 (2026-09-25)


### ⛰️ Features

* add Controller_TFAuthLS for managing two-factor authentication ([c3effac](https://github.com/Studio-Lemon/2fa-login-security/commit/c3effac48b8e202de9bb8d0fd60e96eb6077dad2))
* add Dutch translation ([71ae98b](https://github.com/Studio-Lemon/2fa-login-security/commit/71ae98b4a719f35d8aca074107bea819833497c0))
* add YahnisElsts PluginUpdateChecker ([def38d9](https://github.com/Studio-Lemon/2fa-login-security/commit/def38d90848bee0577e4046200c58fc4e75784a2))
* cleanup duplicate css so that there is no overlap between the global and admin css. ([713c4a1](https://github.com/Studio-Lemon/2fa-login-security/commit/713c4a1f9e8d438653c0e571e1d43a97a9201f5b))


### 🐛 Bug Fixes

* recover some needed css ([be9f11f](https://github.com/Studio-Lemon/2fa-login-security/commit/be9f11f32a3ba11b6c286bed8dcc52d341689f55))
* update controller file reference and remove copyright notice ([fe6cfe8](https://github.com/Studio-Lemon/2fa-login-security/commit/fe6cfe89f1510ac30484784a710be223e651d0db))
* update PHP requirement from 7.0 to 8.1 for compatibility ([189ed47](https://github.com/Studio-Lemon/2fa-login-security/commit/189ed4770a88ff5b30d4bf7587e01ccd78b78a15))
* update POT-Creation-Date and correct line references in translation file ([7dfb4e8](https://github.com/Studio-Lemon/2fa-login-security/commit/7dfb4e875d387f5c3f9386d8177f92596ec66094))
* update translation object to a name that works ([c91c37f](https://github.com/Studio-Lemon/2fa-login-security/commit/c91c37f058505fa3a14636198302f3481828a755))


### 🚜 Refactor

* complete 2fa-login-security text-domain rename ([02b7fd6](https://github.com/Studio-Lemon/2fa-login-security/commit/02b7fd6ee5d75f2db27cb6e0eba300f8456a4980))
* improve code formatting and consistency in JavaScript controller ([d37955f](https://github.com/Studio-Lemon/2fa-login-security/commit/d37955ffaf9db1814522ce40992e7d6e84d5a58c))
* initialize 2fa fork bootstrap and disable legacy integrations ([eaaafab](https://github.com/Studio-Lemon/2fa-login-security/commit/eaaafab02ba0af8af635bd498b0bbdbf28b61ddd))
* remove allowlist 2fa bypass ([cd84f1b](https://github.com/Studio-Lemon/2fa-login-security/commit/cd84f1b5919be7dde0316e74a5a59582f294c122))
* remove font awesome dependency ([5f611a9](https://github.com/Studio-Lemon/2fa-login-security/commit/5f611a92455b2698e1548f63c4c70e9e96a41369))
* remove recaptcha subsystem ([b03b93f](https://github.com/Studio-Lemon/2fa-login-security/commit/b03b93f0993cd7498f9637afbb7698e4f1daf8d1))
* remove redundant translation string for WooCommerce customer role ([0bdb275](https://github.com/Studio-Lemon/2fa-login-security/commit/0bdb275bb8d6c5a570819a862aba6e30b8d9c14b))
* remove remaining wordfence core references ([c61273e](https://github.com/Studio-Lemon/2fa-login-security/commit/c61273e48ac9141bcda20f319cf3d0472a4372d8))
* remove shortcode management feature ([225c10b](https://github.com/Studio-Lemon/2fa-login-security/commit/225c10b785a00aa53ffd9a48c43355ed11f38a27))
* remove unused '.wordfenceTopTab.active' style for cleaner CSS ([7ed0e4e](https://github.com/Studio-Lemon/2fa-login-security/commit/7ed0e4ec97ce8b6c09e206452772ca29c22cfc8c))
* remove unused assets, classes, and code paths for cleaner project structure ([1fc2e43](https://github.com/Studio-Lemon/2fa-login-security/commit/1fc2e4327095b89ba80970ae0aab65cc693d2e24))
* remove unused Controller_Javascript class and related i18n script files for cleaner project structure ([b66a3e7](https://github.com/Studio-Lemon/2fa-login-security/commit/b66a3e74b8054fed20b3e2d70ea38b76f48bac76))
* remove unused cron controller for cleaner codebase ([7ce1a65](https://github.com/Studio-Lemon/2fa-login-security/commit/7ce1a65ab19ee27b687c14e62e6f550866db997f))
* remove unused CSS file for cleaner codebase ([c0b7613](https://github.com/Studio-Lemon/2fa-login-security/commit/c0b7613a69393611e4fe37ad34d8045af2d28dad))
* remove unused image assets for cleaner project structure ([8041c73](https://github.com/Studio-Lemon/2fa-login-security/commit/8041c73307fb8974f6b6bd285c42be9841818ef9))
* remove unused ionicons font file for cleaner project structure ([c3d90a0](https://github.com/Studio-Lemon/2fa-login-security/commit/c3d90a0dfac4cf242aa7b01212db3293abfe9a5f))
* remove unused javascript controller file for cleaner project structure ([6815e2e](https://github.com/Studio-Lemon/2fa-login-security/commit/6815e2e2b83deaea69cacf48253f857eff31695f))
* remove unused persistent notice dismissal mechanism and related code ([414aa50](https://github.com/Studio-Lemon/2fa-login-security/commit/414aa5036ab2e84d3f913dccd66843d7e3cf7fa7))
* remove unused styles for cleaner CSS ([c066ded](https://github.com/Studio-Lemon/2fa-login-security/commit/c066dedd3fb3c4b2738dd764990f246e65cf601b))
* remove woocommerce integration paths ([8f57bfa](https://github.com/Studio-Lemon/2fa-login-security/commit/8f57bfa49d9862198bcb8a0eb48f5ab6f8573f7a))
* remove XML-RPC options and related code for enhanced security ([a7e9774](https://github.com/Studio-Lemon/2fa-login-security/commit/a7e97741d1350f79d3f3e5cdb9a5c2f0997d5eef))
* rename 'wordfence-ls' to '2fa-ls' for consistency across scripts and styles ([63ac034](https://github.com/Studio-Lemon/2fa-login-security/commit/63ac0340c63f6421e211d5103736087a52969c42))
* rename phpcs and phpcbf scripts for consistency and clarity ([2b301aa](https://github.com/Studio-Lemon/2fa-login-security/commit/2b301aa7b35b6de99905b95f2a871a86eb944413))
* replace vue settings with native admin ui ([284501a](https://github.com/Studio-Lemon/2fa-login-security/commit/284501aca70587e9beeee42bf9d09393b9898122))
* update package names in docblocks and improve code formatting ([c4f0ec7](https://github.com/Studio-Lemon/2fa-login-security/commit/c4f0ec746dbcb6c21f7e5215505ed46b1af11852))
* update support URLs for better clarity and consistency ([28d6fa0](https://github.com/Studio-Lemon/2fa-login-security/commit/28d6fa01530e3a54af7ac3bbde170e05541fffeb))
* update translation object name for consistency ([c393e9a](https://github.com/Studio-Lemon/2fa-login-security/commit/c393e9ab65debf1127b6eb69333c9984bb0e8e30))


### 📚 Documentation

* add how-to guide for enabling two-factor authentication ([2de1b14](https://github.com/Studio-Lemon/2fa-login-security/commit/2de1b148d11ea53cf0f1153b39a8573c9a5493eb))
* update README and how-to guide for clarity and accuracy ([a6ca15c](https://github.com/Studio-Lemon/2fa-login-security/commit/a6ca15c0f238c616a5587302fa8a3a8055d404ef))


### ⚙️ Miscellaneous Tasks

* add rector ([4994a59](https://github.com/Studio-Lemon/2fa-login-security/commit/4994a5973321b2ae678ad11b5e4ae2c035650d17))
* baseline snapshot from wordfence-login-security 1.1.16 ([443fd0b](https://github.com/Studio-Lemon/2fa-login-security/commit/443fd0b6309fa2a17e2ddd240d20176a70a3c53b))
* cleanup ([8c7cf38](https://github.com/Studio-Lemon/2fa-login-security/commit/8c7cf38ce54499c1760983dc8b289a0b7c792914))
* cleanup dead code ([3151b50](https://github.com/Studio-Lemon/2fa-login-security/commit/3151b50f2278b9cad766cd4a3b9524de3a83c780))
* cleanup dead css ([9bf7d63](https://github.com/Studio-Lemon/2fa-login-security/commit/9bf7d63697609248f684590843a5805b8e1a871b))
* remove icon font ([b1f1d41](https://github.com/Studio-Lemon/2fa-login-security/commit/b1f1d41bc043989f0bf8bf1b00168fd771de5eb0))
* remove unused .wfls-notice styles for cleaner CSS ([ebae0c2](https://github.com/Studio-Lemon/2fa-login-security/commit/ebae0c27dec15b0be3048011996664ff1133dbde))
* remove unused constants and update support URL to GitHub ([5380c6d](https://github.com/Studio-Lemon/2fa-login-security/commit/5380c6d39b3a6b105f377d4b991bdcac3b29ec92))
* run rector ([9d73000](https://github.com/Studio-Lemon/2fa-login-security/commit/9d73000a025ea6671241e36778982ac6baa7e8b7))
* run rector ([1cffa9a](https://github.com/Studio-Lemon/2fa-login-security/commit/1cffa9a7a7637f197879655db861e088efac50d3))
* scaffold source css and js assets ([434e821](https://github.com/Studio-Lemon/2fa-login-security/commit/434e8212b4b3e0f3350a4cf5dd0089419e29249e))
* snapshot current refactor and switch to enqueue-based asset versioning ([9486e26](https://github.com/Studio-Lemon/2fa-login-security/commit/9486e2618bb3f6cc318508fa7543a9be612a9862))
* update 2FA code label and tooltip text for clarity ([f4bd100](https://github.com/Studio-Lemon/2fa-login-security/commit/f4bd1002d96e3b1b64e293e180d9fba57cdce583))
* update composer and add phpcs configuration for improved coding standards ([1c8680a](https://github.com/Studio-Lemon/2fa-login-security/commit/1c8680ab4406e294ca659b4a11cc1adb1bea6f38))
* update package.json to include translation scripts ([4988edc](https://github.com/Studio-Lemon/2fa-login-security/commit/4988edc9ffaef441c1ff15e7a482c9fdf8b115d3))
