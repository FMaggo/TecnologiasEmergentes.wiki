## 3. Transformaciones Implementadas

### 3.1 Conversión a Escala de Grises

Antes de aplicar las transformaciones grises, cada píxel BGR se convierte usando la fórmula de luminancia BT.601:

```
Gray = 0.07·B + 0.72·G + 0.21·R
```

Esta operación es paralelizada con `#pragma omp parallel for` dado que cada píxel es independiente.

### 3.2 Inversión Horizontal

Dado un píxel en la columna `col` de la fila `row`, su nueva posición es `(row, W-1-col)`.

```c
#pragma omp parallel for schedule(static)
for (long row = 0; row < H; row++) {
    for (long col = 0; col < W; col++) {
        flipped[row * W + col] = gray[row * W + (W - 1 - col)];
    }
}
```

### 3.3 Inversión Vertical

El píxel en la fila `row` se copia a la fila `H-1-row`.

```c
#pragma omp parallel for schedule(static)
for (long row = 0; row < H; row++) {
    memcpy(&flipped[row * W], &gray[(H - 1 - row) * W], W);
}
```

### 3.4 Desenfoque Box Blur (kernel 5×5)

Para cada píxel se promedia el valor de todos los vecinos dentro de la ventana `[-half, half]²`, manejando bordes con recorte (*clamp*).

```c
int half = BLUR_KERNEL / 2;  // 2 para kernel 5x5

#pragma omp parallel for schedule(static)
for (long row = 0; row < H; row++) {
    for (long col = 0; col < W; col++) {
        long sum = 0, count = 0;
        for (int dy = -half; dy <= half; dy++) {
            for (int dx = -half; dx <= half; dx++) {
                long r = row + dy, c = col + dx;
                if (r >= 0 && r < H && c >= 0 && c < W) {
                    sum += gray[r * W + c];
                    count++;
                }
            }
        }
        blurred[row * W + col] = (unsigned char)(sum / count);
    }
}
```