# 🎨 Pertemuan 2: Textures dan Materials di Blender

## 📚 Deskripsi
Materi pembelajaran lengkap tentang sistem material dan texture di Blender menggunakan Python API (BPY). Materi ini mencakup teori, praktik, dan contoh code yang siap dijalankan di Blender 3.x dan 4.x.

---

## 📂 Struktur File

### 📄 Dokumentasi
- **`texture-dan-material.md`** - Dokumentasi lengkap teori dan konsep material/texture

### 🖥️ HTML Slides (Presentasi)
| File | Topik | Deskripsi |
|------|-------|-----------|
| `slide-01-intro-material.html` | Material Basics | Pengenalan material, Principled BSDF, material dasar (metal, plastic, glass) |
| `slide-02-texture-types.html` | Texture Types | Jenis-jenis texture (image, procedural, PBR workflow) |
| `slide-03-uv-mapping.html` | UV Mapping | UV unwrapping, projection methods, seams |
| `slide-04-shader-editor.html` | Shader Editor | Node-based materials, mixing shaders, node groups |
| `slide-05-procedural-textures.html` | Procedural Textures | Noise, Voronoi, Wave, texture generation |

### 🐍 Python Demo Scripts
| File | Fungsi Utama | Screenshot |
|------|--------------|------------|
| `slide-01-material-demo.py` | `create_basic_material()`, `create_metal_material()`, `create_plastic_material()` | ![Demo 1](ss-demo-1.png) |
| `slide-02-texture-demo.py` | `create_pbr_material()`, `create_procedural_checker_material()` | ![Demo 2](ss-demo-2.png) |
| `slide-03-uv-mapping-demo.py` | `smart_uv_project()`, `cube_projection()`, `mark_seams_by_angle()` | ![Demo 3](ss-demo-3.png) |
| `slide-04-shader-demo.py` | `create_glass_material()`, `create_emission_material()`, `create_node_group()` | ![Demo 4](ss-demo-4.png) |
| `slide-05-procedural-demo.py` | `create_dirt_material()`, `create_stone_material()`, `create_wood_material()` | ![Demo 5](ss-demo-5.png) |

---

## 🚀 Cara Menjalankan Demo Script

### Metode 1: Scripting Tab di Blender
1. Buka Blender
2. Pilih tab **Scripting** di atas
3. Klik **Open** dan pilih file demo (contoh: `slide-01-material-demo.py`)
4. Klik **Run Script** atau tekan `Alt + P`
5. Lihat hasil di 3D Viewport

### Metode 2: Text Editor
1. Buka Blender
2. **Window → Toggle System Console** (untuk melihat output)
3. Di area mana saja, ubah editor type menjadi **Text Editor**
4. **Text → Open** → pilih file demo
5. Klik tombol **Run Script** (▶)

### Metode 3: Command Line
```cmd
"C:\Program Files\Blender Foundation\Blender 4.x\blender.exe" --python "F:\blender2025\pertemuan2\slide-01-material-demo.py"
```

---

## 🎯 Output yang Dihasilkan

### Slide 1: Material Basics
- ✅ 3 objek (Sphere, Cube, Cylinder)
- ✅ Material: Basic (red), Metal (gold), Plastic (green glossy)

### Slide 2: Texture Types
- ✅ 2 objek dengan PBR textures dan Checker procedural

### Slide 3: UV Mapping
- ✅ 5 objek dengan berbagai metode UV projection
- ✅ Smart UV, Cube, Sphere, Cylinder projection
- ✅ UV unwrapping dengan seams

### Slide 4: Shader Editor
- ✅ Glass material (transparent dengan IOR)
- ✅ Emission material (glowing)
- ✅ Node group untuk UV scaling
- ✅ Complex shader mixing

### Slide 5: Procedural Textures
- ✅ Dirt material (Noise + ColorRamp)
- ✅ Stone material (Voronoi + Bump)
- ✅ Wood material (Wave texture rings)
- ✅ Rock material (Noise fractal + Displacement)

---

## ⚠️ Compatibility Notes

Semua script telah diuji dan kompatibel dengan:
- ✅ **Blender 3.x** (3.0 - 3.6)
- ✅ **Blender 4.x** (4.0 - 4.3)

### Perubahan API yang Ditangani:
1. **Specular parameter** - Dihapus di Blender 4.x
2. **Transmission** → `Transmission Weight` di Blender 4.x
3. **shadow_method** → `use_transparent_shadow` di Blender 4.x
4. **Node group API** - `inputs.new()` → `interface.new_socket()` di Blender 4.x
5. **Musgrave texture** - Diganti dengan Noise texture di Blender 4.x

Script menggunakan dynamic compatibility checks untuk mendukung kedua versi.

---

## 📖 Cara Belajar

### 1. **Pahami Teori** 
   - Baca `texture-dan-material.md`
   - Buka HTML slides di browser untuk visualisasi

### 2. **Praktik Guided**
   - Jalankan demo script satu per satu
   - Amati hasil di 3D Viewport
   - Periksa Shader Editor untuk melihat node setup

### 3. **Eksperimen**
   - Ubah parameter di script (warna, roughness, scale, dll)
   - Tambahkan node baru
   - Kombinasikan teknik dari berbagai demo

### 4. **Kerjakan Tugas** (lihat section di bawah)

---

## 🎓 TUGAS MAHASISWA

### 📝 Tugas 1: Material Library (Bobot: 25%)
**Objektif:** Membuat library material sendiri

**Requirements:**
1. Buat minimal **5 material berbeda** dengan karakteristik:
   - 1 material logam (non-gold/silver, contoh: copper, bronze, rusty metal)
   - 1 material fabric/kain (denim, silk, canvas, leather)
   - 1 material organik (skin, bark, leaves, food)
   - 1 material transparent/translucent (jade, amber, ice, honey)
   - 1 material emisif/glowing (neon, lava, magic effect)

2. Setiap material harus menggunakan **minimal 5 shader nodes**

3. Buat file Python `tugas1_material_library.py` yang:
   - Membuat 5 objek berbeda (sphere, cube, cylinder, torus, monkey/suzanne)
   - Menerapkan material ke objek
   - Mengatur posisi objek agar tidak overlap
   - Print informasi material yang dibuat

**Output:**
- ✅ File: `tugas1_material_library.py`
- ✅ Screenshot viewport Blender dengan 5 objek + material
- ✅ Screenshot Shader Editor salah satu material (paling kompleks)

**Kriteria Penilaian:**
- Kreativitas material (30%)
- Kompleksitas node setup (30%)
- Kode terstruktur dan commented (20%)
- Visual result (20%)

---

### 🎨 Tugas 2: Procedural Texture Scene (Bobot: 30%)
**Objektif:** Membuat scene sederhana dengan procedural textures

**Requirements:**
1. Buat scene dengan tema pilihan:
   - **Natural:** Forest floor (tanah, batu, kayu, lumut)
   - **Urban:** City materials (beton, aspal, metal, brick)
   - **Fantasy:** Magic materials (crystal, energy, mystic patterns)
   - **Sci-Fi:** Tech materials (panels, screens, hologram, metal grids)

2. Minimal **8 objek** dengan **8 material prosedural berbeda**

3. Gunakan minimal 3 jenis texture nodes:
   - Noise, Voronoi, Wave, Magic, Checker, dll

4. Minimal 1 material harus menggunakan **Displacement** untuk geometry detail

5. Buat file Python `tugas2_procedural_scene.py`

**Output:**
- ✅ File: `tugas2_procedural_scene.py`
- ✅ Screenshot scene dari 2 angle berbeda
- ✅ Screenshot Shader Editor material paling kompleks
- ✅ Brief explanation (50-100 kata) tentang konsep scene

**Kriteria Penilaian:**
- Tema dan konsep scene (25%)
- Variety dan kompleksitas procedural textures (30%)
- Komposisi dan lighting scene (25%)
- Code quality (20%)

---

### 🗺️ Tugas 3: UV Mapping Project (Bobot: 20%)
**Objektif:** Praktik UV unwrapping dan texture painting preparation

**Requirements:**
1. Pilih 1 objek kompleks:
   - Character body part (hand, head, torso)
   - Mechanical object (robot, vehicle, weapon)
   - Architectural element (door, window, pillar)
   - Furniture (chair, table, cabinet)

2. Lakukan UV unwrapping menggunakan **seams**:
   - Mark seams di edge yang sesuai
   - Unwrap dengan hasil minimal distortion
   - Pack UV islands dengan optimal

3. Buat file Python `tugas3_uv_mapping.py` yang:
   - Import atau create objek
   - Mark seams otomatis (by angle atau manual)
   - Unwrap UV
   - Pack UV islands
   - Export UV layout sebagai image

4. Apply **Checker texture** untuk verifikasi UV

**Output:**
- ✅ File: `tugas3_uv_mapping.py`
- ✅ Screenshot UV Editor dengan UV layout
- ✅ Screenshot viewport dengan checker texture
- ✅ Exported UV layout image (PNG)

**Kriteria Penilaian:**
- Kualitas UV unwrapping (40%)
- Minimal distortion (30%)
- Code implementation (30%)

---

### 🚀 Tugas 4: Advanced Shader Challenge (Bobot: 25%)
**Objektif:** Membuat complex shader dengan node groups

**Requirements:**
1. Buat **reusable node group** dengan fungsi:
   - Input parameters (minimal 3)
   - Internal processing (mixing, math, color manipulation)
   - Output yang bisa digunakan untuk Base Color, Roughness, atau Normal

2. Implementasi minimal **2 teknik advanced**:
   - Layer weight untuk fresnel effect
   - Bump/Normal mapping
   - Color mixing dengan geometry-based masks
   - Ambient Occlusion integration
   - Anisotropic reflections
   - Subsurface scattering

3. Buat **3 material berbeda** yang menggunakan node group tersebut dengan parameter berbeda

4. File Python `tugas4_advanced_shader.py`

**Output:**
- ✅ File: `tugas4_advanced_shader.py`
- ✅ Screenshot 3 objek dengan material dari node group
- ✅ Screenshot node group editor (internal setup)
- ✅ Screenshot Shader Editor salah satu material lengkap


**Kriteria Penilaian:**
- Node group design dan reusability (30%)
- Advanced techniques implementation (30%)
- Visual quality (25%)
- Code documentation (15%)

---

## 📦 Format Pengumpulan

Buat folder dengan format: `NIM_Nama_Pertemuan2`

Contoh: `241511095_Goku_Pertemuan2`

### Isi folder:
```
241511095_Goku_Pertemuan2/
│
├── Tugas1/
│   ├── tugas1_material_library.py
│   ├── screenshot_viewport.png
│   └── screenshot_shader.png
│
├── Tugas2/
│   ├── tugas2_procedural_scene.py
│   ├── screenshot_angle1.png
│   ├── screenshot_angle2.png
│   ├── screenshot_shader.png
│   └── explanation.txt
│
├── Tugas3/
│   ├── tugas3_uv_mapping.py
│   ├── screenshot_uv_editor.png
│   ├── screenshot_checker.png
│   └── uv_layout.png
│
├── Tugas4/
│   ├── tugas4_advanced_shader.py
│   ├── screenshot_result.png
│   ├── screenshot_nodegroup.png
│   ├── screenshot_shader.png
│
└── README.txt (info singkat tentang pengerjaan)
```

**Deadline:** 

**Submit via:** GCR

---

## 💡 Tips untuk Mahasiswa

### 1. **Debugging**
- Gunakan System Console: `Window → Toggle System Console`
- Tambahkan `print()` statements di code
- Check node connections dengan `bpy.data.materials['NamaMaterial'].node_tree.links`

### 2. **Optimization**
- Hapus material/object yang tidak terpakai: `bpy.ops.outliner.orphans_purge()`
- Gunakan `nodes.clear()` sebelum membuat material baru
- Set viewport shading ke Material/Rendered untuk preview realtime

### 3. **Learning Resources**
- Blender Python API Docs: https://docs.blender.org/api/current/
- Blender Manual (Materials): https://docs.blender.org/manual/en/latest/render/materials/
- Example code di slides HTML (copy-paste ready!)

### 4. **Common Errors**
- **"KeyError: 'bpy_prop_collection[key]: key not found"**
  → Parameter tidak ada di Blender versi Anda, gunakan hasattr() check
  
- **"Node type undefined"**
  → Node tidak tersedia di Blender versi Anda, gunakan alternatif (lihat compatibility notes)
  
- **UV layout kosong**
  → Pastikan objek selected dan dalam Edit Mode saat unwrap



## 📞 Support

Jika mengalami kesulitan:
1. Re-read dokumentasi dan slides HTML
2. Eksperimen dengan demo scripts
3. Check compatibility notes untuk Blender version issues
4. Diskusisaat jam praktikum

---

## ✅ Checklist Belajar

- [ ] Baca `texture-dan-material.md` lengkap
- [ ] Jalankan semua 5 demo scripts
- [ ] Pahami perbedaan image vs procedural texture
- [ ] Praktik UV unwrapping manual
- [ ] Eksperimen dengan shader nodes
- [ ] Pahami Principled BSDF parameters
- [ ] Mulai Tugas 1
- [ ] Mulai Tugas 2
- [ ] Mulai Tugas 3
- [ ] Mulai Tugas 4
- [ ] Review dan testing semua tugas
- [ ] Prepare submission folder

---

## 📜 License & Credits

Material pembelajaran ini dibuat untuk keperluan edukasi.
- Blender Foundation - Blender 3D Software
- Python Software Foundation - Python Language
- Semua demo code tested di Blender 3.6 dan 4.3

**Selamat Belajar! 🚀🎨**

---

*Last Updated: October 27, 2025*
