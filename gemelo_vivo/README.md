# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 00:32 (hora de Ciudad de México).

## Último pronóstico: 29/11 22:53 a 23:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.7 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 12-14 |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.99 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.58 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 16 / 17 | 0.00 | 0.54 | 14-17 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.53 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 24 | 0.50 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 2 / 17 | 0.17 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 3 / 28 | 0.15 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 19 / 22 | 0.00 | 0.15 | 18-22 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (14/14) a 256 (0/18)
2. Llevar **7 bicis** de 260 (16/17) a 115 (0/19)
3. Llevar **8 bicis** de 259 (19/22) a 270 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

941 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
