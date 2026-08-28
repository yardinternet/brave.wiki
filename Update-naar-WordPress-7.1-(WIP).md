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
