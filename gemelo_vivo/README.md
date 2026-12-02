# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 14:05 (hora de Ciudad de México).

## Último pronóstico: 02/12 14:05 a 15:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.98 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 0 / 22 | 0.97 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.97 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 0 / 14 | 0.95 | 0.04 | 1-11 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.95 | 0.03 | 1-9 |
| 107-108 Tolsa-Balderas | 8 / 8 | 0.24 | 0.94 | 1-8 |
| 003 Reforma - Insurgentes | 1 / 27 | 0.90 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.83 | 10-14 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.81 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 2 / 18 | 0.80 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (12/14) a 041 (0/28)
2. Llevar **6 bicis** de 085 (10/13) a 010 (0/22)
3. Llevar **9 bicis** de 116 (16/21) a 256 (2/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1113 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.239 | 0.083 |
| Persistencia | 0.241 | 0.060 |
| Persistencia 0/1 | 0.241 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
