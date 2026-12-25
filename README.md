# Overclock de RAM DDR4 (2667 → 3200 MT/s) en ASUS Vivobook X515EA vía UEFI NVRAM (`RU.efi`)

Documentación técnica paso a paso para habilitar **3200 MT/s** en una laptop **ASUS Vivobook X515EA (Intel Core 11.ª Gen)** con memoria mixta (4 GB soldados + 8 GB SO-DIMM), modificando directamente las variables UEFI `SaSetup` y `CpuSetup` desde **UEFI Shell** y **RU.efi**.

> ⚠️ **Advertencia y recuperación:** Editar variables NVRAM del BIOS conlleva riesgo de *no-POST* (pantalla negra). Si tras reiniciar el equipo no da video después de **90 segundos**, apágalo manteniendo el botón de encendido 10 segundos, deja **solo el cargador conectado** (sin USBs) y mantén el botón de encendido **40 segundos seguidos** para ejecutar el reinicio de EC/CMOS de ASUS y volver a fábrica.

---

## 🎯 ¿Por qué ocurría esto y para qué sirve el mod?

### ¿Por qué una RAM de 3200 MT/s trabajaba a 2667 MT/s?
Aunque tanto la memoria soldada de 4 GB como el módulo Kllisre de 8 GB están especificados para **3200 MT/s**, al combinarse el BIOS de ASUS negocia la velocidad usando la tabla **JEDEC** más conservadora que comparten ambos módulos. Muchos módulos económicos (como Kllisre) traen su perfil base JEDEC en **2667 MT/s** (o con timings distintos a los de la RAM soldada) y dependen de XMP o ajuste manual para llegar a 3200 MT/s. Como el BIOS de las laptops ASUS Vivobook oculta por completo los menús de XMP y perfiles de memoria, el equipo queda limitado automáticamente a **2667 MT/s**.

### ¿Para qué se hizo esta modificación?
* **Aprovechar el 100% del hardware instalado:** Recuperar los **~533 MT/s** de ancho de banda que estaban bloqueados por software, sin cambiar de módulo ni subir el voltaje (`1.20 V`).
* **Mejorar el rendimiento gráfico (Intel Iris Xe):** Los gráficos integrados no tienen VRAM dedicada y dependen directamente de la velocidad de la RAM del sistema; pasar de 2667 a 3200 MT/s mejora la fluidez en tareas gráficas, edición y juegos ligeros.
* **Mayor agilidad general:** Reduce tiempos de respuesta en multitarea y aplicaciones pesadas que consumen ancho de banda de memoria.

---

## 💻 Hardware de referencia

* **Equipo:** ASUS Vivobook X515EA (Intel Core 11.ª Gen / Intel Iris Xe Graphics)
* **Memoria RAM:** 12 GB DDR4 (4 GB soldados + 8 GB Kllisre DDR4-3200 SO-DIMM)
* **Voltaje:** `1.20 V` (sin modificar)

---

## 📋 Fase 1: Preparación en Windows

### 1. Descifrar BitLocker (unidad del sistema)
Antes de desactivar Secure Boot, verifica que `C:` esté completamente descifrada para evitar pantallas de recuperación:

```cmd
manage-bde -status C:
```
*Confirmación:* `Estado de conversión: Descifrado completo`, `Porcentaje cifrado: 0.0%` y `Protección desactivada`. *(Si tienes unidades secundarias cifradas, pausa el proceso con `manage-bde -pause D:` y desconéctalas si son externas).*

### 2. Crear el USB booteable (MBR + FAT32)
En el firmware AMI de ASUS, el arranque UEFI desde USB funciona de forma más confiable con tabla **MBR** y formato **FAT32**.

1. Abre **Símbolo del sistema (Administrador)** y formatea el pendrive con `diskpart` *(reemplaza `X` por el número de tu USB)*:
   ```cmd
   diskpart
   list disk
   select disk X
   clean
   convert mbr
   create partition primary
   format fs=fat32 quick label="UEFI"
   assign letter=E
   exit
   ```
2. Descarga **`shellx64.efi`** desde [pbatard/UEFI-Shell](https://github.com/pbatard/UEFI-Shell/releases) y **`RU.efi`** (versión X64).
3. Copia los archivos al pendrive con esta estructura exacta:
   ```text
   E:\
   ├── RU.efi
   └── EFI\
       └── BOOT\
           └── BOOTX64.EFI   <-- (shellx64.efi renombrado)
   ```

### 3. Configurar el BIOS
1. Reinicia y entra al BIOS con **`F2`** → **`F7`** (*Advanced Mode*).
2. Desactiva **Secure Boot** (`Security` → `Secure Boot`) y **Fast Boot** (`Boot`).
3. Guarda y sal con **`F10`**.

---

## 🔧 Fase 2: Modificación de variables UEFI en `RU.efi`

1. Con el pendrive conectado, reinicia presionando **`Esc`** repetidamente y selecciona tu unidad **`UEFI:`**.
2. En la consola de **UEFI Shell**, accede al pendrive y ejecuta `RU.efi`:
   ```text
   fs0:
   RU.efi
   ```
3. Presiona **`Alt + C`** → **`UEFI Variable`** para abrir las variables.
   * *Navegación:* **`Ctrl + AvPág`** / **`Ctrl + RePág`** para cambiar de página, **`Enter`** para editar/confirmar una celda y **`Ctrl + W`** para guardar en la NVRAM.

### 1. Variable `SaSetup` (`Size: 0x0443`)

Activa el perfil personalizado, desactiva *MRC Fast Boot* para forzar el reentrenamiento en frío, fija el ratio en 24 (`3200 MT/s`) y deja los subtimings en `00` (Auto) manteniendo `1.20 V` (`B0 04` intacto en `0x0003`–`0x0004`).

| Offset | Página / Fila / Col | Parámetro | Original | Nuevo (Hex) | Función |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **`0x013B`** | Pág. `0001` · `0130:0B` | `Memory profile` | `00` | **`01`** | Activa `Custom profile` |
| **`0x013D`** | Pág. `0001` · `0130:0D` | `Fast Boot` (MRC) | `01` | **`00`** | Desactiva MRC Fast Boot (reentrenamiento) |
| **`0x000E`** | Pág. `0000` · `0000:0E` | `Memory Ratio` | `14` | **`18`** | Ratio 24 (`3200 MT/s`) |
| **`0x0010`** | Pág. `0000` · `0010:00` | `tCL` | `14` | **`16`** | CAS Latency = `22` |
| **`0x0011`–`0x0012`** | Pág. `0000` · `0010:01–02` | `tCWL`, `tFAW` | `14 2A` | **`00 00`** | Auto |
| **`0x0014`** | Pág. `0000` · `0010:04` | `tRAS` (byte bajo) | `2D` | **`34`** | tRAS = `52` *(dejar `0x0015` en `00`)* |
| **`0x0016`** | Pág. `0000` · `0010:06` | `tRCD / tRP` | `14` | **`16`** | tRCD / tRP = `22` |
| **`0x0017`–`0x001A`** | Pág. `0000` · `0010:07–0A` | `tREFI`, `tRFC` | `A9 2A EA 01` | **`00 00 00 00`** | Auto |
| **`0x001C`–`0x001D`** | Pág. `0000` · `0010:0C–0D` | `tRTP`, `tWR` | `0C 18` | **`00 00`** | Auto |
| **`0x001F`** | Pág. `0000` · `0010:0F` | `NMode` | `01` | **`00`** | Auto *(usar `02` para forzar `2T` si se requiere mayor margen)* |

* **Verificación visual (Página `0000`):**
  * Fila `0000`: `00 00 00 B0 04 00 00 00 00 00 00 00 00 00 18 00`
  * Fila `0010`: `16 00 00 00 34 00 16 00 00 00 00 00 00 00 00 00`
* Guarda con **`Ctrl + W`** y confirma el aviso **`Updated OK: SaSetup`**.

### 2. Variable `CpuSetup` (`Size: 0x024A`)

Habilita las banderas maestras necesarias para que el firmware aplique el perfil personalizado configurado en `SaSetup`.

| Offset | Página / Fila / Col | Parámetro | Original | Nuevo (Hex) | Función |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **`0x00DF`** | Pág. `0000` · `00D0:0F` | `Overclocking Lock` | `01` | **`00`** | Desactiva el bloqueo OC (MSR `0x194` bit 20) |
| **`0x0135`** | Pág. `0001` · `0130:05` | `OverClocking Feature` | `00` | **`01`** | Habilita el menú de rendimiento de CPU/RAM |

* Guarda con **`Ctrl + W`** y confirma el aviso **`Updated OK: CpuSetup`**.
* Reinicia con **`Ctrl + Alt + Supr`** y **retira el pendrive USB** apenas se apague la pantalla. El primer encendido tardará entre 30 y 60 segundos mientras la placa completa el entrenamiento de memoria.

---

## 📊 Resultados verificados

| Métrica | Antes (JEDEC Stock) | Después (Mod NVRAM) |
| :--- | :---: | :---: |
| **Velocidad efectiva** | `2667 MT/s` | **`3200 MT/s`** |
| **DRAM Frequency (CPU-Z)** | `1344.1 MHz` | **`1612.7 MHz`** |
| **Timings primarios** | `20-20-20-45` | **`22-22-22-52`** |
| **tRFC** | `490 clocks` | **`560 clocks`** (Auto) |
| **Command Rate** | `1T` | **`1T`** |

---

## ✅ Notas finales y persistencia

1. **Estabilidad:** Validar con **OCCT (Memory)** durante 15–30 minutos o con el Diagnóstico de memoria de Windows (`mdsched.exe`).
2. **Reactivar seguridad:** Volver a activar **Secure Boot** y **Fast Boot** en el BIOS (**sin** usar *Load Optimized Defaults*).
3. **Persistencia de NVRAM:** Este modelo no cuenta con pila CMOS (CR2032) independiente; utiliza la batería principal para mantener la configuración del BIOS. Si la laptop opera sin batería interna, cualquier desconexión del cargador restablecerá los valores de fábrica. Con batería instalada, los cambios se conservan de forma permanente.
