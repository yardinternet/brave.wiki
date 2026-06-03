1. Update WordPress naar `6.0.*`

2. Update Yard Blocks naar `1.9.22`

3. Check of er `unregisterBlockType()` functie in het project staat. Zo ja, voeg dan deze nieuwe blocks toe aan de array:
```php
'core/avatar',
'core/comment-author-name',
'core/comment-content',
'core/comment-date',
'core/comment-edit-link',
'core/comment-reply-link',
'core/comment-template',
'core/comments-pagination-next',
'core/comments-pagination-numbers',
'core/comments-pagination-previous',
'core/comments-pagination',
'core/comments-query-loop',
'core/comments-title',
'core/home-link',
'core/post-author-biography',
'core/post-comments-form',
'core/post-template',
'core/query-no-results',
'core/query-pagination-next',
'core/query-pagination-numbers',
'core/query-pagination-previous',
'core/query-pagination',
'core/read-more',
'core/template-part',
```

4.  Check of er `unregisterBlockVariation()` functie in het project staat. Zo ja, voeg dan deze variation toe aan de array:

```php
{
    block: 'core/group',
    variation: 'group-stack',
}
```

5. Doe een search op de scss class `.wp-block-image` en kijk of daar gestyled is op het `<figure>` element genest binnen deze class. De structuur van dit blok is namelijk veranderd van:

```html
<div class="wp-block-image alignleft">
  <figure>
    <img src="someimage.jpg" alt="" width="100" height="100"/>
  </figure>
</div>
```

Naar:
```html
<figure class="wp-block-image alignleft">
  <img src="someimage.jpg" alt="" width="100" height="100"/>
</figure>
```