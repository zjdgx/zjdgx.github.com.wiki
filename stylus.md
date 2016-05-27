```
opacity(n)
  -khtml-opacity n
  -moz-opacity n
  opacity n
  if support-for-ie
    -ms-filter unquote('"progid:DXImageTransform.Microsoft.Alpha(Opacity=' + round(n * 100) + ')"')
    filter unquote('alpha(opacity=' + round(n * 100) + ')')
```

placeholder颜色:

```
placeholder()
  &::-webkit-input-placeholder
    {block}
  &:-moz-placeholder
    {block}
  &::-moz-placeholder
    {block}
  &:-ms-input-placeholder
    {block}
```

```
transition(value)
   -webkit-transition value
   -moz-transition value
   -ms-transition value
   -o-transition value
   transition value
```

```
transform(value)
   -webkit-transform value
   -moz-transform value
   -ms-transform value
   -o-transform value
   transform value
```

```
border-radius()
   -webkit-border-radius arguments
   -moz-border-radius arguments
   border-radius arguments
```