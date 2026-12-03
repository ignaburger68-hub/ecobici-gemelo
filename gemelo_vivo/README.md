# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 22:38 (hora de Ciudad de México).

## Último pronóstico: 02/12 22:38 a 23:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 25 / 25 | 0.00 | 1.00 | 20-25 |
| 117 Londres-Nápoles | 0 / 25 | 1.00 | 0.00 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 28 / 28 | 0.00 | 0.99 | 27-28 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.94 | 27-29 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.89 | 26-28 |
| 256 Gómez Farías-Sadi Carnot | 17 / 18 | 0.00 | 0.85 | 15-18 |
| 086 Sullivan-Insurgentes | 8 / 11 | 0.01 | 0.73 | 7-11 |
| 255 José Rosas Moreno-Guillermo  | 25 / 28 | 0.00 | 0.69 | 25-28 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 26 | 0.00 | 0.64 | 24-26 |
| 085 Rosas Moreno - Sullivan | 13 / 15 | 0.00 | 0.63 | 12-15 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (25/25) a 117 (0/25)
2. Llevar **11 bicis** de 263 (28/28) a 116 (2/21)
3. Llevar **6 bicis** de 450 (28/29) a 026 (3/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1149 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.039 |
| Sin resincronizar | 0.236 | 0.086 |
| Persistencia | 0.239 | 0.065 |
| Persistencia 0/1 | 0.239 | 0.065 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
