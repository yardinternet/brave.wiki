## ⚙️ Development
1. Update WordPress naar `6.5.*`, voeg `sentry/sentry-laravel` toe en update alle plugins:

- Fusion:
```
composer update && composer require johnpbloch/wordpress "6.5.*" johnpbloch/wordpress-core "6.5.*" sentry/sentry-laravel
```

- Sage:
```
composer update && composer require roots/wordpress "6.5.*" sentry/sentry-laravel --with-all-dependencies
```

2. Voeg de `sentry.php` config toe middels dit script:

```
mkdir "repo_temp_dir" && cd "repo_temp_dir"
git clone --branch main --depth 1 --filter=blob:none --no-checkout git@github.com:yardinternet/yard-gist.git . && git sparse-checkout init --cone && git sparse-checkout set wp-upgrade-guide-files/sentry.php && git checkout
mv wp-upgrade-guide-files/sentry.php "$(git -C "$(dirname "$(pwd)")" rev-parse --show-toplevel)/config/sentry.php"
cd .. && rm -rf "repo_temp_dir"
```

3. Voeg aan alle `theme.json` files deze key toe aan het `settings` object:

```
"shadow": {
    "defaultPresets": false
},
```

## 🚀 Na deployment

1. Log in op acceptatie **en** productieserver, en verander `SENTRY_DSN=` naar

```
SENTRY_LARAVEL_DSN=
```