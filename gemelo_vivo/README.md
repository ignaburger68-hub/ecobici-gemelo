# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 15:55 (hora de Ciudad de México).

## Último pronóstico: 11/12 15:54 a 16:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.0 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 25-30 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.97 | 12-21 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.79 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.78 | 6-14 |
| 008 Reforma - General Prim | 1 / 14 | 0.78 | 0.01 | 0-7 |
| 048 Independencia - Azueta | 7 / 8 | 0.20 | 0.69 | 1-8 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.62 | 0.00 | 1-12 |
| 256 Gómez Farías-Sadi Carnot | 2 / 21 | 0.60 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 18 / 23 | 0.00 | 0.50 | 16-23 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (21/21) a 012 (0/15)
2. Llevar **8 bicis** de 098 (30/30) a 085 (1/15)
3. Llevar **6 bicis** de 113 (12/14) a 256 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1766 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.204 | 0.096 |
| Persistencia | 0.202 | 0.087 |
| Persistencia 0/1 | 0.202 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
