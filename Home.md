Modul ini bertugas menyediakan data user yang sedang login berdasarkan cookie yang sedang aktif. Semua data session disimpan di tabel `user_session`, sementara data user disipan di tabel `user`.

Module ini mengenal dan bisa bekerja sama dengan modul lain, yaitu `user-property`, `user-email`, `user-phone`, dan `user-social`.

## Tabel User

Ada dua type struktur tabel untuk `user`, yang pertama dan yang umum digunakan adalah standar tabel, jika eksekusi file `install.sql`, struktur data tabel akan digunakan. Tapi ada kondisi dimana aplikasi mungkin menerima **sangat** banyak pendaftar, sehingga mungkin akan memberatkan aplikasi jika menggunakan satu tabel untuk menyimpan semua data user, untuk itulah dibutuhkan tabel yang di partisi, gunakan struktur tabel terpartisi ( SQL ter-comment di file `install.sql` ) jika aplikasi mungkin akan menerima sangat banyak user.

Partisi tabel menggunakan key `id`, yang artinya proses select/update/delete akan lebih cepat jika ada identitas `id` di kondisi `where`.

```php
// Berjalan dengan baik tapi lebih lambat
\User\Model\User::remove(['name' => 'iqbal']);

// Berjalan dengan baik dan lebih cepat
\User\Model\User::remove(1);
```

## Table User Session

Secara default tabel `user_session` dipartisi menjadi 50, dan partisi dengan key `hash`. Itu artinya proses dengan tabel ini akan lebih cepat jika pada kondisi where menggunakan selector `hash`.

```php
// Berjalan dengan baik tapi lebih lambat
\User\Model\UserSession::remove(1);

// Berjalan dengan baik dan lebih cepat
\User\Model\UserSession::remove(['hash'=>'random string']);
```

## Properti dan Method

Modul ini menyediakan satu service dengan nama `user` yang bisa diakses dari kontroler dengan perintah `$this->user->{property|method}`.

Modul ini hanya menyimpan data user terbatas, yaitu `id`, `name`, `fullname`, dan `password`. Untuk mengakses masing-masing properti dari kontroller, bisa menggunakan perintah seperti `$this->user->id`, `$this->user->name`, dll.

Service `user` juga memiliki beberapa method yang mungkin digunakan dalam aplikasi seperti di bawah:

1. [$login](#login)
1. [$session](#session)
1. [genPassword](#genpasswordpassword)
1. [isLogin](#islogin)
1. [loginById](#loginbyiduser_id)
1. [loginByCred](#loginbycredname-password)
1. [logout](#logout)
1. [testPassword](#testpasswordplain-hashed)

### $login

Adalah short-hand, atau alternative untuk memanggil fungsi [`isLogin`](#islogin).

### $session

Adalah dynamic property yang mengembalikan session user yang sedang login.

### genPassword($password)

Menggenerasi hash password. Type hash inilah satu-satunya type hash yang dikenali oleh service user saat authentikasi user.

```php
/**
 * @param string $password Password yang akan dihash
 * @return string password yang sudah dihash
 */

$pass = $this->user->genPassword('123456');
```

### isLogin()

Adalah fungsi untuk mengecek jika ada online user atau tidak. Alternatif dari fungsi ini juga bisa memanggil dynamic method `login` seperti `$this->user->login`.

```php
if( $this->user->isLogin() ){
    // do something
}

if( $this->user->login ){
    // do something
}
```

### loginById($user_id)

Login user berdasarkan user id, Method ini akan men-set cookie baru.

```php
/**
 * @param integer $user_id User id yang ingin di-login
 * @return boolean true
 */
```

### loginByCred($name, $password)

Cek user login dan set login jika credential cocok, atau mengembalikan false jika credential tidak cocok.

```php
/**
 * @param string $name Nama atau mungkin email atau mungkin phone user
 * @param string $password Password user yang tidak di hash
 * @return boolean true jika berhasil, false jika tidak.
 */

$this->user->loginByCred('iqbal', '123456');
```

### logout()

Adalah fungsi untuk menghapus session user dan cookie.

```php
if( $this->user->isLogin() )
    $this->user->logout();
```

### testPassword($plain, $hashed)

Fungsi untuk mengetest jika password plain cocok dengan password yang sudah di hash.

```php
/**
 * @param string $plain Password yang belum di hash, atau yang disubmit user
 * @param string $hashed Password yang sudah di hash, atau yang ada di DB
 * @return boolean true jika cocok, false jika tidak
 */
```