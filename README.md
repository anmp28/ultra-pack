# UPK Project | ultra_pack

**ultra_pack** es una herramienta de línea de comandos (CLI) de alto rendimiento escrita en **Rust**, diseñada específicamente para comprimir y descomprimir directorios masivos (como instalaciones de videojuegos o copias de seguridad de **50 GB a 100 GB+**) manteniendo un consumo mínimo de memoria RAM.

> **Aviso sobre el formato:** El formato contenedor `.upk` (`UPK2`) es exclusivo de **ultra_pack**. No es compatible con herramientas tradicionales como WinRAR, 7-Zip o `tar`; es indispensable utilizar este binario tanto para empaquetar como para extraer los archivos.

---

## Características principales

* **Arquitectura en streaming multihilo:** Divide los datos en bloques independientes de **16 MiB** y los procesa en paralelo utilizando todos los núcleos disponibles de la CPU mediante un sistema de *backpressure* (control de flujo) que evita saturar la memoria RAM.
* **Compresión Zstd con Long-Distance Matching (LDM):** Aprovecha una ventana de búsqueda amplia ($2^{24}$ bytes) para detectar patrones repetitivos a larga distancia, logrando excelentes ratios de compresión a altas velocidades.
* **Modo RAW inteligente:** Si un bloque contiene datos que ya están comprimidos (como vídeos, texturas empaquetadas o archivos `.zip`/`.7z`) y el tamaño comprimido resulta igual o mayor al original, `ultra_pack` lo almacena sin comprimir (`RAW`) automáticamente para ahorrar CPU y tiempo de extracción.
* **Verificación de integridad con BLAKE3:** Cada bloque de 16 MiB incorpora su propio hash criptográfico **BLAKE3**. Durante la descompresión se valida bloque por bloque, garantizando que ningún archivo se extraiga corrupto.
* **Seguridad en rutas:** Sanitiza las rutas relativas del manifiesto durante la extracción para prevenir ataques de tipo *Path Traversal*.

---

## Requisitos e instalación en Linux (Debian / Ubuntu)

Para compilar e instalar `ultra_pack` desde el repositorio en sistemas basados en Debian o Ubuntu, sigue estos pasos en tu terminal:

### 1. Instalar herramientas de compilación y Rust
```bash
sudo apt update && sudo apt install -y build-essential pkg-config curl ca-certificates
curl --proto '=https' --tlsv1.2 -sSf [https://sh.rustup.rs](https://sh.rustup.rs) | sh -s -- -y
source "$HOME/.cargo/env"
```

### 2. Clonar, compilar e instalar el binario
```bash
git clone <URL_DEL_REPOSITORIO> ultra_pack
cd ultra_pack
cargo build --release
sudo cp target/release/ultra_pack /usr/local/bin/ultra_pack
```

Verifica que la instalación sea correcta ejecutando:
```bash
ultra_pack --help
```

---

## Uso

> **Recomendación:** Envuelve siempre las rutas entre comillas dobles (`"..."`) para evitar errores si los nombres de carpetas o archivos contienen espacios.

### Comprimir una carpeta o archivo (`pack`)

```bash
ultra_pack pack "<ruta_entrada>" "<ruta_salida.upk>" [nivel_zstd]
```

* **`nivel_zstd` (opcional):** Valor entero entre `1` y `22` (por defecto es `3`).
  * Niveles `1`–`3`: Ideales para máxima velocidad con buena compresión.
  * Niveles `6`–`12`: Mayor reducción de tamaño a costa de un tiempo de empaquetado más largo.
  * Niveles `19`–`22`: Compresión extrema (requiere considerablemente más CPU).

**Ejemplo:**
```bash
ultra_pack pack "$HOME/Juegos/GTA_IV" "$HOME/Backups/GTA_IV.upk" 3
```

> **Consejo para máxima compresión:** Empaqueta siempre las carpetas con los archivos sin comprimir. Si comprimes archivos que ya están en formato `.rar`, `.zip` o `.7z`, `ultra_pack` los guardará en modo `RAW` sin reducir su tamaño.

---

### Descomprimir un archivo `.upk` (`unpack`)

```bash
ultra_pack unpack "<archivo.upk>" "<carpeta_destino>"
```

Durante este proceso, la herramienta reconstruirá la estructura original de directorios y verificará el hash **BLAKE3** de cada bloque antes de escribirlo en disco. Si la carpeta de destino no existe, se creará automáticamente.

**Ejemplo:**
```bash
ultra_pack unpack "$HOME/Backups/GTA_IV.upk" "$HOME/Juegos/GTA_IV"
```

---

## Compilación cruzada para Windows (`.exe`) desde Linux

Si deseas generar un ejecutable portable para Windows de 64 bits desde tu entorno Linux, instala el enlazador MinGW y compila el objetivo `x86_64-pc-windows-gnu`:

```bash
sudo apt install -y gcc-mingw-w64-x86-64
rustup target add x86_64-pc-windows-gnu
sudo update-alternatives --set x86_64-w64-mingw32-gcc /usr/bin/x86_64-w64-mingw32-gcc-posix

CC_x86_64_pc_windows_gnu=x86_64-w64-mingw32-gcc \
AR_x86_64_pc_windows_gnu=x86_64-w64-mingw32-ar \
RUSTFLAGS="-C linker=x86_64-w64-mingw32-gcc -C link-arg=-static" \
cargo build --release --target x86_64-pc-windows-gnu
```

El binario independiente quedará generado en:
```text
target/x86_64-pc-windows-gnu/release/ultra_pack.exe
```
