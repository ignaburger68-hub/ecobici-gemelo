# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 08:44 (hora de Ciudad de México).

## Último pronóstico: 11/12 08:44 a 09:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 1.00 | 14-15 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.99 | 10-15 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.93 | 24-30 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.87 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.75 | 0.03 | 1-10 |
| 048 Independencia - Azueta | 2 / 11 | 0.69 | 0.01 | 1-7 |
| 116 Londres-Roma | 17 / 21 | 0.00 | 0.64 | 15-21 |
| 256 Gómez Farías-Sadi Carnot | 5 / 22 | 0.55 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 11 / 16 | 0.00 | 0.54 | 10-16 |
| 260 Av. Juárez-Balderas | 3 / 21 | 0.52 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 113 (14/15) a 086 (2/15)
2. Llevar **10 bicis** de 026 (15/15) a 256 (5/22)
3. Llevar **10 bicis** de 116 (17/21) a 041 (5/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1736 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.207 | 0.096 |
| Persistencia | 0.205 | 0.087 |
| Persistencia 0/1 | 0.205 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
