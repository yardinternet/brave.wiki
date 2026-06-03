1. Update WordPress naar `6.2.*`, Gravity Forms naar `^2.7.3` en Yard Blocks naar `^1.13.2`:

```
composer require johnpbloch/wordpress "6.2.*" johnpbloch/wordpress-core "6.2.*" plugin/gravityforms "^2.7.3" plugin/yard-blocks "^1.13.2"
```

2. Update `@yardinternet/gutenberg-core` naar de laatste versie (momenteel: `^1.4.23`)

3. Check of er `unregisterBlockType()` functie in het project staat. Zo ja, voeg dan deze blocks toe aan de array:

```
'core/post-author-name',
'core/page-list-item',
'wpseopress/how-to',
'wpseopress/how-to-step',
'wpseopress/local-business-field',
'wpseopress/local-business',
'wpseopress/faq-block',
'wpseopress/sitemap',

```
...en voeg een extra check toe: 

```
coreBlocks.forEach( ( block ) => {
    if ( wp.blocks.getBlockType( block ) ) unregisterBlockType( block );
} );
```

4. Check of Yard | Scheduled Blocks plugin in het project staat. Zo ja, verwijder deze en vervang hem met de Block Visibility plugin

```
composer require wpackagist-plugin/block-visibility
```

5. Check of het Gutenberg component `ServerSideRender` in het project staat. Wordt deze geïmporteerd uit het `@wordpress/components` package? Verander deze naar `@wordpress/server-side-render` en verander de named import naar een default import, dus zonder haakjes:

```
import ServerSideRender from '@wordpress/server-side-render'
```