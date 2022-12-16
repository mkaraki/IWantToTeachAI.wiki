You have to put configuration file to `dataset/%id%/config.php`.

## Minimal configuration

You have to configure `type` and `src`.

```php
<?php
$teachInfo = array(
    'type' => 'audio',
    'src' => array(
        '1.mp3',
        '2.mp3',
    ),
);
```

## Optional Parameters

### title Parameter

You can decide title for labelling dataset.

Specified title shown in UI and [title Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title).

```php
<?php
$teachInfo = array(
    'title' => 'Super Fantastic Dataset',
    ...
);
```

### instruction Parameter

Specified instruction shown in [label Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label)
to describe what to do.

```php
<?php
$teachInfo = array(
    'instruction' => 'Type some text',
    ...
);
```

### input Parameter

Specify input type.

These values are accepted:
- `text`: 1 line text. Default input type. Use [&lt;input type="text"&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/text) for input.
- `multiline`: multi line text. Use [&lt;textarea&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea) for input.
- `select`: select 1 item from list.
  You have to setup [Input Variation](#input-variation-for-select)
   Use [&lt;select&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select) for input.

```php
<?php
$teachInfo = array(
    'input' => 'mulltiline',
    ...
);
```

#### Input Variation for `select`

```php
<?php
$teachInfo = array(
    'input' => 'select',
    'inputVariation' => array(
        'Good',
        'Bad',
    ),
    ...
);
```

### Disable features

If put disable to following index and disable unused feature:
- `disablePortal`: Disable Portal
- `disableView`: Disable View and CSV
- `disableSources`: Disable source list