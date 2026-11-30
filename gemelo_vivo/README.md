# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 11:54 (hora de Ciudad de México).

## Último pronóstico: 30/11 11:54 a 12:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 9-15 |
| 555 Ribera de San Cosme - Insurg | 2 / 35 | 0.94 | 0.00 | 0-2 |
| 029 Reforma - Bucareli | 1 / 31 | 0.93 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 14 | 0.92 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 17 | 0.92 | 0.00 | 1-6 |
| 048 Independencia - Azueta | 1 / 11 | 0.88 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.81 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.78 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (15/15) a 555 (2/35)
2. Llevar **8 bicis** de 118 (14/16) a 041 (0/31)
3. Llevar **11 bicis** de 114 (20/23) a 029 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

962 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
