Reference:
https://css-tricks.com/want-to-write-a-hover-effect-with-inline-css-use-css-variables/?unapproved=1784540&moderation-hash=e44edb1fd4cdd287988dd9e66301b670#comment-1784540

## Ejemplo 1
Desde el twig/html podemos poner por ejemplo:

```
{%
  set dropdown_color = [
  content.field_dropdown_color[0]['#markup']
]
%}

(...)
      <div class="dropdown-component dropdown btn" style="--custom_color: {{ dropdown_color.0 }}">
(...)

```

Para acceder a la variable --custom_color desde css:

```
background-color: var(--custom_color);

```

## Ejemplo 2

Twig:
```
  <div{{ class="mi-clase" style="--custom_color:#{{item.content['#media'].field_color[0].color }}">
```

Css:
```
.mi-clase{ 
  background-color: var(--custom_color);
}

```