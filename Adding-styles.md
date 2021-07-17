
## Adding styles to the html output

The way `cascadia` adds styles to the html output is via the `-y/--style` option string. The consideration behind such design is that the styles should be simple enough to be passed as a single string. Else, it is better to be put into a separated `.css` and be included as css link. 

The following are two ways of doing it, with the result of `/tmp/out.html` for each case.

### Adding styles via single string

```sh
$ echo "$style"
<style>
body {background-color: powderblue;}
h1   {color: blue;}
p    {color: red;}
</style>

$ cascadia -i /tmp/cascadia.xml -c 'input[name=Sex][value=F]' -o /tmp/out.html -w -y "$style"
1 elements for 'input[name=Sex][value=F]':

$ cat /tmp/out.html
```
```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<base href="">
<style>
body {background-color: powderblue;}
h1   {color: blue;}
p    {color: red;}
</style>
</head>
<body>
<input type="radio" name="Sex" value="F"/>
</body>
```

### Adding styles via css link

```sh
$ cascadia -i /tmp/cascadia.xml -c 'input[name=Sex][value=F]' -o /tmp/out.html -w -y '<link rel="stylesheet" href="styles.css">'
1 elements for 'input[name=Sex][value=F]':

$ cat /tmp/out.html
```
```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<base href="">
<link rel="stylesheet" href="styles.css">
</head>
<body>
<input type="radio" name="Sex" value="F"/>
</body>
```
