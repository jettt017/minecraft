# Panduan & Daftar Lengkap Modpack `26.3` (`D:\games\Mod-pack-server`)

Seluruh file sudah diperbarui ke **Minecraft `26.3` (Fabric)** dan dipisahkan dengan rapi antara **Server**, **Client Actions & Better**, dan **Client Fresh Vanilla** *(sesuai permintaan: `Streams Reflowing`, `Universal Graves`, `Tree Harvester`, `Ledger`, `REI`, dan `JEI` tidak dimasukkan)*.

---

## Struktur Folder di `D:\games\Mod-pack-server`

1. **`01_Server-26.3-Siap-Upload`** (`24 file`, `37.18 MB`)  
   Upload seluruh file `.jar` di folder ini ke folder `/mods` di panel server **Basic 4 GB**.
   * **Versi Server yang Dipilih di Panel:** Minecraft **`26.3`** | Loader: **Fabric `0.20.1`** (minimal `0.19.5`) | **Java `25`**.
2. **`02_Client-Actions-and-Better-26.3`** (`86 file mods`, `35 resourcepacks`, `shaderpacks`, `config` — `259.47 MB`)  
   Paket **Actions & Better `3.3-26.3`** lengkap + sudah ditambahkan **`Xaero's Minimap 26.6.3`**, **`Xaero's World Map 1.47.3`**, **`AppleSkin 3.0.10`**, **`Jade 26.3.5`**, **`Iris 1.12.3`**, dan **`XPlus Autofish 2.0.0`** di folder `mods/`. *(Sudah termasuk `Mouse Tweaks 2.31` & `Simple Voice Chat 2.6.27`).*
3. **`03_Client-Fresh-Vanilla-26.3`** (`125 file mods`, `54 resourcepacks`, `shaderpacks`, `config` — `246.93 MB`)  
   Paket **FreshVanilla `v7.0` (`26.3`)** lengkap + sudah diperbarui **`Xaero's Minimap 26.6.3`** & **`Xaero's World Map 1.47.3`**, serta ditambahkan **`Simple Voice Chat 2.6.28`**, **`Mouse Tweaks 2.31`**, **`Jade 26.3.5`**, dan **`XPlus Autofish 2.0.0`** di folder `mods/`. *(Sudah termasuk `AppleSkin 3.0.10`).*
4. **`04_Installer-Mrpack-dan-Opsional`** (`66.82 MB`)  
   Berisi file `.mrpack` asli (*Actions & Better `3.3-26.3.mrpack`* dan *FreshVanilla `26.3 (v7.0).mrpack`*) jika pakai Prism Launcher / Modrinth App, serta `c2me-fabric-mc26.3-0.4.2-alpha.0.126.jar` *(sengaja TIDAK dimasukkan ke folder server karena status Alpha & agresif di CPU 200% Basic)*.

---

## Rincian Isi `01_Server-26.3-Siap-Upload` (24 File — Semua Aman & Terverifikasi `26.3`)

| No | Nama File | Fungsi Mod | Status Server 4 GB |
| :--- | :--- | :--- | :--- |
| 1 | `fabric-api-0.170.0+26.3.jar` | API inti Fabric `26.3`. | ✅ **Wajib** |
| 2 | `fabric-language-kotlin-1.14.2+kotlin.2.4.21.jar` | Runtime bahasa Kotlin untuk mod Fabric. | ✅ **Wajib** |
| 3 | `lithium-fabric-0.26.6+mc26.3.jar` | Optimasi performa logika server (mob AI, fisika, redstone, tick). | ✅ **Wajib** |
| 4 | `ferritecore-9.0.0-fabric.jar` | Menghemat pemakaian RAM server. | ✅ **Wajib** |
| 5 | `modernfix-5.27.20-build.2.jar` | Optimasi memori tambahan & mempercepat startup server. | ✅ **Wajib** |
| 6 | `krypton-0.3.2.jar` | Optimasi jaringan / pengiriman paket data ke pemain. | ✅ **Wajib** |
| 7 | `servercore-fabric-1.5.21+26.3.jar` | Optimasi khusus multiplayer (aktivasi mob dinamis & pengaturan tick entitas agar TPS stabil). | ✅ **Sangat Direkomendasikan** |
| 8 | `Chunky-Fabric-1.5.116.jar` | Pre-generate world sebelum eksplorasi agar CPU Basic 200% tidak kewalahan me-render WWOO baru. | ✅ **Sangat Direkomendasikan** |
| 9 | `Clumps-fabric-26.3-26.3.2.jar` | Menggabungkan orb XP yang bertumpuk supaya tidak lag. | ✅ **Wajib** |
| 10 | `wwoo-fabric-26.3-3.0.1.jar` | **William Wythers' Overhauled Overworld** (biome & terrain megah 100% blok vanilla — pemain tidak perlu install di PC!). | ✅ **Cocok** |
| 11 | `cristellib-fabric-26.3-3.1.13.jar` | **Cristel Lib** (library wajib agar WWOO berjalan). | ✅ **Wajib untuk WWOO** |
| 12 | `rightclickharvest-fabric-4.7.2-26.3.x.jar` | **RightClickHarvest** (panen tanaman cukup klik kanan, otomatis tanam ulang). | ✅ **QoL Server** |
| 13 | `jamlib-fabric-2.3.3-26.3.x.jar` | **JamLib** (library wajib untuk RightClickHarvest). | ✅ **Wajib untuk RCH** |
| 14 | `Jade-mc26.3-Fabric-26.3.5.jar` | **Jade** di sisi server supaya client bisa mengintip isi chest/furnace & status entitas dengan akurat. | ✅ **Aman & Ringan** |
| 15 | `voicechat-fabric-2.6.28+26.3.jar` | **Simple Voice Chat** in-game (gunakan 1 port UDP ekstra dari jatah `2 Alokasi Port`). | ✅ **Cocok** |
| 16 | `skinrestorer-2.11.0+26.3-fabric.jar` | Menampilkan skin pemain meski server diset `online-mode=false` (non-premium/TLauncher). | ✅ **Sangat Berguna** |
| 17 | `spark-1.10.187-fabric.jar` | Tool cek kesehatan TPS/CPU/RAM server via command `/spark tps`. | ✅ **Berguna** |
| 18 | `shulkerboxtooltip-fabric-5.4.3+26.3.jar` | Sinkronisasi preview isi Ender Chest/Shulker Box ke tooltip pemain. | ✅ **Aman & Ringan** |
| 19 | `collective-26.3.0-8.59.jar` | Library inti mod Serilum. | ✅ **Aman** |
| 20 | `cloth-config-fabric-26.3.172.jar` | Library API konfigurasi mod Fabric. | ✅ **Aman** |
| 21 | `yet_another_config_lib_v3-3.9.12+26.3-fabric.jar` | Library konfigurasi YACL `26.3`. | ✅ **Aman** |
| 22 | `architectury-fabric-22.1.7.jar` | Library API jembatan antar-mod. | ✅ **Aman** |
| 23 | `fzzy_config-0.7.7+fix3+26.3.jar` | Engine konfigurasi & sinkronisasi server-client. | ✅ **Aman** |
| 24 | `ForgeConfigAPIPort-v26.3.1-mc26.3.x-Fabric.jar` | Porting sistem konfigurasi lintas loader. | ✅ **Aman** |

---

## Ringkasan 2 Pilihan Client di PC Pemain (Pilih Salah Satu!)

Kedua modpack client ini sama-sama sudah **versi `26.3`**, sudah disiapkan **lengkap** (`mods`, `resourcepacks`, `shaderpacks`, `config`), sudah dilengkapi **`Xaero's Minimap 26.6.3` + `Xaero's World Map 1.47.3` + `AppleSkin` + `Mouse Tweaks` + `Jade` + `XPlus Autofish`**, dan sama-sama kompatibel dengan **`Simple Voice Chat`** di server!

* **Jika ingin yang lebih ringan di laptop:** Copy isi `03_Client-Fresh-Vanilla-26.3` ke folder instance Minecraft `26.3` (Fabric `0.20.1` / `0.19.5`).
* **Jika ingin visual/suara paling lengkap (seperti modpack lamamu):** Copy isi `02_Client-Actions-and-Better-26.3` ke folder instance Minecraft `26.3` (Fabric `0.20.1`).
* **Beda pemain boleh beda modpack:** Kamu boleh pakai *Actions & Better* sementara temanmu pakai *Fresh Vanilla* di server yang sama!

---

## Tips Tambahan Saat Server Pertama Kali Nyala (Chunky)

Supaya CPU Basic tidak lag pas kalian mulai eksplorasi terrain **WWOO**, jalankan perintah ini di **Console Panel Server** saat tidak ada yang main (atau sebelum jam mabar):

```text
chunky world minecraft:overworld
chunky radius 2000
chunky start
```

*(Tunggu sampai selesai, atau ketik `/chunky pause` kalau tiba-tiba mau main dan `/chunky continue` nanti).*
