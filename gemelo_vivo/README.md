# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 22:10 (hora de Ciudad de México).

## Último pronóstico: 02/12 22:10 a 23:10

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
| 117 Londres-Nápoles | 0 / 26 | 1.00 | 0.00 | 0-1 |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 263 Sadi Carnot - Gómez Farias | 28 / 28 | 0.00 | 0.98 | 26-28 |
| 555 Ribera de San Cosme - Insurg | 28 / 29 | 0.00 | 0.96 | 26-29 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.92 | 26-28 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.84 | 24-26 |
| 086 Sullivan-Insurgentes | 8 / 12 | 0.00 | 0.84 | 7-12 |
| 255 José Rosas Moreno-Guillermo  | 28 / 30 | 0.00 | 0.73 | 27-30 |
| 020 Reforma- Río Támesis | 19 / 20 | 0.00 | 0.69 | 17-20 |
| 256 Gómez Farías-Sadi Carnot | 18 / 20 | 0.00 | 0.67 | 16-20 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (28/29) a 117 (0/26)
2. Llevar **11 bicis** de 450 (29/29) a 116 (2/21)
3. Llevar **7 bicis** de 086 (8/12) a 118 (2/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1147 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.039 |
| Sin resincronizar | 0.236 | 0.086 |
| Persistencia | 0.240 | 0.065 |
| Persistencia 0/1 | 0.240 | 0.065 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
