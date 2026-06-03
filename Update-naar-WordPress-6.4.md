## ⚙️ Development
1. Update alle plugins, WordPress naar `^6.4.1`, Yard Blocks naar `^1.15`, The Events Calendar naar "^6.2", Fusion Framework naar `^5.0.0` en installeer de nieuwe Sites Monitor plugin:
```cmd
composer update && composer require johnpbloch/wordpress "6.4.*" johnpbloch/wordpress-core "6.4.*" yard/fusion "^5.0.0" plugin/yard-blocks "^1.15" wpackagist-plugin/sites-monitor
```
2. Volg de [Fusion Framework upgrade guide](https://github.com/yardinternet/fusion-framework/blob/master/UPGRADING.md#from-v4012-to-v500).

3. Check of er Tribe Events templates in het project staan. Zo ja, verplaats ze naar de root van het thema met `git mv`:
```
git mv ./htdocs/wp-content/themes/theme-fusion/templates/tribe ./htdocs/wp-content/themes/theme-fusion/tribe
```
4. Update alle `@yardinternet/gutenberg-*` packages naar de laatste versie: 

   - Installeer eenmalig `npm install -g npm-check-updates`. 
   - Voer dit command uit waar de `package.json` staat.
```
ncu -u --packageFile package.json '@yardinternet/gutenberg-*' && npm install
```
5. Search-replace `fa-twitter` naar `fa-x-twitter`. 
6. Search-replace `fa-square-twitter` naar `fa-square-x-twitter`.

## 🚀 Deployment

1. Deploy naar acceptatie. Voer direct onderstaande wp cli commands uit.

**Voor single sites:**
```
wp eval "update_option('template', str_replace('/templates', '', get_option('template')));"
```
**Voor multisites:**
```
wp site list --field=url | xargs -n1 -I % wp --url=% eval "update_option('template', str_replace('/templates', '', get_option('template')));"
```

2. Deploy naar production. Voer direct weer bovenstaande wp cli command uit.

Let op, onderstaande hoeft **niet** uitgevoerd te worden op gemeentes. Sites Monitor hoeft daar niet geactiveerd te worden.

3. Ga naar `/wp-admin/plugins.php` en activeer Sites Monitor
4. Ga naar `/wp-admin/options-general.php?page=wp-sites-monitor` en voer onderstaande gegevens in. 

```
URL: https://sites-v2.yard.nl
Username: Minda
Password: zie 1Password
```

