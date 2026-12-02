# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 22:26 (hora de Ciudad de México).

## Último pronóstico: 01/12 22:25 a 23:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 26-28 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.98 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 26 / 26 | 0.00 | 0.98 | 22-26 |
| 113 General Prim-Versalles | 0 / 14 | 0.97 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 29 / 30 | 0.00 | 0.90 | 24-30 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.73 | 22-25 |
| 118 Liverpool-Dinamarca | 1 / 16 | 0.72 | 0.00 | 0-3 |
| 119 Turín-Abraham González | 20 / 23 | 0.00 | 0.69 | 19-23 |
| 260 Av. Juárez-Balderas | 16 / 17 | 0.00 | 0.67 | 10-17 |
| 008 Reforma - General Prim | 1 / 15 | 0.63 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (29/30) a 003 (0/29)
2. Llevar **10 bicis** de 450 (28/28) a 113 (0/14)
3. Llevar **11 bicis** de 270 (26/26) a 116 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1077 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.240 | 0.061 |
| Persistencia 0/1 | 0.240 | 0.061 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
