# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 11:08 (hora de Ciudad de México).

## Último pronóstico: 20/12 11:08 a 12:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 6-10 |
| 113 General Prim-Versalles | 0 / 13 | 0.99 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.97 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 0 / 31 | 0.97 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 0 / 31 | 0.97 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.87 | 0.00 | 0-8 |
| 010 Reforma - Ramírez | 1 / 23 | 0.85 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.82 | 26-33 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.66 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.62 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (31/33) a 010 (1/23)
2. Llevar **7 bicis** de 048 (10/10) a 020 (1/20)
3. Llevar **7 bicis** de 260 (13/18) a 555 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2376 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
