# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 20:54 (hora de Ciudad de México).

## Último pronóstico: 10/12 20:54 a 21:54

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
| 270 De la República-Ponciano Arr | 25 / 25 | 0.00 | 1.00 | 20-25 |
| 026 Reforma - Versalles | 0 / 11 | 0.99 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 0.98 | 27-31 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.96 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.92 | 27-33 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.88 | 25-28 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.87 | 23-26 |
| 010 Reforma - Ramírez | 2 / 23 | 0.85 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 17 / 19 | 0.00 | 0.85 | 15-19 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (31/31) a 010 (2/23)
2. Llevar **16 bicis** de 270 (25/25) a 031 (3/30)
3. Llevar **8 bicis** de 263 (26/26) a 026 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1716 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.208 | 0.095 |
| Persistencia | 0.206 | 0.086 |
| Persistencia 0/1 | 0.206 | 0.086 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
