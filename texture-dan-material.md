# Texture dan Material di Blender

## Pendahuluan

Material dan texture adalah komponen penting dalam 3D modeling yang menentukan tampilan visual dari objek 3D. Material mengontrol bagaimana cahaya berinteraksi dengan permukaan objek, sementara texture menambahkan detail visual seperti warna, pola, dan informasi permukaan lainnya.

## Material di Blender

### Apa itu Material?

Material adalah properti yang diterapkan pada objek 3D untuk menentukan bagaimana permukaan objek berinteraksi dengan cahaya. Material mengontrol aspek seperti:
- **Warna** - Warna dasar objek
- **Reflektivitas** - Seberapa banyak cahaya yang dipantulkan
- **Roughness** - Tingkat kekasaran atau kehalusan permukaan
- **Metallic** - Apakah material bersifat metalik atau tidak
- **Transparency** - Tingkat transparansi objek
- **Emission** - Cahaya yang dipancarkan dari objek

### Principled BSDF

Principled BSDF adalah shader material utama di Blender yang menggabungkan berbagai layer material menjadi satu node yang mudah digunakan. Node ini menggunakan physical-based rendering (PBR) yang memberikan hasil yang realistis.

Parameter penting dalam Principled BSDF:
- **Base Color** - Warna dasar material
- **Metallic** - Nilai 0 untuk non-metal, 1 untuk metal
- **Roughness** - 0 untuk permukaan halus/glossy, 1 untuk permukaan kasar
- **IOR (Index of Refraction)** - Mengontrol pembiasan cahaya
- **Transmission** - Mengontrol transparansi dan pembiasan
- **Emission** - Membuat objek memancarkan cahaya

## Texture di Blender

### Apa itu Texture?

Texture adalah gambar atau pola yang diterapkan pada permukaan 3D untuk menambahkan detail visual tanpa menambah geometri. Texture dapat digunakan untuk:
- Menambahkan warna dan pola detail
- Menciptakan ilusi detail permukaan (normal mapping)
- Mengontrol properti material (roughness, metallic)
- Menambahkan displacement untuk detail geometri

### Jenis-jenis Texture

#### 1. **Diffuse/Albedo/Base Color Map**
- Menentukan warna dasar objek
- Tidak mengandung informasi pencahayaan
- Format umum: JPG, PNG

#### 2. **Normal Map**
- Mensimulasikan detail permukaan tanpa geometri tambahan
- Menggunakan warna RGB untuk menyimpan informasi arah normal
- Memberikan ilusi kedalaman dan detail
- Format umum: PNG (sRGB atau Non-Color)

#### 3. **Roughness Map**
- Mengontrol seberapa kasar atau halus permukaan
- Hitam = halus/glossy, Putih = kasar
- Format: Grayscale

#### 4. **Metallic Map**
- Menentukan area metalik pada objek
- Hitam = non-metal, Putih = metal
- Format: Grayscale

#### 5. **Ambient Occlusion (AO) Map**
- Mensimulasikan bayangan halus di area tersembunyi
- Menambah kedalaman visual
- Format: Grayscale

#### 6. **Displacement Map**
- Mengubah geometri aktual dari mesh
- Memerlukan subdivisi mesh yang tinggi
- Format: Grayscale atau Height map

#### 7. **Emission Map**
- Membuat area tertentu memancarkan cahaya
- Berguna untuk membuat objek yang bercahaya
- Format: RGB

## UV Mapping

UV Mapping adalah proses "membuka" 3D mesh menjadi 2D layout agar texture dapat diterapkan dengan benar.

### Konsep UV:
- **U dan V** adalah koordinat 2D (seperti X dan Y untuk 2D)
- Setiap vertex pada mesh memiliki koordinat UV
- UV Layout menentukan bagaimana texture "dibungkus" pada objek

### Jenis UV Unwrapping:
1. **Smart UV Project** - Otomatis unwrap dengan hasil yang cukup baik
2. **Unwrap** - Standard unwrap dengan kontrol manual
3. **Cube Projection** - Proyeksi dari 6 sisi kubus
4. **Cylinder Projection** - Untuk objek silinder
5. **Sphere Projection** - Untuk objek spherical

## Shader Editor

Shader Editor adalah workspace di Blender untuk membuat dan mengedit material menggunakan node-based system.

### Node-based Workflow:
1. **Input Nodes** - Texture, koordinat UV, data objek
2. **Processing Nodes** - Math, ColorRamp, MixRGB
3. **Shader Nodes** - Principled BSDF, Emission, Glass
4. **Output Nodes** - Material Output

### Connecting Nodes:
- Node dihubungkan dengan mengklik dan menarik dari output socket ke input socket
- Warna socket menunjukkan tipe data (hijau = shader, kuning = color, abu-abu = value)

## Workflow Menambahkan Material dan Texture

### Langkah 1: Membuat Material Baru
1. Pilih objek
2. Buka **Shading** workspace atau **Shader Editor**
3. Klik **New** di properties panel (material properties icon)
4. Material baru dengan Principled BSDF akan dibuat

### Langkah 2: Menambahkan Texture
1. Di Shader Editor, tekan **Shift + A** untuk menambah node
2. Pilih **Texture** → **Image Texture**
3. Klik **Open** untuk memuat gambar texture
4. Hubungkan output Image Texture ke input Base Color dari Principled BSDF

### Langkah 3: UV Unwrapping
1. Masuk ke **Edit Mode** (Tab)
2. Pilih semua faces (A)
3. Tekan **U** untuk membuka UV mapping menu
4. Pilih metode unwrapping (misalnya Smart UV Project)
5. Periksa hasil di **UV Editor**

### Langkah 4: Setup Material Lengkap (PBR)
1. Tambahkan **Image Texture** node untuk setiap map
2. Hubungkan:
   - Base Color map → Base Color input
   - Normal map → Normal input (melalui Normal Map node)
   - Roughness map → Roughness input
   - Metallic map → Metallic input
3. Set **Color Space** untuk setiap texture:
   - Base Color: sRGB
   - Normal, Roughness, Metallic, AO: Non-Color

## Texture Painting

Blender memiliki fitur Texture Painting yang memungkinkan menggambar langsung pada 3D model.

### Cara Menggunakan Texture Painting:
1. Buka **Texture Paint** workspace
2. Pilih objek dan pastikan memiliki UV map
3. Buat texture baru atau pilih existing texture
4. Gunakan brush tools untuk melukis
5. Simpan texture dengan **Image** → **Save As**

## Tips dan Best Practices

### 1. **Optimasi Texture Size**
- Gunakan resolusi yang sesuai dengan kebutuhan
- 1K, 2K untuk objek kecil/medium
- 4K, 8K untuk close-up atau objek utama

### 2. **Texture Tiling**
- Buat texture yang seamless untuk tiling
- Gunakan coordinate mapping untuk kontrol tiling

### 3. **Color Space**
- **sRGB**: untuk color maps (Base Color, Emission)
- **Non-Color**: untuk data maps (Normal, Roughness, Metallic, Height)

### 4. **Normal Map Setup**
- Selalu gunakan **Normal Map** node
- Set color space ke **Non-Color**
- Pastikan tangent space sesuai (biasanya Tangent Space)

### 5. **Performance**
- Compress texture untuk mengurangi memory usage
- Gunakan texture packing untuk multiple maps
- Pertimbangkan menggunakan procedural texture untuk pola sederhana

## Procedural Textures

Blender juga menyediakan procedural textures yang dihasilkan secara matematis tanpa file gambar:

### Jenis Procedural Textures:
- **Noise Texture** - Pola acak, berguna untuk variasi
- **Voronoi Texture** - Pola cellular
- **Wave Texture** - Pola gelombang
- **Musgrave Texture** - Fraktal untuk terrain
- **Magic Texture** - Pola psychedelic
- **Checker Texture** - Pola kotak-kotak

### Keuntungan Procedural:
- Tidak memerlukan file eksternal
- Resolusi infinite (tidak pixelated)
- Mudah dimodifikasi
- Memory efficient

### Kekurangan Procedural:
- Lebih heavy untuk render
- Sulit membuat detail spesifik
- Tidak cocok untuk semua jenis texture

## Render Engines dan Material

### Eevee (Real-time):
- Render cepat
- Cocok untuk preview dan game assets
- Beberapa fitur advanced mungkin berbeda dengan Cycles

### Cycles (Path-tracing):
- Render lebih realistis
- Support untuk semua fitur material
- Lebih lambat tapi hasil lebih akurat

### Material Setup Tips per Engine:
- Test material di engine yang akan digunakan
- Eevee memerlukan setup khusus untuk transparansi dan refleksi
- Cycles lebih fleksibel dengan node setup kompleks

## Kesimpulan

Material dan texture adalah elemen fundamental dalam 3D graphics yang menentukan tampilan visual objek. Dengan memahami:
- Cara kerja material dan propertinya
- Berbagai jenis texture dan kegunaannya
- UV mapping untuk aplikasi texture yang benar
- Node-based workflow di Shader Editor
- Best practices untuk optimasi dan kualitas

Anda dapat menciptakan material yang realistis dan menarik untuk proyek 3D Anda di Blender.

## Resources Tambahan

### Sumber Texture Gratis:
- **Polyhaven.com** - PBR textures gratis berkualitas tinggi
- **TextureCan.com** - Berbagai texture gratis
- **Ambientcg.com** - PBR materials gratis
- **CC0Textures.com** - Public domain textures

### Tutorial Lanjutan:
- Blender Manual: docs.blender.org
- Blender Guru YouTube channel
- CG Cookie tutorials
- Blender Artists forum

---

