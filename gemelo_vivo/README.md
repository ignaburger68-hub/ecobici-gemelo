# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 20:40 (hora de Ciudad de México).

## Último pronóstico: 10/12 20:40 a 21:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.4 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 26 / 26 | 0.00 | 1.00 | 24-26 |
| 270 De la República-Ponciano Arr | 26 / 26 | 0.00 | 1.00 | 21-26 |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 1.00 | 28-31 |
| 450 Ramos Arizpe- Av México Teno | 27 / 27 | 0.00 | 0.99 | 25-27 |
| 026 Reforma - Versalles | 0 / 11 | 0.98 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.97 | 0.00 | 0-5 |
| 116 Londres-Roma | 18 / 19 | 0.00 | 0.92 | 13-19 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.90 | 24-26 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.86 | 29-33 |
| 260 Av. Juárez-Balderas | 16 / 19 | 0.00 | 0.80 | 14-19 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (31/31) a 114 (0/22)
2. Llevar **18 bicis** de 270 (26/26) a 031 (3/30)
3. Llevar **8 bicis** de 263 (26/26) a 026 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1715 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.206 | 0.086 |
| Persistencia 0/1 | 0.206 | 0.086 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
