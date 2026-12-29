# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 10:22 (hora de Ciudad de México).

## Último pronóstico: 29/12 10:22 a 11:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.74** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 2 / 21 | 0.56 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 12 | 0.54 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.53 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.48 | 25-30 |
| 048 Independencia - Azueta | 3 / 10 | 0.38 | 0.02 | 0-6 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.32 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 4 / 26 | 0.25 | 0.00 | 0-8 |
| 450 Ramos Arizpe- Av México Teno | 3 / 31 | 0.24 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 5 / 32 | 0.24 | 0.00 | 1-8 |
| 031 Hamburgo - Insurgentes | 32 / 37 | 0.00 | 0.20 | 29-36 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 098 (28/30) a 260 (2/21)
2. Llevar **5 bicis** de 031 (32/37) a 012 (2/12)
3. Llevar **7 bicis** de 117 (23/29) a 020 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3013 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
