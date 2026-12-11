# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 21:23 (hora de Ciudad de México).

## Último pronóstico: 10/12 21:23 a 22:23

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
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 25-28 |
| 118 Liverpool-Dinamarca | 0 / 18 | 1.00 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.99 | 14-19 |
| 048 Independencia - Azueta | 8 / 8 | 0.00 | 0.99 | 4-8 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 0.98 | 26-31 |
| 010 Reforma - Ramírez | 1 / 23 | 0.92 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 1 / 11 | 0.83 | 0.00 | 0-2 |
| 031 Hamburgo - Insurgentes | 3 / 30 | 0.77 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.71 | 23-26 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (31/31) a 010 (1/23)
2. Llevar **14 bicis** de 450 (28/28) a 118 (0/18)
3. Llevar **13 bicis** de 260 (19/19) a 031 (3/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1718 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
