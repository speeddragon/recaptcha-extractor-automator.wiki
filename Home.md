List of 8 first letters. Change every month or so.
```
03ACgFB9 
03AEMEkE
03AMGVjX
```

# HTML

## Check if it was verified

Command:
`$("#recaptcha-accessible-status").innerHTML`

Successful Response:
`"You are verified"`

Unsuccessful response:
`VM147:1 Uncaught TypeError: Cannot read property 'innerHTML' of null`

## Check what captcha is expecting

Command:
`$(".rc-imageselect-desc-no-canonical")`

Successful Response:
```html
<div class="rc-imageselect-desc-no-canonical" style="...">
  "Select all images with "
  <strong style="font-size: 28px;">crosswalks</strong>
  ...
</div>
```

Unsuccessful response:
`null`