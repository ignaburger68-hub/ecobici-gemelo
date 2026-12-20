# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 17:05 (hora de Ciudad de México).

## Último pronóstico: 20/12 17:05 a 18:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.96 | 26-33 |
| 048 Independencia - Azueta | 8 / 9 | 0.02 | 0.76 | 4-9 |
| 026 Reforma - Versalles | 14 / 15 | 0.00 | 0.73 | 10-15 |
| 260 Av. Juárez-Balderas | 16 / 17 | 0.00 | 0.71 | 11-17 |
| 010 Reforma - Ramírez | 2 / 25 | 0.69 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.52 | 24-31 |
| 555 Ribera de San Cosme - Insurg | 4 / 32 | 0.39 | 0.00 | 0-9 |
| 012 Río Lerma - Villalongín | 3 / 11 | 0.36 | 0.01 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 4 / 22 | 0.34 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (33/33) a 010 (2/25)
2. Llevar **8 bicis** de 026 (14/15) a 555 (4/32)
3. Llevar **7 bicis** de 260 (16/17) a 256 (4/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2401 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
