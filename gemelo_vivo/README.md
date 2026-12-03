# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 22:24 (hora de Ciudad de México).

## Último pronóstico: 02/12 22:24 a 23:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 1.00 | 26-28 |
| 117 Londres-Nápoles | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 26 / 27 | 0.00 | 0.95 | 23-27 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.93 | 27-29 |
| 255 José Rosas Moreno-Guillermo  | 26 / 27 | 0.00 | 0.90 | 25-27 |
| 086 Sullivan-Insurgentes | 9 / 12 | 0.00 | 0.83 | 8-12 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.78 | 24-26 |
| 085 Rosas Moreno - Sullivan | 13 / 15 | 0.00 | 0.73 | 12-15 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.66 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 16 / 18 | 0.00 | 0.66 | 14-18 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (26/27) a 117 (0/26)
2. Llevar **12 bicis** de 098 (28/28) a 118 (1/18)
3. Llevar **7 bicis** de 086 (9/12) a 008 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1148 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
