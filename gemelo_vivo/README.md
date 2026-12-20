# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 10:54 (hora de Ciudad de México).

## Último pronóstico: 20/12 10:54 a 11:54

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
| 114 Lucerna-Abraham González | 0 / 19 | 0.99 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 0 / 30 | 0.98 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.86 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.85 | 0.00 | 0-11 |
| 113 General Prim-Versalles | 1 / 13 | 0.80 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.79 | 5-10 |
| 010 Reforma - Ramírez | 2 / 23 | 0.74 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 30 / 32 | 0.00 | 0.69 | 23-32 |
| 026 Reforma - Versalles | 3 / 14 | 0.61 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.59 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (30/32) a 041 (1/28)
2. Llevar **6 bicis** de 048 (9/10) a 020 (1/20)
3. Llevar **11 bicis** de 270 (24/30) a 010 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2375 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
