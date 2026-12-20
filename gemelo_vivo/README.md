# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 09:28 (hora de Ciudad de México).

## Último pronóstico: 20/12 09:28 a 10:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.5 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 0 / 31 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.95 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 24 | 0.87 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.87 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 1 / 33 | 0.86 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.79 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.73 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 3 / 25 | 0.58 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 3 / 13 | 0.48 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 4 / 13 | 0.46 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 107-108 (32/58) a 020 (1/20)
2. Llevar **15 bicis** de 255 (25/34) a 041 (2/29)
3. Llevar **12 bicis** de 263 (18/28) a 555 (1/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2369 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
