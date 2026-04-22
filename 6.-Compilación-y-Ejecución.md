## 6. Compilación y Ejecución

### 6.1 Compilación

```bash
gcc -O2 -fopenmp image_transforms_omp.c -o image_transforms_omp
```

| Flag | Descripción |
|---|---|
| `-O2` | Optimización nivel 2 |
| `-fopenmp` | Habilita directivas OpenMP |

### 6.2 Ejecución

```bash
# Con 6 threads
./image_transforms_omp landscape_4k.bmp portrait_high.bmp texture_map.bmp 6

# Con 12 threads
./image_transforms_omp landscape_4k.bmp portrait_high.bmp texture_map.bmp 12

# Con 18 threads
./image_transforms_omp landscape_4k.bmp portrait_high.bmp texture_map.bmp 18
```

### 6.3 Salida Esperada

```
=============================================
 Transformaciones BMP con OpenMP (tasks)
 Kernel de blur: 5x5
 Threads solicitados: 12
=============================================

[IMG] landscape_4k.bmp  (3840 x 2160 px)
[OMP] Threads: 12
  [T3] flip_h_gray    -> 0.412 s
  [T1] flip_v_gray    -> 0.389 s
  [T7] flip_h_color   -> 0.401 s
  [T5] flip_v_color   -> 0.384 s
  [T9] blur_gray      -> 1.823 s
  [T11] blur_color    -> 2.105 s
[TOTAL] landscape_4k.bmp  con 12 threads -> 2.207 s
```