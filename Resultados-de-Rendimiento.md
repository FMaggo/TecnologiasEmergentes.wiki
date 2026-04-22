---

## 7. Resultados de Rendimiento

> 📝 **Instrucción:** Completa la tabla con los tiempos medidos en tu equipo. Ejecuta cada configuración al menos 3 veces y anota el promedio.

### 7.1 Tiempos por Imagen y Número de Threads (segundos)

#### IMG-1: `landscape_4k.bmp` — [Resolución: COMPLETAR]

| Transformación | 6 threads | 12 threads | 18 threads |
|---|---|---|---|
| flip_h_gray | | | |
| flip_v_gray | | | |
| blur_gray | | | |
| flip_h_color | | | |
| flip_v_color | | | |
| blur_color | | | |
| **TOTAL** | | | |

#### IMG-2: `portrait_high.bmp` — [Resolución: COMPLETAR]

| Transformación | 6 threads | 12 threads | 18 threads |
|---|---|---|---|
| flip_h_gray | | | |
| flip_v_gray | | | |
| blur_gray | | | |
| flip_h_color | | | |
| flip_v_color | | | |
| blur_color | | | |
| **TOTAL** | | | |

#### IMG-3: `texture_map.bmp` — [Resolución: COMPLETAR]

| Transformación | 6 threads | 12 threads | 18 threads |
|---|---|---|---|
| flip_h_gray | | | |
| flip_v_gray | | | |
| blur_gray | | | |
| flip_h_color | | | |
| flip_v_color | | | |
| blur_color | | | |
| **TOTAL** | | | |

---

### 7.2 Speedup y Eficiencia

El **speedup** se calcula respecto a la ejecución con 6 threads (caso base):

```
Speedup(N) = T(6) / T(N)
Eficiencia(N) = Speedup(N) / (N / 6)
```

| Imagen | Speedup 12T | Speedup 18T | Eficiencia 12T | Eficiencia 18T |
|---|---|---|---|---|
| IMG-1 | | | | |
| IMG-2 | | | | |
| IMG-3 | | | | |

---

### 7.3 Gráficas de Rendimiento

> 📌 Se recomienda incluir aquí las siguientes gráficas (generadas con Python/matplotlib, Excel o cualquier herramienta):
>
> 1. **Tiempo total vs. Número de threads** (una línea por imagen)
> 2. **Speedup vs. Número de threads** (con línea ideal de speedup lineal para referencia)
> 3. **Eficiencia vs. Número de threads**
> 4. **Tiempo por transformación** (barras agrupadas para 6/12/18 threads)

**Script Python para generar gráficas (plantilla):**

```python
import matplotlib.pyplot as plt
import numpy as np

threads = [6, 12, 18]

# Sustituir con tus valores reales
img1_total = [X.XXX, X.XXX, X.XXX]
img2_total = [X.XXX, X.XXX, X.XXX]
img3_total = [X.XXX, X.XXX, X.XXX]

plt.figure(figsize=(10, 6))
plt.plot(threads, img1_total, 'o-', label='IMG-1 (landscape_4k)')
plt.plot(threads, img2_total, 's-', label='IMG-2 (portrait_high)')
plt.plot(threads, img3_total, '^-', label='IMG-3 (texture_map)')
plt.xlabel('Número de Threads')
plt.ylabel('Tiempo Total (s)')
plt.title('Tiempo de Ejecución vs. Threads — OpenMP Tasks')
plt.legend()
plt.grid(True)
plt.xticks(threads)
plt.savefig('tiempo_vs_threads.png', dpi=150)
plt.show()
```