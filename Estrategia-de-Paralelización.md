---

## 4. Estrategia de Paralelización

### 4.1 Paralelismo a Nivel de Tareas (`omp task`)

Las 6 transformaciones por imagen son **independientes entre sí**: ninguna depende del resultado de otra. Esto las hace ideales para distribuirlas como **tareas OpenMP**.

```
omp parallel → omp single
    │
    ├── omp task → flip_h_gray    (internamente: omp parallel for)
    ├── omp task → flip_v_gray    (internamente: omp parallel for)
    ├── omp task → blur_gray      (internamente: omp parallel for)
    ├── omp task → flip_h_color   (internamente: omp parallel for)
    ├── omp task → flip_v_color   (internamente: omp parallel for)
    └── omp task → blur_color     (internamente: omp parallel for)
              │
         omp taskwait
```

### 4.2 Paralelismo Anidado

Cada tarea contiene internamente bucles `#pragma omp parallel for`, aprovechando todos los threads disponibles para el procesamiento de píxeles.

### 4.3 Configuración de Threads

Se evalúan tres configuraciones:

| Configuración | Threads | Uso esperado |
|---|---|---|
| A | **6** | 1 thread por tarea (sin solapamiento interno) |
| B | **12** | 2 threads disponibles por tarea |
| C | **18** | 3 threads disponibles por tarea |

---

## 5. Imágenes de Prueba

Se utilizaron tres imágenes BMP de gran formato:

| ID | Archivo | Resolución | Tamaño aprox. |
|---|---|---|---|
| IMG-1 | `landscape_4k.bmp` | [COMPLETAR] | [COMPLETAR] |
| IMG-2 | `portrait_high.bmp` | [COMPLETAR] | [COMPLETAR] |
| IMG-3 | `texture_map.bmp` | [COMPLETAR] | [COMPLETAR] |

> 📌 Todas las imágenes deben tener **más de 2000 píxeles en ancho Y alto** y estar en formato BMP de **24 bits sin compresión**.

**Cómo convertir una imagen a BMP 24-bit sin compresión:**
```bash
# Con ImageMagick
convert input.jpg -type TrueColor -compress None output.bmp

# Con FFMPEG
ffmpeg -i input.jpg -vcodec bmp output.bmp
```