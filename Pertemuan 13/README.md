```
Nama: Haenu Narendra R.
NRP: 5025231272
```

Memulai project:
1. laravel new hello world

2. membuat file `hello.blade.php` di resources/views
```
<!DOCTYPE html>
<html>
<head>
    <title>Hello</title>
</head>
<body>
    <h1>Hello World!</h1>
</body>
</html>
```

3. mengganti route di `routes/web.php` menjadi:
```
Route::get('/', function () {
    return view('hello');
});
```
