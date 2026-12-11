# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 20:11 (hora de Ciudad de México).

## Último pronóstico: 10/12 20:11 a 21:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.1 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 16-19 |
| 113 General Prim-Versalles | 0 / 12 | 0.98 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 0 / 11 | 0.98 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 25 / 26 | 0.00 | 0.94 | 23-26 |
| 048 Independencia - Azueta | 7 / 8 | 0.00 | 0.90 | 5-8 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.88 | 24-28 |
| 555 Ribera de San Cosme - Insurg | 29 / 31 | 0.00 | 0.88 | 25-31 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.84 | 23-26 |
| 256 Gómez Farías-Sadi Carnot | 17 / 18 | 0.00 | 0.83 | 12-18 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.81 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (19/19) a 026 (0/11)
2. Llevar **13 bicis** de 270 (25/26) a 118 (1/18)
3. Llevar **9 bicis** de 555 (29/31) a 113 (0/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1713 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
