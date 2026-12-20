# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 11:22 (hora de Ciudad de México).

## Último pronóstico: 20/12 11:22 a 12:22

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
| 113 General Prim-Versalles | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.98 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 0 / 23 | 0.98 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 0 / 31 | 0.98 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 29 / 30 | 0.00 | 0.90 | 23-30 |
| 555 Ribera de San Cosme - Insurg | 1 / 31 | 0.81 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.80 | 5-10 |
| 026 Reforma - Versalles | 2 / 13 | 0.74 | 0.01 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 28 | 0.70 | 0.01 | 1-13 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 270 (29/30) a 010 (0/23)
2. Llevar **12 bicis** de 029 (28/32) a 020 (0/20)
3. Llevar **6 bicis** de 048 (9/10) a 003 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2377 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
