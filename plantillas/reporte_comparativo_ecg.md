# Reporte comparativo ECG

## Equipo

- Integrantes:
- Fecha:
- Commit final:

## 1. Configuración

| Parámetro | PhysioNet | BIOPAC | Vernier |
|---|---|---|---|
| Registro / sujeto codificado | | ANVARG_ECG (MP150) | |
| Montaje / derivación | | CH1 Lead I, CH2 Lead II, CH3 Chest, CH40-43 | |
| Frecuencia de muestreo | | 500 Hz (2 ms) | |
| Unidades | | mV | |
| Filtros conocidos | | Gain 3, Mode 1, lpn35Hz=0, hp=1 | |
| Duración analizada | 10 s | 10 s | 10 s |

## 2. Intervalos R–R

### PhysioNet

| Intervalo | RR (s) | FC (lpm) |
|---|---:|---:|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

### BIOPAC

| Intervalo | RR (s) | FC (lpm) |
|---|---:|---:|
| 1 | | |
| 1 | 0.800 | 75.00 |
| 2 | 0.774 | 77.52 |
| 3 | 0.756 | 79.37 |
| 4 | 0.748 | 80.21 |
| 5 | 0.734 | 81.74 |
### Vernier

| Intervalo | RR (s) | FC (lpm) |
|---|---:|---:|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

## 3. Resultados

| Parámetro | PhysioNet | BIOPAC | Vernier |
|---|---:|---:|---:|
| RR promedio (s) | | 0.762 | |
| FC promedio (lpm) | | 78.77 | |
| Amplitud de R | | ~0.85 mV (Lead II) | |
| Estabilidad de línea basal (1-3) | | 2 | |
| Claridad QRS (1-3) | | 3 | |
| Ruido de alta frecuencia (1-3) | | 2 | |
| Artefactos de movimiento (1-3) | | 2 | |

## 4. Discusión

1. ¿En cuál registro fue más sencillo identificar los QRS? ¿Por qué?
2. ¿Son directamente comparables las frecuencias cardíacas de PhysioNet y los voluntarios? Justifique.
3. ¿Son directamente comparables las amplitudes de R? Justifique.
4. ¿Qué diferencias pueden explicarse por la derivación o colocación de electrodos?
5. ¿Qué diferencias pueden atribuirse a la cadena de adquisición?
6. Antes de aplicar filtrado digital, ¿qué problema intentaría corregir primero en la adquisición?

## 5. Figuras

Inserte una figura representativa de cada fuente, sin datos identificables.

## 6. Conclusión instrumental

Explique brevemente qué aprendió el equipo sobre adquisición, documentación, calidad y comparación de señales ECG.
