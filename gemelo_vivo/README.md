# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 15:40 (hora de Ciudad de México).

## Último pronóstico: 11/12 15:40 a 16:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.0 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.94 | 11-21 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.88 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.87 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.80 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.76 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 1 / 8 | 0.74 | 0.09 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.64 | 24-30 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.51 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 5 / 12 | 0.47 | 0.08 | 1-10 |
| 113 General Prim-Versalles | 11 / 14 | 0.02 | 0.45 | 6-14 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (21/21) a 041 (1/28)
2. Llevar **8 bicis** de 098 (28/30) a 012 (2/15)
3. Llevar **8 bicis** de 112 (17/23) a 085 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1765 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
