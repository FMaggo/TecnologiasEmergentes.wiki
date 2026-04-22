---

## 8. Análisis y Conclusiones

### 8.1 Observaciones Esperadas

**Transformaciones de flip (H y V):**
- Son operaciones de **copia de memoria** con acceso secuencial.
- Limitadas por el ancho de banda de memoria, no por CPU.
- El speedup puede **platearse** rápidamente con más threads por contención de memoria.

**Desenfoque Box Blur:**
- Es la transformación más costosa computacionalmente (O(W·H·k²)).
- Se beneficia **más** del paralelismo al ser intensiva en cómputo.
- Se espera mejor speedup al pasar de 6 → 12 threads que de 12 → 18.

**Ley de Amdahl:**
- Aunque todas las transformaciones son paralelizables, la lectura/escritura del archivo BMP es secuencial y representa una fracción fija del tiempo total.
- Esto limita el speedup máximo teórico.

### 8.2 Comportamiento del Scheduler de OpenMP Tasks

Con `#pragma omp task`, el runtime de OpenMP asigna las tareas a threads libres del pool. Con:

- **6 threads:** Cada tarea ocupa un thread; ejecución simultánea perfecta de las 6 tareas, pero sin paralelismo interno extra.
- **12 threads:** Las 6 tareas se distribuyen; cada tarea tiene ~2 threads para sus bucles internos.
- **18 threads:** ~3 threads por tarea; mayor paralelismo interno, pero más overhead de sincronización.

### 8.3 Conclusiones

> 📝 **Instrucción:** Completa esta sección con base en tus resultados experimentales reales.

```
[COMPLETAR con tus conclusiones basadas en los datos medidos]

Ejemplo de estructura:
- "Se observó un speedup de X al pasar de 6 a 12 threads, representando
  una mejora del Y% en el tiempo total."
- "El blur_color fue consistentemente la operación más costosa, representando
  el Z% del tiempo total con 6 threads."
- "Aumentar de 12 a 18 threads mostró rendimientos decrecientes, con una
  eficiencia del A% debido a..."
```