# HargaPangan remote config

File ini dikonsumsi oleh aplikasi Android HargaPangan lewat
`BuildConfig.REMOTE_CONFIG_URL`.

- URL setelah deploy: `https://cakfan.github.io/harga-pangan/remote-config.json`
- Repo ini memakai `output: "export"` + `gh-pages`, jadi **API route (`route.ts`)
  tidak didukung**. File di `public/` disalin mentah ke `out/` dan dilayani
  sebagai file statis.
- Untuk mengubah perilaku iklan tanpa rilis APK: edit JSON ini, commit, lalu
  `bun run deploy` (atau push ke branch yang di-deploy GitHub Actions).

Kunci JSON harus tetap snake_case sesuai parser `RemoteConfigRepository` di
project Android. Nilai default aplikasi dipakai bila URL kosong/gagal di-fetch.
