from datetime import datetime
import itertools
import random
import string

# ============================================================
# DATA DASAR
# ============================================================
daftar_tujuan = ["Surabaya", "Malang", "Kediri", "Tulungagung", "Madiun"]

harga_tiket = {
    "Surabaya": 120000,
    "Malang": 100000,
    "Kediri": 110000,
    "Tulungagung": 130000,
    "Madiun": 140000
}

# (jadwal otomatis sudah dihapus sesuai permintaan)

jenis_bus = ["Pahala Kencana", "PO Hariyanto", "Pandawa", "Sinar Jaya", "Gunung Harta"]

layanan_bus = {"VIP": 50000, "EKO": 0}

data_pesanan = {}
kursi_terisi_global = {}
id_counter = itertools.count(1001)


# ============================================================
# ADMIN MODE
# ============================================================
def admin_login():
    print("\n=== LOGIN ADMIN ===")
    username = input("Username: ")
    password = input("Password: ")

    if username == "admin" and password == "12345":
        print("Login berhasil!\n")
        admin_menu()
    else:
        print("Username atau password salah!")


def admin_menu():
    while True:
        print("\n===== ADMIN MODE =====")
        print("1. Lihat Semua Pesanan")
        print("2. Hapus Pesanan (paksa)")
        print("3. Reset Semua Data Pesanan")
        print("4. Lihat Kursi Terisi")
        print("5. Logout")
        
        pilihan = input("Pilih menu (1-5): ")

        if pilihan == "1":
            if not data_pesanan:
                print("\nBelum ada pesanan.")
            else:
                print("\n=== SEMUA PESANAN ===")
                for id_p, p in data_pesanan.items():
                    print(f"{id_p} | {p['nama']} | {p['tujuan']} | {p['jadwal']} | Kursi: {p['kursi']} | Total: Rp {p['total']:,}")

        elif pilihan == "2":
            id_hapus = input("Masukkan ID pesanan yang ingin dihapus: ").upper()
            if id_hapus in data_pesanan:
                pesanan = data_pesanan[id_hapus]

                key = (pesanan['tujuan'], pesanan['bus'], pesanan['jadwal'].strftime("%Y-%m-%d %H:%M"))
                if key in kursi_terisi_global:
                    for k in pesanan["kursi"]:
                        if k in kursi_terisi_global[key]:
                            kursi_terisi_global[key].remove(k)
                    if not kursi_terisi_global[key]:
                        del kursi_terisi_global[key]

                del data_pesanan[id_hapus]
                print("Pesanan berhasil DIHAPUS paksa oleh admin!")
            else:
                print("ID tidak ditemukan.")

        elif pilihan == "3":
            konfirmasi = input("Yakin reset semua data? (y/n): ")
            if konfirmasi.lower() == "y":
                data_pesanan.clear()
                kursi_terisi_global.clear()
                print("Semua data pesanan dan kursi TERHAPUS!")

        elif pilihan == "4":
            print("\n=== KURSI TERISI ===")
            if not kursi_terisi_global:
                print("Belum ada kursi terisi.")
            else:
                for key, seats in kursi_terisi_global.items():
                    tujuan, bus, jadwal = key
                    print(f"{tujuan} | {bus} | {jadwal} → {seats}")

        elif pilihan == "5":
            print("Logout admin...\n")
            break

        else:
            print("Pilihan tidak valid.")


# ============================================================
# FUNGSI UTIL
# ============================================================
def buat_id_pesanan():
    return f"BK{next(id_counter)}"


def buat_kode_cetak():
    def random_code():
        return ''.join(random.choice(string.ascii_uppercase + string.digits) for _ in range(4))
    return "-".join([random_code() for _ in range(4)])


# -------------------------- JADWAL --------------------------
def input_jadwal():
    while True:
        tanggal = input("Masukkan tanggal (YYYY-MM-DD): ")
        jam = input("Masukkan jam (HH:MM): ")

        try:
            waktu = datetime.strptime(f"{tanggal} {jam}", "%Y-%m-%d %H:%M")
            if 7 <= waktu.hour <= 21:
                return waktu
            else:
                print("Jam harus antara 07:00 - 21:00")
        except ValueError:
            print("Format tanggal/jam salah! Contoh: 2025-12-05 dan 08:30")


# -------------------------- TUJUAN --------------------------
def tampil_tujuan():
    print("\n=== DAFTAR TUJUAN ===")
    for i, kota in enumerate(daftar_tujuan, 1):
        print(f"{i}. {kota} - Rp {harga_tiket[kota]:,}")


# ------------------------- HITUNG TOTAL ----------------------
def hitung_total(harga, jumlah, tambahan):
    total = (harga + tambahan) * jumlah
    return {
        "subtotal": total,
        "potongan": 0,
        "total": total
    }


# ============================================================
# KURSI
# ============================================================
def tampilkan_kursi(kursi_terisi=None):
    print("\n=== POLA KURSI BUS ===")
    if kursi_terisi is None:
        kursi_terisi = []

    def format_kursi(n):
        return "[XX]" if n in kursi_terisi else f"[{str(n).rjust(2)}]"

    nomor = 1
    for _ in range(5):
        print(f"{format_kursi(nomor)} {format_kursi(nomor+1)}    ||    {format_kursi(nomor+2)} {format_kursi(nomor+3)}")
        nomor += 4


def ambil_kursi_terisi(tujuan, bus, jadwal):
    key = (tujuan, bus, jadwal.strftime("%Y-%m-%d %H:%M"))
    return kursi_terisi_global.get(key, []).copy()


def simpan_kursi_terpakai(tujuan, bus, jadwal, kursi_list):
    key = (tujuan, bus, jadwal.strftime("%Y-%m-%d %H:%M"))
    if key not in kursi_terisi_global:
        kursi_terisi_global[key] = []
    for kursi in kursi_list:
        if kursi not in kursi_terisi_global[key]:
            kursi_terisi_global[key].append(kursi)


def hapus_kursi_terpakai(tujuan, bus, jadwal, kursi_list_dihapus):
    key = (tujuan, bus, jadwal.strftime("%Y-%m-%d %H:%M"))
    if key in kursi_terisi_global:
        kursi_terisi_global[key] = [k for k in kursi_terisi_global[key] if k not in kursi_list_dihapus]
        if not kursi_terisi_global[key]:
            del kursi_terisi_global[key]


def pilih_kursi(jumlah, kursi_terisi):
    kursi_terpilih = []

    while len(kursi_terpilih) < jumlah:
        kursi_terisi_semua = kursi_terisi + kursi_terpilih
        tampilkan_kursi(kursi_terisi_semua)

        try:
            pilih = int(input(f"Pilih kursi ke-{len(kursi_terpilih)+1}: "))
            if pilih < 1 or pilih > 20:
                print(" Hanya kursi 1-20.")
                continue

            if pilih in kursi_terisi_semua:
                print(" Kursi sudah terisi.")
                continue

            kursi_terpilih.append(pilih)

        except ValueError:
            print(" Input harus angka.")

    return kursi_terpilih


# ============================================================
# PEMBAYARAN
# ============================================================
def pilih_pembayaran():
    print("\n=== METODE PEMBAYARAN ===")
    print("1. COD")
    print("2. QRIS")
    print("3. Transfer")

    while True:
        pilih = input("Pilih metode: ")

        if pilih == "1":
            return "COD", "Belum Bayar"
        elif pilih == "2":
            return "QRIS", "Sudah Bayar"
        elif pilih == "3":
            return "Transfer", "Sudah Bayar"
        else:
            print(" Pilihan salah.")


# ============================================================
# CRUD
# ============================================================
def pesan_tiket():
    tampil_tujuan()

    try:
        tujuan = daftar_tujuan[int(input("\nPilih tujuan: ")) - 1]
    except (ValueError, IndexError):
        print("Pilihan tidak valid.")
        return

    print("\n=== PILIH BUS ===")
    for i, bus in enumerate(jenis_bus, 1):
        print(f"{i}. {bus}")

    try:
        bus = jenis_bus[int(input("Pilih bus: ")) - 1]
    except (ValueError, IndexError):
        print("Pilihan salah.")
        return

    print("\n=== PILIH LAYANAN ===")
    print("1. VIP (+Rp 50.000)")
    print("2. Ekonomi (Rp 0)")

    layanan = "VIP" if input("Pilih layanan: ") == "1" else "EKO"
    tambahan = layanan_bus[layanan]

    try:
        jumlah = int(input("Jumlah tiket: "))
        if jumlah <= 0 or jumlah > 20:
            print("Jumlah tiket tidak valid.")
            return
    except ValueError:
        print("Input harus angka.")
        return

    jadwal = input_jadwal()
    kursi_terisi = ambil_kursi_terisi(tujuan, bus, jadwal)
    kursi_dipilih = pilih_kursi(jumlah, kursi_terisi)

    hitung = hitung_total(harga_tiket[tujuan], jumlah, tambahan)

    metode, status = pilih_pembayaran()
    pid = buat_id_pesanan()

    data_pesanan[pid] = {
        "id": pid,
        "nama": input("Nama pemesan: "),
        "tujuan": tujuan,
        "bus": bus,
        "layanan": layanan,
        "harga": harga_tiket[tujuan],
        "tambahan": tambahan,
        "jumlah": jumlah,
        "jadwal": jadwal,
        "kursi": kursi_dipilih,
        "subtotal": hitung["subtotal"],
        "potongan": 0,
        "total": hitung["total"],
        "metode": metode,
        "status": status
    }

    simpan_kursi_terpakai(tujuan, bus, jadwal, kursi_dipilih)

    print("\n=== PESANAN BERHASIL ===")
    tampilkan_detail(pid)


def tampilkan_detail(pid):
    p = data_pesanan[pid]
    print("\n==========================")
    print("       DETAIL PESANAN")
    print("==========================")
    print(f"ID Pesanan   : {p['id']}")
    print(f"Nama         : {p['nama']}")
    print(f"Tujuan       : {p['tujuan']}")
    print(f"Bus          : {p['bus']}")
    print(f"Layanan      : {p['layanan']}")
    print(f"Jumlah       : {p['jumlah']}")
    print(f"Jadwal       : {p['jadwal']}")
    print(f"Kursi        : {p['kursi']}")
    print(f"Total Bayar  : Rp {p['total']:,}")
    print(f"Pembayaran   : {p['metode']}")
    print(f"Status       : {p['status']}")
    tampilkan_kursi(p["kursi"])


def lihat_tiket():
    if not data_pesanan:
        print("\nBelum ada pesanan.")
        return

    print("\n=== SEMUA PESANAN ===")
    for pid, p in data_pesanan.items():
        print(f"{pid} | {p['nama']} | {p['tujuan']} | Total: Rp {p['total']:,}")

    detail = input("Masukkan ID untuk lihat detail: ").upper()
    if detail in data_pesanan:
        tampilkan_detail(detail)


def ubah_tiket():
    pid = input("Masukkan ID pesanan: ").upper()

    if pid not in data_pesanan:
        print("ID tidak ditemukan.")
        return

    p = data_pesanan[pid]
    
    print("\n1. Reschedule jadwal")
    print("2. Ganti kursi")

    pilihan = input("Pilih menu: ")

    if pilihan == "1":
        hapus_kursi_terpakai(p["tujuan"], p["bus"], p["jadwal"], p["kursi"])
        new_jadwal = input_jadwal()
        kursi_terisi_baru = ambil_kursi_terisi(p["tujuan"], p["bus"], new_jadwal)

        print(f"\n--- Pilih kursi untuk jadwal baru ({new_jadwal}) ---")
        new_kursi = pilih_kursi(p["jumlah"], kursi_terisi_baru)

        p["jadwal"] = new_jadwal
        p["kursi"] = new_kursi
        simpan_kursi_terpakai(p["tujuan"], p["bus"], new_jadwal, new_kursi)

        print(" Reschedule berhasil.")
        tampilkan_detail(pid)

    elif pilihan == "2":
        hapus_kursi_terpakai(p["tujuan"], p["bus"], p["jadwal"], p["kursi"])
        kursi_terisi = ambil_kursi_terisi(p["tujuan"], p["bus"], p["jadwal"])

        print(f"\n--- Pilih kursi baru ({p['jadwal']}) ---")
        new_kursi = pilih_kursi(p["jumlah"], kursi_terisi)

        p["kursi"] = new_kursi
        simpan_kursi_terpakai(p["tujuan"], p["bus"], p["jadwal"], new_kursi)

        print(" Kursi berhasil diubah.")
        tampilkan_detail(pid)


def batalkan_tiket():
    pid = input("Masukkan ID pesanan: ").upper()

    if pid not in data_pesanan:
        print("ID tidak ditemukan.")
        return

    p = data_pesanan[pid]
    tujuan, bus, jadwal, kursi_dihapus = p["tujuan"], p["bus"], p["jadwal"], p["kursi"]

    hapus_kursi_terpakai(tujuan, bus, jadwal, kursi_dihapus)
    del data_pesanan[pid]

    print(f"\n Pesanan **{pid}** berhasil dibatalkan.")

    if p["metode"] in ["QRIS", "Transfer"]:
        print(" Refund akan diproses.")


# ============================================================
# MENU UTAMA
# ============================================================
def menu_utama():
    while True:
        print("\n========== MENU UTAMA ==========")
        print("1. Pesan tiket")
        print("2. Lihat tiket")
        print("3. Ubah tiket")
        print("4. Batalkan tiket")
        print("5. Admin Mode")
        print("6. Keluar")

        pilih = input("Pilih menu: ")

        if pilih == "1":
            pesan_tiket()
        elif pilih == "2":
            lihat_tiket()
        elif pilih == "3":
            ubah_tiket()
        elif pilih == "4":
            batalkan_tiket()
        elif pilih == "5":
            admin_login()
        elif pilih == "6":
            print("Terima kasih!")
            break
        else:
            print("Pilihan tidak valid.")


if __name__ == "__main__":
    menu_utama()
