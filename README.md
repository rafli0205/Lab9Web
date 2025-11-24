# Praktikum 9 – PHP Modular & Routing

**Nama** : Rafli Dhiya Fadhaly\
**NIM** : 312410251\
**Kelas** : TI 24 A2\
**Dosen** : Agung Nugroho, S.Kom., M.Kom.\
**Mata Kuliah** : Pemrograman Web 1
------------------------------------------------------------------------

## Tujuan
1. Mahasiswa mampu memahami konsep dasar Modularisasi Program.
2. Mahasiswa mampu memahami konsep dasar Fungsi pada PHP.
3. Mahasiswa mampu membuat program Modular sederhana menggunakan PHP.
4. Mahasiswa mampu mengimplementasikan penggunaan fungsi pada PHP 
------------------------------------------------------------------------
## 1. Struktur Folder Project

Path project: `lab9_php_modular/`

_Screenshot contoh struktur folder:_  
<img width="455" height="672" alt="image" src="https://github.com/user-attachments/assets/158e3f50-0663-4917-8265-3acbf272609e" />

Struktur ini memisahkan file berdasarkan fungsi: konfigurasi, tampilan, dan modul proses.  

---

## 2. index.php – Routing & Layout Utama

**Lokasi:** `index.php`  
**Fungsi utama:**

- Menjalankan `session_start()` dan memanggil koneksi database dari `config/database.php`.
- Menerima parameter `page` dari URL, misalnya `index.php?page=user/list`.
- Mengatur **routing** ke file modul sesuai nilai `page` dengan `switch`.
- Menyusun layout utama: header judul, navbar, area konten (`div.main`), dan footer.
- Proteksi: jika halaman diawali `user/` tapi belum login, otomatis diarahkan ke `auth/login`.

```php
<?php
session_start();
require_once __DIR__ . '/config/database.php';

$page = isset($_GET['page']) ? $_GET['page'] : '';

// Proteksi: semua halaman user/* wajib login
if (str_starts_with($page, 'user/') && empty($_SESSION['login'])) {
    $page = 'auth/login';
}
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Praktikum 9 - Modular</title>
    <link rel="stylesheet" href="assets/css/style.css">
</head>
<body>
<div class="container">

    <header>
        <h1>Modularisasi Menggunakan Require</h1>
    </header>

    <nav>
        <a href="index.php">Home</a>
        <a href="index.php?page=user/list">Data Barang</a>

        <?php if (!empty($_SESSION['login'])): ?>
            <a href="index.php?page=auth/logout"
               onclick="return confirm('Yakin mau logout?');">
                Logout (<?= htmlspecialchars($_SESSION['username']); ?>)
            </a>
        <?php else: ?>
            <a href="index.php?page=auth/login">Login</a>
        <?php endif; ?>
    </nav>

    <div class="main">
        <?php
        switch ($page) {
            case '':
                require __DIR__ . '/views/dashboard.php';
                break;

            case 'about':
                ?>
                <div class="content">
                    <h2>Ini Halaman About</h2>
                    <p>Ini adalah bagian content dari halaman.</p>
                </div>
                <?php
                break;

            case 'user/list':
                require __DIR__ . '/modules/user/list.php';
                break;

            case 'user/add':
                require __DIR__ . '/modules/user/add.php';
                break;

            case 'user/edit':
                require __DIR__ . '/modules/user/edit.php';
                break;

            case 'user/delete':
                require __DIR__ . '/modules/user/delete.php';
                break;

            case 'auth/login':
                require __DIR__ . '/modules/auth/login.php';
                break;

            case 'auth/logout':
                require __DIR__ . '/modules/auth/logout.php';
                break;

            default:
                ?>
                <h2>404</h2>
                <p>Halaman tidak ditemukan.</p>
                <?php
                break;
        }
        ?>
    </div>

    <footer>
        <p>&copy; 2025 - Praktikum Web</p>
    </footer>

</div>
</body>
</html>
```

_Screenshot: tampilan Home / index tanpa parameter_  
<img width="1905" height="1022" alt="image" src="https://github.com/user-attachments/assets/ad6f66be-1044-4ecf-991c-9d04c8242750" />

---

## 3. views/dashboard.php – Halaman Home

**Lokasi:** `views/dashboard.php`  
**Fungsi:**

- Menjadi halaman **Home** yang ditampilkan ketika parameter `page` kosong.
- Berisi judul “Ini Halaman Home” dan teks penjelasan singkat konten halaman.
- Menggunakan layout dari `index.php`, sehingga hanya bagian konten tengah yang diganti.

```php
<?php
// views/dashboard.php
?>
<div class="content">
    <h2>Ini Halaman Home</h2>
    <p>Ini adalah bagian content dari halaman.</p>
</div>
```

_Screenshot: tampilan konten dashboard/home_  
<img width="1905" height="1022" alt="image" src="https://github.com/user-attachments/assets/ba3b5f02-3524-4c59-8d40-61366b5fb921" />

---

## 4. config/database.php – Koneksi Database

**Lokasi:** `config/database.php`  
**Fungsi:**

- Menyimpan konfigurasi koneksi ke MySQL (host, user, password, nama database `latihan1`).
- Membuat objek koneksi `$conn` menggunakan `mysqli_connect`.
- Memberi pesan jika koneksi gagal, agar proses stop dan mudah dideteksi error.

```php
<?php
// config/database.php

$host = 'localhost';
$user = 'root';
$pass = '';
$db   = 'latihan1';

$conn = mysqli_connect($host, $user, $pass, $db);

if ($conn === false) {
    echo 'Koneksi ke server gagal.';
    die();
}
```

_Screenshot: phpMyAdmin database latihan1 & tabel data_barang_  
<img width="1556" height="873" alt="image" src="https://github.com/user-attachments/assets/da40ba8b-11a5-4cbe-a0b3-dc96e55c0fb9" />

---

## 5. modules/user/list.php – Menampilkan Data Barang

**Lokasi:** `modules/user/list.php`  
**Fungsi:**

- Mengambil seluruh data dari tabel `data_barang` dengan query `SELECT * FROM data_barang`.
- Menampilkan tombol `+ Tambah Barang` yang mengarah ke `index.php?page=user/add`.
- Menampilkan data dalam bentuk tabel: gambar, nama, kategori, harga beli, harga jual, stok.
- Menyediakan link aksi **Ubah** dan **Hapus** untuk setiap baris.

```php
<?php
// modules/user/list.php

$sql    = 'SELECT * FROM data_barang';
$result = mysqli_query($conn, $sql);
?>

<h2>Data Barang</h2>

<a class="btn" href="index.php?page=user/add">+ Tambah Barang</a>

<table>
    <tr>
        <th>Gambar</th>
        <th>Nama</th>
        <th>Kategori</th>
        <th>Harga Beli</th>
        <th>Harga Jual</th>
        <th>Stok</th>
        <th>Aksi</th>
    </tr>

    <?php if ($result): ?>
        <?php while ($row = mysqli_fetch_assoc($result)): ?>
            <tr>
                <td>
                    <img src="gambar/<?= htmlspecialchars($row['gambar']); ?>" width="80" alt="">
                </td>
                <td><?= htmlspecialchars($row['nama']); ?></td>
                <td><?= htmlspecialchars($row['kategori']); ?></td>
                <td><?= number_format($row['harga_beli']); ?></td>
                <td><?= number_format($row['harga_jual']); ?></td>
                <td><?= htmlspecialchars($row['stok']); ?></td>
                <td class="action-link">
                    <a href="index.php?page=user/edit&id=<?= $row['id_barang']; ?>">Ubah</a>
                    <a href="index.php?page=user/delete&id=<?= $row['id_barang']; ?>"
                       onclick="return confirm('Yakin hapus?')">
                        Hapus
                    </a>
                </td>
            </tr>
        <?php endwhile; ?>
    <?php endif; ?>
</table>
```

_Screenshot: tampilan halaman Data Barang_  
<img width="1148" height="863" alt="image" src="https://github.com/user-attachments/assets/e1a62c6b-4cdb-49e9-aba2-91d24881b834" />

---

## 6. modules/user/add.php – Form Tambah Barang

**Lokasi:** `modules/user/add.php`  
**Fungsi:**

- Menampilkan form input untuk menambah data barang baru (nama, kategori, harga beli/jual, stok, gambar).
- Menangani upload file gambar ke folder `gambar/`.
- Menjalankan query `INSERT` ke tabel `data_barang`.
- Setelah berhasil menyimpan, diarahkan kembali ke `index.php?page=user/list`.

```php
<?php
// modules/user/add.php

error_reporting(E_ALL);

if (isset($_POST['submit'])) {
    $nama       = $_POST['nama'];
    $kategori   = $_POST['kategori'];
    $harga_jual = $_POST['harga_jual'];
    $harga_beli = $_POST['harga_beli'];
    $stok       = $_POST['stok'];

    $file_gambar = $_FILES['file_gambar'];
    $gambar      = null;

    if ($file_gambar['error'] === 0) {
        $filename    = str_replace(' ', '_', $file_gambar['name']);
        $destination = 'gambar/' . $filename;

        if (move_uploaded_file($file_gambar['tmp_name'], $destination)) {
            $gambar = $filename;
        }
    }

    $sql = "INSERT INTO data_barang (nama, kategori, harga_jual, harga_beli, stok, gambar)
            VALUES ('$nama', '$kategori', '$harga_jual', '$harga_beli', '$stok', '$gambar')";
    mysqli_query($conn, $sql);

    header('Location: index.php?page=user/list');
    exit;
}
?>

<h2>Tambah Barang</h2>

<form method="post" enctype="multipart/form-data">

    <div class="input">
        <label>Nama Barang</label>
        <input type="text" name="nama" required>
    </div>

    <div class="input">
        <label>Kategori</label>
        <select name="kategori" required>
            <option value="Komputer">Komputer</option>
            <option value="Elektronik">Elektronik</option>
            <option value="Hand Phone">Hand Phone</option>
        </select>
    </div>

    <div class="input">
        <label>Harga Jual</label>
        <input type="text" name="harga_jual" required>
    </div>

    <div class="input">
        <label>Harga Beli</label>
        <input type="text" name="harga_beli" required>
    </div>

    <div class="input">
        <label>Stok</label>
        <input type="text" name="stok" required>
    </div>

    <div class="input">
        <label>Upload Gambar</label>
        <input type="file" name="file_gambar" required>
    </div>

    <div class="submit">
        <input type="submit" name="submit" value="Simpan">
    </div>

</form>
```

_Screenshot: tampilan form tambah barang_  
<img width="1153" height="885" alt="image" src="https://github.com/user-attachments/assets/1e4f67ff-4064-4175-9fe6-27423276eeb5" />

---

## 7. modules/user/edit.php – Form Ubah Barang

**Lokasi:** `modules/user/edit.php`  
**Fungsi:**

- Menerima parameter `id` dari URL untuk menentukan data yang akan diubah.
- Mengambil data lama dari tabel dan menampilkan di form sebagai nilai awal.
- Mengupdate field nama, kategori, harga beli, harga jual, stok, dan **opsional** gambar baru.
- Menjalankan query `UPDATE` dan mengarahkan kembali ke halaman list.

```php
<?php
// modules/user/edit.php

error_reporting(E_ALL);

if (isset($_POST['submit'])) {
    $id         = $_POST['id'];
    $nama       = $_POST['nama'];
    $kategori   = $_POST['kategori'];
    $harga_jual = $_POST['harga_jual'];
    $harga_beli = $_POST['harga_beli'];
    $stok       = $_POST['stok'];

    $file_gambar = $_FILES['file_gambar'];
    $gambar      = null;

    if ($file_gambar['error'] === 0) {
        $filename    = str_replace(' ', '_', $file_gambar['name']);
        $destination = 'gambar/' . $filename;

        if (move_uploaded_file($file_gambar['tmp_name'], $destination)) {
            $gambar = $filename;
        }
    }

    $sql = "UPDATE data_barang SET 
                nama='$nama',
                kategori='$kategori',
                harga_jual='$harga_jual',
                harga_beli='$harga_beli',
                stok='$stok'";

    if ($gambar !== null) {
        $sql .= ", gambar='$gambar'";
    }

    $sql .= " WHERE id_barang='$id'";

    mysqli_query($conn, $sql);

    header('Location: index.php?page=user/list');
    exit;
}

$id     = $_GET['id'];
$sql    = "SELECT * FROM data_barang WHERE id_barang='$id'";
$result = mysqli_query($conn, $sql);
$data   = mysqli_fetch_assoc($result);

function is_select($a, $b) {
    return $a == $b ? 'selected' : '';
}
?>

<h2>Ubah Barang</h2>

<form method="post" enctype="multipart/form-data">

    <input type="hidden" name="id" value="<?= $data['id_barang']; ?>">

    <div class="input">
        <label>Nama Barang</label>
        <input type="text" name="nama" value="<?= htmlspecialchars($data['nama']); ?>">
    </div>

    <div class="input">
        <label>Kategori</label>
        <select name="kategori">
            <option value="Komputer"   <?= is_select('Komputer',   $data['kategori']); ?>>Komputer</option>
            <option value="Elektronik" <?= is_select('Elektronik', $data['kategori']); ?>>Elektronik</option>
            <option value="Hand Phone" <?= is_select('Hand Phone', $data['kategori']); ?>>Hand Phone</option>
        </select>
    </div>

    <div class="input">
        <label>Harga Jual</label>
        <input type="text" name="harga_jual" value="<?= $data['harga_jual']; ?>">
    </div>

    <div class="input">
        <label>Harga Beli</label>
        <input type="text" name="harga_beli" value="<?= $data['harga_beli']; ?>">
    </div>

    <div class="input">
        <label>Stok</label>
        <input type="text" name="stok" value="<?= $data['stok']; ?>">
    </div>

    <div class="input">
        <label>Upload Gambar (Opsional)</label>
        <input type="file" name="file_gambar">
    </div>

    <div class="submit">
        <input type="submit" name="submit" value="Simpan">
    </div>

</form>
```

_Screenshot: tampilan form edit barang_  
<img width="1135" height="869" alt="image" src="https://github.com/user-attachments/assets/479ccb17-74c1-4aa2-9b89-6c1939941ba3" />

---

## 8. modules/user/delete.php – Hapus Data Barang

**Lokasi:** `modules/user/delete.php`  
**Fungsi:**

- Menerima parameter `id` dari URL.
- Menjalankan query `DELETE FROM data_barang WHERE id_barang = ...`.
- Setelah penghapusan, kembali ke `index.php?page=user/list`.

```php
<?php
// modules/user/delete.php

$id = isset($_GET['id']) ? $_GET['id'] : '';

if (!empty($id)) {
    $sql = "DELETE FROM data_barang WHERE id_barang='$id'";
    mysqli_query($conn, $sql);
}

// setelah hapus, kembali ke daftar barang
header('Location: index.php?page=user/list');
exit;
```
_Screenshot: konfirmasi / hasil setelah hapus_  
<img width="1913" height="964" alt="image" src="https://github.com/user-attachments/assets/60da928d-14bf-406f-a0b2-1d50486d8d94" />

---

## 9. modules/auth/login.php – Halaman Login

**Lokasi:** `modules/auth/login.php`  
**Fungsi:**

- Menampilkan form login dengan field `username` dan `password`.
- Mengecek input dengan kredensial sederhana (contoh: `admin` / `admin123`).
- Jika benar, menyimpan status ke session (`$_SESSION['login']` dan `$_SESSION['username']`) dan redirect ke Data Barang.
- Jika salah, menampilkan pesan error di atas form.

```php
<?php
// modules/auth/login.php

// kalau sudah login, langsung lempar ke list
if (!empty($_SESSION['login'])) {
    header('Location: index.php?page=user/list');
    exit;
}

$error = '';

if (isset($_POST['submit'])) {
    $username = $_POST['username'] ?? '';
    $password = $_POST['password'] ?? '';

    // kredensial contoh (boleh kamu ganti)
    if ($username === 'admin' && $password === 'admin123') {
        $_SESSION['login']    = true;
        $_SESSION['username'] = $username;

        header('Location: index.php?page=user/list');
        exit;
    } else {
        $error = 'Username atau password salah.';
    }
}
?>

<h2>Login</h2>

<?php if (!empty($error)): ?>
    <p style="color:red;"><?= $error; ?></p>
<?php endif; ?>

<form method="post">
    <div class="input">
        <label>Username</label>
        <input type="text" name="username" required>
    </div>

    <div class="input">
        <label>Password</label>
        <input type="password" name="password" required>
    </div>

    <div class="submit">
        <input type="submit" name="submit" value="Login">
    </div>
</form>
```

_Screenshot: tampilan form login_  
<img width="1148" height="593" alt="image" src="https://github.com/user-attachments/assets/96030942-cfa8-494c-a6dc-252754b896e2" />

---

## 10. modules/auth/logout.php – Proses Logout

**Lokasi:** `modules/auth/logout.php`  
**Fungsi:**

- Menghapus semua data session dengan `session_unset()` dan `session_destroy()`.
- Mengarahkan pengguna kembali ke halaman utama `index.php`.
- Link Logout ditampilkan di navbar jika user sudah login.

```php
<?php
// modules/auth/logout.php

session_start();
session_unset();
session_destroy();

header('Location: index.php');
exit;
```

_Screenshot: tampilan setelah tekan logout_  
<img width="1903" height="889" alt="image" src="https://github.com/user-attachments/assets/771bc7e9-af99-4567-a587-689540559e60" />

---

## 11. assets/css/style.css – Desain Tampilan

**Lokasi:** `assets/css/style.css`  
**Fungsi:**

- Mengatur tampilan global: font, background, lebar dan bayangan `container`.
- Style untuk tombol utama (`.btn`), tabel, form input, dan link aksi.
- Membuat navbar seperti contoh: bar biru dengan menu berbentuk kapsul (Home, Data Barang, Login/Logout).
- Membuat tampilan aplikasi lebih rapi dan konsisten seperti pada contoh modul.

```css
body {
    font-family: Arial, sans-serif;
    background: #f2f6fc;
    margin: 0;
    padding: 0;
}

.container {
    width: 900px;
    margin: 40px auto;
    background: white;
    padding: 25px;
    border-radius: 10px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

h1 {
    text-align: center;
    margin-bottom: 15px;
}

a.btn {
    display: inline-block;
    padding: 10px 15px;
    margin-bottom: 20px;
    background: #007bff;
    color: white;
    text-decoration: none;
    border-radius: 6px;
}

a.btn:hover {
    background: #0056b3;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 15px;
}

th {
    background: #007bff;
    color: white;
    padding: 10px;
}

td {
    padding: 10px;
    border-bottom: 1px solid #ddd;
}

td img {
    border-radius: 6px;
}

form .input {
    margin-bottom: 15px;
}

form label {
    font-weight: bold;
    display: block;
    margin-bottom: 5px;
}

form input[type="text"],
form select,
form input[type="file"] {
    width: 100%;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 6px;
}

.submit input {
    padding: 10px 18px;
    border: none;
    background: #007bff;
    color: white;
    border-radius: 6px;
    cursor: pointer;
}

.submit input:hover {
    background: #0056b3;
}

.action-link a {
    margin-right: 8px;
    color: #007bff;
    text-decoration: none;
}

.action-link a:hover {
    text-decoration: underline;
}

/* Header / Nav / Footer */

header {
    margin-bottom: 0;
}

/* bar biru di belakang menu */
nav {
    background: #007bff;
    padding: 8px 12px;
    margin: 0 -25px 20px;   /* penuh selebar container */
    border-radius: 8px;
}

/* kapsul menu di dalam bar biru */
nav a {
    display: inline-block;
    padding: 6px 14px;
    margin-right: 6px;
    background: rgba(255,255,255,0.1);
    color: #fff;
    text-decoration: none;
    font-weight: 600;
    border-radius: 12px;
    font-size: 13px;
}

nav a:hover {
    background: rgba(255,255,255,0.25);
    text-decoration: none;
}

.main {
    margin-top: 10px;
}

footer {
    margin-top: 25px;
    text-align: left;
    color: #555;
    font-size: 14px;
}

h2 {
    margin-top: 0;
    margin-bottom: 15px;
}
```

---
