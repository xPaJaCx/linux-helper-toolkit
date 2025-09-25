# Linux Helper Toolkit

Linux Helper Toolkit to aplikacja desktopowa dla systemów Linux (np. Arch Linux), która umożliwia:
- podgląd informacji o systemie w czasie rzeczywistym (CPU, RAM, dysk, uptime, kernel, architektura, procesy),
- instalację paczek z AUR (moduł w planach),
- odsłuch ulubionych stacji radiowych (moduł w planach),
- robienie notatek (moduł w planach).

## Instalacja
git clone https://github.com/xPaJaCx/linux-helper-toolkit.git

cd linux-helper-toolkit

mkdir build && cd build

cmake ..

make

./lhtk

### Wymagania
- GTKmm 3
- CMake
- Base-devel (Arch Linux)

```bash
sudo pacman -S gtkmm3 cmake base-devel
