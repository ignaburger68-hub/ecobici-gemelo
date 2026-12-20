# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 10:11 (hora de Ciudad de México).

## Último pronóstico: 20/12 10:11 a 11:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 0 / 32 | 0.99 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 31 | 0.99 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.91 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 28 | 0.88 | 0.00 | 0-8 |
| 113 General Prim-Versalles | 1 / 13 | 0.80 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.77 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 3 / 20 | 0.68 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 3 / 25 | 0.57 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 107-108 (29/58) a 041 (2/28)
2. Llevar **14 bicis** de 117 (21/31) a 555 (0/32)
3. Llevar **9 bicis** de 029 (25/32) a 256 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2372 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
