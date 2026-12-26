# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 16:27 (hora de Ciudad de México).

## Último pronóstico: 26/12 16:27 a 17:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 22 / 22 | 0.00 | 0.98 | 16-22 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.97 | 15-21 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.89 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.80 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 2 / 35 | 0.77 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 2 / 24 | 0.74 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 16 | 0.66 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 11 / 13 | 0.00 | 0.45 | 6-13 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.43 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 3 / 28 | 0.42 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (21/21) a 041 (1/31)
2. Llevar **13 bicis** de 020 (22/22) a 555 (2/35)
3. Llevar **12 bicis** de 098 (26/30) a 115 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2824 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
