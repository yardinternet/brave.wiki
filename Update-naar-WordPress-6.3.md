1. Update WordPress naar 6.3 en Yard Blocks naar `^1.14.2`:
```cmd
composer require johnpbloch/wordpress "6.3.*" johnpbloch/wordpress-core "6.3.*" plugin/yard-blocks "^1.14.2"
```

2. Update `@yardinternet/gutenberg-core` en `@yardinternet/gutenberg-editor-components` naar de laatste versie

```cmd
npm install @yardinternet/gutenberg-core@latest @yardinternet/gutenberg-editor-components@latest
```

3. Check of er `unregisterBlockType()` functie in het project staat. Zo ja, voeg dan deze block toe aan de array:

```js
'core/details',
```

4. Check of `Font Awesome 5 Pro` in het project staat. Zo ja, doe dan een search & replace naar `Font Awesome 6 Pro`

5. Voeg `->set('keep_releases', 1)` toe aan de accept host in `deploy.php`

```php
host('accept02.yard.nl')
    ->stage('accept')
    ->user('webdev')
    ->set('deploy_path', '/data/www/accept-sites/yard/demo-fusion')
    ->set('keep_releases', 1)
    ->set('domain', 'demo-fusion.accept02.yard.nl');
```