## 2. Especificaciones del Equipo

> ⚠️ **Instrucción:** Sustituye los valores marcados con `[COMPLETAR]` con los datos reales de tu equipo. Puedes obtenerlos con los comandos indicados.

### 2.1 Procesador

| Campo | Valor |
|---|---|
| **Modelo** | [COMPLETAR — ej. Intel Core i7-12700K] |
| **Arquitectura** | [COMPLETAR — ej. Alder Lake / x86_64] |
| **Número de cores físicos** | [COMPLETAR — ej. 12 (8P + 4E)] |
| **Threads físicos (lógicos)** | [COMPLETAR — ej. 20] |
| **Frecuencia base** | [COMPLETAR — ej. 3.6 GHz] |
| **Frecuencia turbo máxima** | [COMPLETAR — ej. 5.0 GHz] |
| **Caché L3** | [COMPLETAR — ej. 25 MB] |

**Comando para obtener información del CPU (Linux):**
```bash
lscpu
# o bien:
cat /proc/cpuinfo | grep -E "model name|cpu MHz|siblings|cpu cores" | sort -u
```

**Comando para Windows (PowerShell):**
```powershell
Get-WmiObject Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed
```

### 2.2 Memoria RAM

| Campo | Valor |
|---|---|
| **Capacidad total** | [COMPLETAR — ej. 32 GB] |
| **Tipo** | [COMPLETAR — ej. DDR4-3200] |
| **Canales** | [COMPLETAR — ej. Dual Channel] |

```bash
# Linux
free -h
sudo dmidecode -t memory | grep -E "Size|Speed|Type"
```

### 2.3 Sistema Operativo

| Campo | Valor |
|---|---|
| **SO** | [COMPLETAR — ej. Ubuntu 22.04 LTS / Windows 11 22H2] |
| **Kernel (Linux)** | [COMPLETAR — ej. 6.2.0-39-generic] |
| **Compilador GCC** | [COMPLETAR — ej. GCC 12.3.0] |
| **Versión OpenMP** | [COMPLETAR — ej. OpenMP 4.5] |

```bash
# Linux
uname -a
gcc --version
echo |cpp -fopenmp -dM |grep -i openmp
```

---