# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 21:08 (hora de Ciudad de México).

## Último pronóstico: 10/12 21:08 a 22:08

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
| 026 Reforma - Versalles | 0 / 11 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.99 | 16-19 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 28-33 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.98 | 0.00 | 0-4 |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.97 | 13-19 |
| 555 Ribera de San Cosme - Insurg | 29 / 31 | 0.00 | 0.96 | 28-31 |
| 010 Reforma - Ramírez | 1 / 23 | 0.95 | 0.00 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 25 / 26 | 0.00 | 0.94 | 24-26 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.90 | 25-28 |
| 048 Independencia - Azueta | 7 / 8 | 0.00 | 0.85 | 5-8 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (29/31) a 010 (1/23)
2. Llevar **17 bicis** de 029 (33/33) a 031 (3/30)
3. Llevar **8 bicis** de 260 (19/19) a 026 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1717 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
