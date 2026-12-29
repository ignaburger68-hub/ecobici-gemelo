# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 09:25 (hora de Ciudad de México).

## Último pronóstico: 29/12 09:25 a 10:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.83** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 26-30 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.69 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.38 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 3 / 21 | 0.33 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 2 / 12 | 0.31 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 31 / 36 | 0.00 | 0.30 | 28-36 |
| 085 Rosas Moreno - Sullivan | 8 / 12 | 0.00 | 0.28 | 6-12 |
| 048 Independencia - Azueta | 3 / 10 | 0.10 | 0.20 | 2-10 |
| 008 Reforma - General Prim | 3 / 16 | 0.18 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 098 (30/30) a 086 (0/17)
2. Llevar **12 bicis** de 031 (31/36) a 256 (1/23)
3. Llevar **4 bicis** de 085 (8/12) a 260 (3/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3009 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
