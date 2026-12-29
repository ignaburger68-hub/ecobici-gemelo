# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 08:43 (hora de Ciudad de México).

## Último pronóstico: 29/12 08:43 a 09:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.98 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 27-30 |
| 116 Londres-Roma | 0 / 23 | 0.97 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.96 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.83 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.46 | 0.01 | 1-10 |
| 270 De la República-Ponciano Arr | 5 / 31 | 0.43 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 3 / 21 | 0.42 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.41 | 8-14 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 098 (30/30) a 086 (0/17)
2. Llevar **7 bicis** de 026 (11/15) a 450 (1/31)
3. Llevar **6 bicis** de 085 (12/14) a 256 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3006 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.178 | 0.107 |
| Persistencia | 0.168 | 0.091 |
| Persistencia 0/1 | 0.168 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
