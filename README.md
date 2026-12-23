# 🤖 Simulasi Robot Otonom dengan ROS 2 Jazzy

<p align="center"><b>Robot Diferensial Otonom dengan Navigasi Waypoint dan Deteksi Objek Berbasis Visi</b></p>

<p align="center">
  <img src="docs/images/07-robot-antara-box.jpg" width="750" alt="Robot di arena simulasi Gazebo">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ROS_2-Jazzy-blue" alt="ROS 2 Jazzy">
  <img src="https://img.shields.io/badge/Ubuntu-24.04-orange" alt="Ubuntu 24.04">
  <img src="https://img.shields.io/badge/Gazebo-Sim-green" alt="Gazebo Sim">
  <img src="https://img.shields.io/badge/OpenCV-Computer_Vision-red" alt="OpenCV">
  <img src="https://img.shields.io/badge/Robot-Differential_Drive-purple" alt="Differential Drive">
</p>

## Ringkasan

Proyek ini adalah simulasi **robot diferensial (differential drive)** yang dibangun dengan
**ROS 2 Jazzy, Gazebo Sim, RViz2, dan OpenCV**. Robot bergerak **otonom** di arena lintasan mengikuti
urutan *waypoint*, memakai kamera depan untuk menjaga posisi di tengah jalur, dan **mengambil foto otomatis
(auto-capture)** saat melihat box sasaran berwarna **biru** dan **hijau**.

Sistem menggabungkan empat bagian: pemodelan robot, perekaman waypoint manual, navigasi otonom,
dan deteksi objek berbasis visi komputer.

**Mata kuliah:** Robotika · **Tugas:** Project-1 · Politeknik Negeri Batam · Kelas Robotika Malam A

## Author
Your Name

Autonomous Robotics | ROS 2 | Computer Vision | Robot Simulation

GitHub: https://github.com/arshsb0203-debug


## Fitur utama

**1. Simulasi robot** — model robot diferensial, visualisasi 3D, arena dan lintasan, terintegrasi dengan Gazebo Sim.

**2. Pemetaan waypoint** — kemudi manual dengan keyboard, perekaman posisi robot otomatis, pembuatan koordinat waypoint,
konfigurasi lewat YAML.

**3. Navigasi otonom** — pelacakan waypoint otomatis, estimasi pose robot, kontrol gerak roda diferensial,
visualisasi rute terencana.

**4. Computer vision** — sistem mengenali dua kategori objek:

| Objek | Warna | Fungsi |
|---|---|---|
| **Box sasaran** | Biru dan hijau | Deteksi objek dan **auto-capture** foto |
| **Bola panduan** | Merah dan hijau | Panduan visual dan pemusatan jalur robot (tidak di-capture) |

**5. Auto-capture objek** — saat box biru atau hijau terdeteksi, sistem menyimpan foto hasil *crop*
ke folder `captures/` dengan nama `blue_block_*.jpg` dan `green_block_*.jpg`. Bola panduan tidak di-capture.

**6. Visualisasi RViz2** — model robot dan TF, posisi dan odometri, rute terencana, target waypoint aktif,
penanda status waypoint, dan marker 3D bola panduan.

## cara kerja

Robot membaca gambar dari kamera depan. Modul vision mendeteksi **bola merah/hijau** untuk menjaga robot di tengah lintasan
dan **box biru/hijau** untuk di-capture. Modul navigasi lalu menggerakkan robot ke waypoint satu per satu.

```mermaid
flowchart LR
    G["Gazebo Sim<br/>(robot + arena)"] -->|"/camera/image_raw"| V["robot_vision<br/>(OpenCV)"]
    G -->|"IMU, /clock"| N["robot_navigation<br/>(pose + waypoint + kemudi)"]
    V -->|"koreksi tengah jalur"| N
    V -->|"foto box"| C[("captures/")]
    V -->|"/vision/image_debug<br/>/vision/ball_markers"| R["RViz2"]
    N -->|"/diff_drive_controller/cmd_vel"| G
    N -->|"/planned_path, /target_path<br/>/waypoint_markers, /robot_pose"| R
```

## Teknologi

| Teknologi | Kegunaan |
|---|---|
| ROS 2 Jazzy | Framework robot |
| Gazebo Sim | Simulasi robot |
| RViz2 | Visualisasi robot |
| OpenCV | Pengolahan citra |
| Python | Pengembangan aplikasi |
| URDF / Xacro | Pemodelan robot |
| YAML | Konfigurasi sistem |
| Colcon | Build workspace |

## Isi repositori

```text
.
├── README.md             # dokumen utama
├── robot.urdf            # model robot (URDF)
├── vision_node.py        # node pengolahan citra: deteksi objek dan auto-capture
├── navigation.rviz       # konfigurasi tampilan RViz2
├── captures/             # hasil foto otomatis box biru dan hijau
│   ├── blue_block_1792676261422.jpg
│   └── green_block_1792676270593.jpg
└── docs/
    ├── Laporan_Project-1.pdf   # laporan lengkap proyek
    └── images/                 # gambar hasil pengamatan simulasi
```

| Berkas | Fungsi |
|---|---|
| `robot.urdf` | Model fisik robot diferensial |
| `vision_node.py` | Mengolah gambar kamera: mendeteksi box dan bola, lalu menyimpan foto box |
| `navigation.rviz` | Pengaturan tampilan RViz2 untuk navigasi |
| `captures/` | Bukti hasil auto-capture |
| `docs/` | Laporan dan gambar hasil simulasi |

### Struktur workspace lengkap (untuk menjalankan simulasi)

Untuk menjalankan simulasi penuh, workspace `ros2_ws2` di komputer berisi tiga paket ROS 2:

```text
ros2_ws2/
├── src/
│   ├── robot_description/   # model robot, mesh 3D, arena simulasi
│   ├── robot_navigation/    # kontrol gerak, pemetaan waypoint, navigasi otonom
│   └── robot_vision/        # pengolahan citra, deteksi objek, auto-capture
├── captures/
├── build/  install/  log/   # dibuat otomatis oleh colcon
```

| Paket | Deskripsi |
|---|---|
| `robot_description` | Model robot, mesh 3D roda dan bodi, serta arena lintasan |
| `robot_navigation` | Kontrol kemudi, estimasi pose, pemetaan waypoint, pelacak waypoint |
| `robot_vision` | Pengolahan citra kamera, deteksi objek, auto-capture |

## Prasyarat

- Ubuntu 24.04
- ROS 2 Jazzy
- Gazebo Sim (beserta `ros_gz`)
- RViz2
- OpenCV
- Colcon
- Teleop Twist Keyboard

## Instalasi

```bash
# 1. Clone repositori
git clone https://github.com/arshsb0203-debug/PROJECT_1.git
cd PROJECT_1

# 2. Masuk ke workspace ROS 2 yang berisi paket robot_description,
#    robot_navigation, dan robot_vision
cd ~/Documents/ros2_ws2

# 3. Build workspace
colcon build --symlink-install

# 4. Muat environment (WAJIB di setiap terminal baru)
source install/setup.bash
```

> Perintah `ros2 launch` dan `ros2 run` di bawah memerlukan ketiga paket ROS 2 berada di dalam `src/` workspace.

## 🎮 Cara menjalankan

### A. Pemetaan waypoint (rekam jalur manual)

Butuh **tiga terminal**. Jalankan `source install/setup.bash` di masing-masing terminal.

**Terminal 1 — simulasi dan RViz**
```bash
ros2 launch robot_navigation mapping.launch.py
```

**Terminal 2 — kemudi manual (teleop)**
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args \
  -p stamped:=true \
  -p frame_id:=base_footprint \
  -p use_sim_time:=true \
  -r cmd_vel:=/diff_drive_controller/cmd_vel
```

**Terminal 3 — perekam waypoint**
```bash
ros2 run robot_navigation waypoint_mapping
```

| Tombol | Fungsi |
|---|---|
| `q` | Rekam posisi robot saat ini (marker oranye muncul di RViz) |
| `e` | Tandai perekaman satu putaran rute selesai |

Salin koordinat yang dihasilkan ke `robot_navigation/config/waypoints.yaml`.

### B. Navigasi otonom

Setelah waypoint direkam, jalankan seluruh sistem dengan satu perintah:

```bash
ros2 launch robot_navigation robot.launch.py
```

Perintah ini menjalankan simulasi Gazebo, controller roda diferensial, estimasi pose, navigasi waypoint,
pemrosesan visi, auto-capture box, dan RViz2.

### C. Mode ringan (tanpa RViz2)

```bash
ros2 launch robot_navigation robot.launch.py use_rviz:=false
```

## Topik ROS 2 penting

| Topik / berkas | Deskripsi |
|---|---|
| `/diff_drive_controller/cmd_vel` | Perintah kecepatan robot (`TwistStamped`) |
| `/camera/image_raw` | Gambar asli kamera |
| `/vision/image_debug` | Visualisasi hasil deteksi (bounding box, garis target, status capture) |
| `/vision/ball_markers` | Marker 3D bola panduan |
| `/robot_description` | Deskripsi robot |
| `/tf` | Transformasi koordinat |
| `/robot_pose` | Posisi robot |
| `/odom` | Data odometri |
| `/planned_path` | Rute navigasi terencana |
| `/target_path` | Jalur menuju target saat ini |
| `/waypoint_markers` | Visualisasi status waypoint |
| `config/waypoints.yaml` | Urutan koordinat (x, y) lintasan |
| `config/controllers.yaml` | Konfigurasi PID dan controller roda diferensial |
| `config/bridge.yaml` | Parameter jembatan pesan Gazebo ↔ ROS 2 |

## Visualisasi RViz2

| Tampilan | Keterangan |
|---|---|
| Model robot dan TF | Model 3D robot dan gerak rodanya |
| Rute terencana (`/planned_path`) | Garis rute dari `waypoints.yaml` |
| Target aktif (`/target_path`) | Garis lurus menuju waypoint saat ini |
| Status waypoint (`/waypoint_markers`) | 🟢 hijau: tercapai · 🟡 kuning: target aktif · 🔵 biru: berikutnya |
| Marker bola 3D (`/vision/ball_markers`) | Posisi 3D bola merah dan hijau |

Selain itu ada **jendela debug kamera (Robot Vision)** yang menampilkan *bounding box* box biru/hijau beserta status
**CAPTURED**, serta *bounding box* bola merah/hijau untuk menghitung *center error*.

## Hasil simulasi

Hasil diamati dari rekaman video demonstrasi (± 80 detik).

### Peluncuran simulasi
Log terminal menampilkan `robot_state_publisher`, `ros_gz_bridge`, dan controller aktif, diakhiri
*entity creation successful*. Panel kamera awalnya "No Image" karena belum ada gambar diterima.

![Peluncuran awal](docs/images/01-peluncuran-simulasi.jpg)

### Arena lintasan
Arena persegi panjang berpagar dengan pasangan bola merah-hijau di sisi lintasan.

![Arena Gazebo dan RViz2](docs/images/02-arena-gazebo-rviz.jpg)
![Tampak atas arena](docs/images/03-tampak-atas-arena.jpg)

### Visualisasi RViz2
Kerangka TF robot dan penanda bola 3D di atas grid.

![RViz2](docs/images/04-rviz-pose-dan-bola.jpg)

### Robot dan box sasaran
Robot melewati lintasan di dekat box biru dan hijau.

![Box biru dan hijau](docs/images/05-box-biru-hijau.jpg)
![Mendekati box biru](docs/images/06-robot-mendekati-box-biru.jpg)
![Di antara box](docs/images/07-robot-antara-box.jpg)

### Hasil auto-capture
Foto yang tersimpan otomatis saat box terdeteksi:

| Box biru | Box hijau |
|---|---|
| <img src="captures/blue_block_1792676261422.jpg" width="320" alt="Hasil capture box biru"> | <img src="captures/green_block_1792676270593.jpg" width="320" alt="Hasil capture box hijau"> |

## Dokumentasi dan video

- **Video demonstrasi:** [Google Drive](https://drive.google.com/file/d/153hIeLe1qzn_GxFhrbYxKoN00ZU1Fbcn/view?usp=sharing)
- **Laporan proyek (PDF):** [`docs/Laporan_Project-1.pdf`](docs/Laporan_Project-1.pdf)

## Pemecahan masalah

| Masalah | Solusi |
|---|---|
| Paket atau launch file tidak ditemukan | Jalankan `source install/setup.bash` di setiap terminal baru. |
| Robot tidak merespons keyboard | Pastikan jendela terminal `teleop_twist_keyboard` sedang aktif (terfokus). |
| Simulasi lambat atau lag | Matikan RViz2: `use_rviz:=false`. |
| Foto capture tidak ditemukan | Cek folder `captures/` di root workspace. |

##  Pengembangan lanjutan

- Pengenalan objek yang lebih canggih
- Akurasi navigasi yang lebih baik
- Dasbor pemantauan robot secara real-time
- Integrasi dengan robot diferensial fisik
- Penghindaran rintangan otonom yang lebih baik
- Dokumentasi jendela debug kamera (status CAPTURED) yang lebih lengkap


---
<p align="center"><b>Autonomous Robotics Development with ROS 2 🚀</b></p>
