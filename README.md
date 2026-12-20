# TA-09 · Segmentasi Anggota Gym dengan K-Means

Pembelajaran Mesin (Semester 5) · Teknik Informatika, Universitas Bale Bandung
Dosen: Mohammad Bayu Anggara, S.Kom., M.Kom. · Mahasiswa: Irfan · NIM: [isi NIM]

Dataset: [Gym Members Exercise Dataset (Kaggle)](https://www.kaggle.com/datasets/valakhorasani/gym-members-exercise-dataset)

## Isi folder

| Folder / file | Keterangan |
|---|---|
| `notebook/TA09_KMeans_Gym_Members.ipynb` | Notebook lengkap dengan markdown penjelasan, sudah dieksekusi (output tersimpan) |
| `notebook/figures/` | Grafik hasil notebook |
| `notebook/hasil_clustering_gym.csv` | Data beserta label klaster |
| `report/Laporan_TA-09_KMeans_Gym_Irfan.pdf` | Laporan PDF (versi `.docx` ikut disertakan untuk diedit) |
| `video/naskah_video.md` | Naskah video presentasi 3–5 menit |
| `web/` | Web dashboard statis, siap deploy ke Vercel |
| `data/` | Dataset CSV |

## Menjalankan notebook

```bash
pip install -r requirements.txt
cd notebook
jupyter notebook TA09_KMeans_Gym_Members.ipynb
```

Di Google Colab: unggah `gym_members_exercise_tracking.csv` ke folder kerja, lalu jalankan semua sel. Notebook mencari file di beberapa lokasi sekaligus.

## Deploy web ke Vercel

Web di folder `web/` murni statis (HTML + CSS + JS, tanpa build dan tanpa dependensi). Data hasil clustering sudah tertanam di `index.html`, jadi file ini juga bisa dibuka langsung dengan klik dua kali.

**Cara 1 — lewat GitHub (disarankan)**
1. Buat repository GitHub, lalu push seluruh isi folder ini.
2. Buka vercel.com → **Add New… → Project** → pilih repository tersebut.
3. Pada **Root Directory** pilih `web`. **Framework Preset**: *Other*. Kosongkan Build Command dan Output Directory.
4. Klik **Deploy**. Hasilnya berupa link `https://nama-proyek.vercel.app`.

**Cara 2 — lewat Vercel CLI**
```bash
npm i -g vercel
cd web
vercel          # pertama kali: login, jawab pertanyaan dengan Enter
vercel --prod   # rilis ke domain produksi
```

Setelah deploy, tempel link Vercel dan link GitHub/Colab ke bagian **Tautan Pendukung** di laporan (cari teks `[isi link]`) dan isi NIM pada sampul laporan, notebook, dan README.

## Ringkasan hasil

- 973 anggota · 8 fitur (Age, BMI, Fat_Percentage, Avg_BPM, Session_Hours, Calories_Burned, Workout_Freq, Experience_Level) · `StandardScaler`
- k = 4 (Elbow + Silhouette), Silhouette = 0,213, stabilitas ARI rata-rata = 0,991
- Segmen: Veteran Konsisten (19,6%), Pejuang Intensitas Tinggi (30,9%), Stabil Intensitas Ringan (27,7%), Pemula Santai (21,7%)
