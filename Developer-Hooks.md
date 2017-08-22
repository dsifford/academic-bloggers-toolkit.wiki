### Filters
- [`abt_disabled_post_types`](#abt_disabled_post_types) 

### Actions

None at this time. Feel free to submit a request.

---

### `abt_disabled_post_types`

### Description

Allows users to add or remove WordPress post-types for which ABT will not be loaded.

### Parameters

<dl>
  <dt>$post_types : <code>string[]</code></dt>
  <dd>
    The post-types for which ABT is disabled.<br>
    <strong>Default:</strong> <code>['acf', 'um_form']</code>
  </dd>
</dl>

### Example

Disables ABT on posts where the post type is `my-custom-post-type`.

```php
<?php

function disabled_abt_post_types($post_types) {
    $post_types[] = 'my-custom-post-type';
    return $post_types;
}
add_filter('abt_disabled_post_types', 'disabled_abt_post_types');

```