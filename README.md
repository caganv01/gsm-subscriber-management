# GSM Subscriber Management System

[Türkçe](#turkce) · [English](#english)

<a id="turkce"></a>
## Türkçe

Üniversitede 2. sınıf C programlama dersi kapsamında bireysel olarak hazırladığım konsol tabanlı abone yönetim ödevi.

Struct, dizi, fonksiyon ve string işlemlerini; doğrusal arama, dizi kaydırma ve bubble sort ile uyguladım. Arayüz ve kaynak kod yorumları Türkçe.

### Özellikler

- Abone ekleme, silme ve güncelleme
- İsim, soyisim veya kimlik numarasıyla arama
- Belirli bir yıldaki operatör değişikliklerini raporlama
- Operatör bazında sadakat raporu
- Kampanyaları abone sayısına göre sıralama

### Dosyalar

- [src/main.c](src/main.c): Menü, abone işlemleri ve raporlar
- [src/veri_seti.h](src/veri_seti.h): Veri yapıları ve başlangıç kayıtları

### Derleme ve çalıştırma

GCC kurulu olmalı. Repo kökünde aşağıdaki komutları çalıştır:

**Windows / PowerShell**

```powershell
New-Item -ItemType Directory -Force build | Out-Null
gcc -std=c11 -Wall -Wextra -Wpedantic src/main.c -o build/gsm-subscriber-system.exe
.\build\gsm-subscriber-system.exe
```

**Linux / macOS**

```sh
mkdir -p build
gcc -std=c11 -Wall -Wextra -Wpedantic src/main.c -o build/gsm-subscriber-system
./build/gsm-subscriber-system
```

Menüden işlem seçilir; `6` ve `7` raporları gösterir, `0` programdan çıkar. Program 100 başlangıç kaydıyla açılır; yapılan değişiklikler bellekte tutulur ve program kapanınca kaybolur.

### Lisans

[MIT](LICENSE)

---

## English

A console-based subscriber management assignment I developed individually for my second-year university C programming course.

I practiced structs, arrays, functions, and string handling through linear search, array shifting, and bubble sort. The interface and source comments are in Turkish.

### Features

- Add, delete, and update subscribers
- Search by name, surname, or identification number
- Report operator changes for a selected year
- Show operator loyalty counts
- Rank campaigns by subscriber count

### Files

- [src/main.c](src/main.c): Menu, subscriber operations, and reports
- [src/veri_seti.h](src/veri_seti.h): Data structures and initial records

### Build and run

Install GCC and run these commands from the repository root:

**Windows / PowerShell**

```powershell
New-Item -ItemType Directory -Force build | Out-Null
gcc -std=c11 -Wall -Wextra -Wpedantic src/main.c -o build/gsm-subscriber-system.exe
.\build\gsm-subscriber-system.exe
```

**Linux / macOS**

```sh
mkdir -p build
gcc -std=c11 -Wall -Wextra -Wpedantic src/main.c -o build/gsm-subscriber-system
./build/gsm-subscriber-system
```

Choose an operation from the menu; `6` and `7` show reports, and `0` exits. The program starts with 100 records. Changes are held in memory and are lost when the program closes.

### License

[MIT](LICENSE)
