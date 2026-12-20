# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 22:05 (hora de Ciudad de México).

## Último pronóstico: 19/12 22:05 a 23:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.97 | 13-18 |
| 026 Reforma - Versalles | 0 / 15 | 0.97 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.92 | 0.01 | 0-8 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.78 | 14-19 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.67 | 6-10 |
| 031 Hamburgo - Insurgentes | 2 / 36 | 0.51 | 0.00 | 0-8 |
| 107-108 Tolsa-Balderas | 3 / 58 | 0.34 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.33 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 27 / 31 | 0.00 | 0.31 | 23-31 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 008 (15/15) a 026 (0/15)
2. Llevar **5 bicis** de 118 (18/18) a 086 (0/15)
3. Llevar **9 bicis** de 260 (18/19) a 031 (2/36)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2351 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
