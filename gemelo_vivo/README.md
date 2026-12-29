# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 09:40 (hora de Ciudad de México).

## Último pronóstico: 29/12 09:39 a 10:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.77** y las **devoluciones por 0.81** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 26-30 |
| 012 Río Lerma - Villalongín | 2 / 12 | 0.53 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.52 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.51 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 4 / 21 | 0.24 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 4 / 17 | 0.22 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 31 / 36 | 0.00 | 0.19 | 27-35 |
| 010 Reforma - Ramírez | 4 / 26 | 0.16 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 098 (30/30) a 256 (0/23)
2. Llevar **9 bicis** de 031 (31/36) a 086 (0/17)
3. Llevar **5 bicis** de 117 (23/30) a 012 (2/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3010 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.178 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
