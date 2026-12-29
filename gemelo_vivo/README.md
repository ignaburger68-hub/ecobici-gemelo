# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 08:14 (hora de Ciudad de México).

## Último pronóstico: 29/12 08:14 a 09:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.99 | 0.00 | 0-1 |
| 116 Londres-Roma | 0 / 23 | 0.97 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.96 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 1 / 20 | 0.93 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.85 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 4 / 21 | 0.66 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 5 / 30 | 0.63 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 11 / 12 | 0.03 | 0.43 | 3-11 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.42 | 25-30 |
| 114 Lucerna-Abraham González | 2 / 19 | 0.34 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 098 (29/30) a 450 (1/30)
2. Llevar **9 bicis** de 107-108 (37/55) a 012 (1/12)
3. Llevar **10 bicis** de 003 (21/30) a 086 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3004 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
