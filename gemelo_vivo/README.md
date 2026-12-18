# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 10:21 (hora de Ciudad de México).

## Último pronóstico: 18/12 10:21 a 11:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.5 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 1.00 | 19-22 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 1.00 | 10-13 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 11 | 0.01 | 0.80 | 5-11 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.78 | 26-30 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.72 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.70 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.62 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.42 | 0.00 | 0-7 |
| 116 Londres-Roma | 16 / 23 | 0.00 | 0.35 | 16-23 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 114 (22/22) a 086 (0/16)
2. Llevar **9 bicis** de 113 (13/13) a 041 (2/31)
3. Llevar **8 bicis** de 098 (29/30) a 020 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2230 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.193 | 0.106 |
| Persistencia | 0.191 | 0.096 |
| Persistencia 0/1 | 0.191 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
