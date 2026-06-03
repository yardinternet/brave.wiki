1. Voeg de volgende repos toe

```json
{
  "type": "vcs",
  "url": "git@github.com:yardinternet/nutshell.git"
},
{
  "type": "vcs",
  "url": "git@github.com:yardinternet/plugin-wordfence-mysqli-storage-engine.git"
},
```

2. Update WordPress en alle plugins:

```sh
composer remove roots/wp-password-bcrypt wpackagist-plugin/sites-monitor && composer require roots/wordpress "6.8.*" wp-cli/wp-cli-bundle yard/nutshell yard/wordfence-mysqli-storage-engine wpackagist-plugin/relay --update-with-dependencies && composer update 
```

3. Update alle `@yardinternet/*` npm packages:
```sh
ncu -u --packageFile package.json '@yardinternet/*' --target latest && npm install
```
> `command not found: ncu`? Installeer via `npm install -g npm-check-updates`

4. Verplaats de `\Yard\Nutshell\bootloader()->boot();` call in `functions.php` naar binnen een `after_setup_theme` hook met priority `0`:

```
add_action('after_setup_theme', function () {
	\Yard\Nutshell\bootloader()->boot();
}, 0);
```
5. Als het project Sentry heeft, pas de Sentry configuratie dan aan voor correcte logging naar de terminal icm `yard/logger`:

Op Mac:
```sh
sed -i '' -e  "s/\['single'\]/\['single', 'stderr'\]/" config/logging.php
```

Op Linux:
```sh
sed -i -e  "s/\['single'\]/\['single', 'stderr'\]/" config/logging.php
```

6. Deploy naar accept en productie

Activeer Relay (in een multisite kan dit enkel op netwerkniveau) en genereer een API key in de instellingen van Relay. Zorg dat deze key op accept en productie gelijk is zodat een WP migrate de key niet veranderd. Vul deze key in op [Sites Accept](https://sites-accept.yard.nl/) en [Sites Prod](https://sites.yard.nl/) 