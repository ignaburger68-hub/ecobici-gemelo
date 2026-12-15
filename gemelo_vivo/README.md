# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 18:18 (hora de Ciudad de México).

## Último pronóstico: 14/12 18:18 a 19:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 1.00 | 26-30 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 31-33 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 16-20 |
| 048 Independencia - Azueta | 6 / 6 | 0.07 | 1.00 | 3-6 |
| 270 De la República-Ponciano Arr | 32 / 32 | 0.00 | 0.99 | 29-32 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-8 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.99 | 25-27 |
| 112 Av. Morelos-Abraham González | 20 / 20 | 0.00 | 0.99 | 15-20 |
| 008 Reforma - General Prim | 0 / 17 | 0.98 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (33/33) a 031 (2/30)
2. Llevar **18 bicis** de 029 (30/30) a 115 (0/22)
3. Llevar **16 bicis** de 450 (30/30) a 114 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1978 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.200 | 0.089 |
| Persistencia 0/1 | 0.200 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
