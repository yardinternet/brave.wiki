## TODO's: 

### Enqueue Block editor assets

Alle `enqueue_block_editor_assets` hooks moeten veranderd worden naar `enqueue_block_assets`. Dit komt omdat WordPress 7.1 geforceerd de editor als iframe toont vanaf 7.1. Zie https://developer.wordpress.org/block-editor/how-to-guides/enqueueing-assets-in-the-editor/#editor-content-scripts-and-styles 

Check:
- Yard Blocks ✅
- Yard Gutenberg
- Alle (Fusion) projecten
- Meer? 

### apiVersion 3

In `gutenberg-core` moeten alle blokken naar apiVersion 3 gezet worden. Goed checken of alles nog werkt. Zie https://developer.wordpress.org/block-editor/reference-guides/block-api/block-api-versions/block-migration-for-iframe-editor-compatibility/.


### OpenPub & OpenPDC: hook toevoegen

- https://github.com/yardinternet/hollandskroon-openpdc/commit/1e77cee05c18a085c908d39b034550302537c0d8#diff-05518f55e98bcfb44a058b53513d2d997f1fb3a6d3ac5f1f2f015754cf4c2f99R73

### OpenPub & OpenPDC: bug oplossen

https://openpub.gouda.owc-accept.yard.nl/wp-admin/post.php?post=24208&action=edit

In zowel de OpenPub als OpenPDC kun je geen WYSIWYG editor aanklikken (zie bijv. interne informatie). Workaround is Advanced TinyMCE Plugin installeren en die twee vinkjes aan te zetten, maar dat is geen oplossing. 
