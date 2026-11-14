# PARITY — lima SDK SATUSEHAT

Halaman ini **identik di lima repo**: `satusehat-integration` (PHP), `-node`, `-python`, `-go`,
`-rust`. Angka di bawah **diukur**, bukan diingat: dihasilkan `scripts/parity-manifest.sh`
(`SYNC_MANIFEST.json`, schema 3) pada 2026-11-14, commit PHP `ce50c98`.

## 1. Angka terukur

| bagian | PHP | Node | Python | Go | Rust |
|---|---|---|---|---|---|
| payload_builder | 141 | 141 | 141 | 141 | 4 |
| datatype | 32 | 31 | 33 | 33 | 12 |
| terminology_files | 22 | 20 | 27 | 17 | 1 |
| queue_files | 8 | 3 | 3 | 3 | 1 |
| test_files | 53 | 4 | 5 | 3 | 38 |

## 2. Kemampuan

| kemampuan | PHP | Node | Python | Go | Rust |
|---|---|---|---|---|---|
| payload_builder | present | present | present | present | partial |
| http_send | present | absent | absent | absent | present |
| response_validation | present | absent | absent | absent | partial |
| fhir_parser | present | absent | absent | absent | absent |
| terminology_client | present | present | present | present | partial |

`partial` = ada sebagian, belum setara. `absent` = tidak ada.

## 3. Cacat yang terukur

```
go: metode builder tidak diekspor — 629 dari 976 metode berhuruf kecil; hanya 347 metode dapat dipanggil dari luar paket
```
Go punya 976 metode builder, hanya 347 diekspor. `PatientBuilder.setId`, `addIdentifier`,
`setStatus`, `setSubject` semuanya huruf kecil → tidak dapat dipanggil dari luar paket
`builder`. Ini bukan soal gaya: paketnya tidak bisa dipakai untuk Patient sampai diperbaiki.
Perbaikan = menyentuh ratusan metode, jadi harus dikerjakan dengan `go build ./...` yang
sehat (toolchain Go di VPS build saat ini rusak: `/usr/lib/golang` tanpa `src`).

## 4. Konvensi penamaan (yang disepakati)

Konsep sama, ejaan mengikuti kebiasaan bahasa masing-masing — **jangan** memaksa camelCase
di Python atau snake_case di Go.

| konsep | PHP | Node/TS | Python | Go | Rust |
|---|---|---|---|---|---|
| kelas pembangun | `PayloadBuilderPatient` | `Patient` | `PatientBuilder` | `PatientBuilder` | `PatientInput` + `Builder::patient` |
| menetapkan satu nilai | `setGender()` | `setGender()` | `set_gender()` | `SetGender()` | field struct `gender` |
| menambah ke daftar | `addIdentifier()` | `addIdentifier()` | `add_identifier()` | `AddIdentifier()` | field `Vec` / `Option` |
| hasil | `->build()` | `.build()` | `.build()` | `.Build()` | `Builder::patient(&input)` |
| validasi | `validate()` | — | — | — | `validate(&value)` |
| kirim | `SSRequest` | — | — | — | `push` (CLI) / `submit_bundle` |

## 5. Contoh pemakaian setara

```php
$patient = (new PayloadBuilderPatient())
    ->setNik('3201234567890123')
    ->setName('WIWI TJAHJADI')
    ->setGender('female')
    ->setBirthDate('1987-03-14')
    ->build();
```
```ts
const patient = new Patient()
  .setNik('3201234567890123')
  .setName('WIWI TJAHJADI')
  .setGender('female')
  .setBirthDate('1987-03-14')
  .build();
```
```python
patient = (PatientBuilder()
    .set_nik("3201234567890123")
    .set_name("WIWI TJAHJADI")
    .set_gender("female")
    .set_birth_date("1987-03-14")
    .build())
```
```go
patient := builder.NewPatientBuilder().
    SetNik("3201234567890123").
    SetName("WIWI TJAHJADI").
    SetGender("female").
    SetBirthDate("1987-03-14").
    Build()
```
```rust
let patient = Builder::patient(&PatientInput {
    nik: "3201234567890123".into(),
    name: "WIWI TJAHJADI".into(),
    gender: "female".into(),
    birth_date: "1987-03-14".into(),
    ihs_number: None, phone: None, address: None, city: None,
});
```

Rust sengaja **tidak** memakai setter berantai: di Rust, struct literal lebih aman (semua field
wajib diisi, tidak ada state setengah jadi). Kesetaraan yang dijaga adalah **konsep dan hasil
JSON**, bukan bentuk pemanggilan.

## 6. Aturan wiki

Nama halaman sama di kelima wiki: `Home`, `Parity` (halaman ini), `Usage`, `Changelog`.
Isi `Parity` harus identik kata per kata; kalau berbeda, berarti ada yang lupa regenerasi.

## 7. Urutan pekerjaan berikut

1. **Go: ekspor metode builder** — penghalang terbesar, butuh toolchain sehat.
2. **Node/Python/Go: `http_send` + `response_validation`** — hanya PHP yang punya; Rust sudah punya.
3. **Rust: jumlah builder 4 → 141** — paling lambat; jangan dipaksakan sebelum 1–2 selesai.
4. **Parser FHIR** — hanya PHP. Ditunda sampai kebutuhan nyata muncul.
