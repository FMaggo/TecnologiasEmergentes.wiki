---

## 9. Capturas del Monitor de Sistema

> 📌 **Instrucción:** Captura pantallas del monitor de sistema **durante la ejecución** del programa con cada configuración de threads. Las capturas deben mostrar claramente el uso de todos los núcleos.

### 9.1 Herramientas Recomendadas

| SO | Herramienta | Cómo abrir |
|---|---|---|
| Linux | `htop` | `htop` en terminal |
| Linux | GNOME System Monitor | `gnome-system-monitor` |
| Linux | `glances` | `sudo apt install glances && glances` |
| Windows | Task Manager | Ctrl+Shift+Esc → Rendimiento → CPU |
| Windows | Process Explorer | Descargar de Sysinternals |
| macOS | Activity Monitor | Spotlight → "Activity Monitor" |

### 9.2 Capturas Requeridas

Para cada número de threads (6, 12, 18) incluir:

- [ ] **Captura con 6 threads** — Monitor mostrando uso de CPU por núcleo
- [ ] **Captura con 12 threads** — Monitor mostrando uso de CPU por núcleo  
- [ ] **Captura con 18 threads** — Monitor mostrando uso de CPU por núcleo

> Las capturas deben evidenciar que múltiples núcleos están siendo utilizados simultáneamente, validando la ejecución paralela real.

**Ejemplo de comando para capturar con htop en Linux:**
```bash
# En una terminal, lanzar htop
htop

# En otra terminal, ejecutar el programa
./image_transforms_omp img1.bmp img2.bmp img3.bmp 12

# Tomar captura de pantalla durante la ejecución
```

### 9.3 Imágenes de Capturas

> Insertar aquí las capturas con el siguiente formato Markdown:

```markdown
#### Ejecución con 6 Threads
![Monitor 6 threads](screenshots/monitor_6_threads.png)

#### Ejecución con 12 Threads
![Monitor 12 threads](screenshots/monitor_12_threads.png)

#### Ejecución con 18 Threads
![Monitor 18 threads](screenshots/monitor_18_threads.png)
```