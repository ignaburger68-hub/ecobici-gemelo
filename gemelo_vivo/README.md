# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 11:40 (hora de Ciudad de México).

## Último pronóstico: 30/11 11:40 a 12:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.76** y las **devoluciones por 0.82** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 0 / 35 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 17 | 0.93 | 0.00 | 1-8 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.87 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 14 | 0.86 | 0.00 | 0-3 |
| 107-108 Tolsa-Balderas | 56 / 58 | 0.00 | 0.86 | 50-58 |
| 118 Liverpool-Dinamarca | 15 / 16 | 0.00 | 0.82 | 10-16 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.71 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.67 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 107-108 (56/58) a 555 (0/35)
2. Llevar **9 bicis** de 118 (15/16) a 041 (0/31)
3. Llevar **7 bicis** de 113 (13/15) a 012 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

961 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
