# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 21:22 (hora de Ciudad de México).

## Último pronóstico: 19/12 21:22 a 22:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 0 / 30 | 0.96 | 0.00 | 0-8 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.74 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.65 | 0.00 | 1-11 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.43 | 0.00 | 1-9 |
| 031 Hamburgo - Insurgentes | 4 / 37 | 0.28 | 0.00 | 1-11 |
| 026 Reforma - Versalles | 11 / 15 | 0.00 | 0.27 | 7-15 |
| 048 Independencia - Azueta | 3 / 11 | 0.24 | 0.02 | 1-8 |
| 115 Roma-Dinamarca | 5 / 25 | 0.16 | 0.00 | 1-9 |
| 260 Av. Juárez-Balderas | 15 / 21 | 0.00 | 0.15 | 11-20 |
| 113 General Prim-Versalles | 3 / 15 | 0.14 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 026 (11/15) a 003 (0/30)
2. Llevar **8 bicis** de 260 (15/21) a 041 (2/29)
3. Llevar **10 bicis** de 119 (24/29) a 256 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2348 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
