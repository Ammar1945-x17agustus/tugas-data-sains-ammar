import pandas as pd
import numpy as np

# === Data Calon TNI ===
data = {
    'nama': ['Andi', 'Budi', 'Citra', 'Dewi', 'Eka', 'Fajar', 'Gina', 'Hadi', 'Indah', 'Jilan'],
    'alamat': [
        'Jl. Merdeka No. 10',
        'Jl. Sudirman No. 5',
        'Jl. Thamrin No. 20',
        'Jl. Gatot Subroto No. 15',
        'Jl. Rasuna Said No. 8',
        'Jl. Kuningan No. 12',
        'Jl. Cikini No. 3',
        'Jl. Palmerah No. 7',
        'Jl. Senayan No. 9',
        'Jl. Kuningan No. 2'
    ],
    'tinggi': [175, 178, 180, 180, 183, 185, 170, 168, 178, 160]
}

df = pd.DataFrame(data)

print("=== Data Calon TNI ===")
print(df)

# === Statistik Dasar Tinggi Badan ===
print("\n=== Statistik Dasar Tinggi Badan ===")
print(df['tinggi'].describe())

mean_tinggi = df['tinggi'].mean()
median_tinggi = df['tinggi'].median()
max_tinggi = df['tinggi'].max()
min_tinggi = df['tinggi'].min()

print(f"\nRata-rata tinggi : {mean_tinggi:.2f} cm")
print(f"Tertinggi        : {max_tinggi} cm")
print(f"Terendah         : {min_tinggi} cm")
print(f"Median           : {median_tinggi:.1f} cm")

# === Calon di atas rata-rata tinggi ===
print("\n=== Calon di atas rata-rata tinggi ===")
above_avg = df[df['tinggi'] > mean_tinggi]
print(above_avg)

# === Urutan dari Tertinggi ke Terendah ===
print("\n=== Urutan dari Tertinggi ke Terendah ===")
urut = df.sort_values(by='tinggi', ascending=False)
print(urut)

# === Data dengan Kategori ===
print("\n=== Data dengan Kategori ===")
def kategori(tinggi):
    if tinggi >= 180:
        return 'Tinggi'
    elif tinggi >= 170:
        return 'Sedang'
    else:
        return 'Pendek'

df['kategori'] = df['tinggi'].apply(kategori)
print(df)

# === Jumlah Calon per Kategori ===
print("\n=== Jumlah Calon per Kategori ===")
print(df['kategori'].value_counts())

# === Statistik Lanjutan ===
print("\n=== Statistik Lanjutan ===")
std_tinggi = df['tinggi'].std()
var_tinggi = df['tinggi'].var()
print(f"Standar Deviasi : {std_tinggi:.2f}")
print(f"Variansi        : {var_tinggi:.2f}")

# === Calon dengan Tinggi Badan Tertinggi ===
print("\n=== Calon dengan Tinggi Badan Tertinggi ===")
tertinggi = df[df['tinggi'] == df['tinggi'].max()].iloc[0]
print(f"Nama    : {tertinggi['nama']}")
print(f"Alamat  : {tertinggi['alamat']}")
print(f"Tinggi  : {tertinggi['tinggi']} cm")
