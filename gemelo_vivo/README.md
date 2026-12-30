# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 22:34 (hora de Ciudad de México).

## Último pronóstico: 29/12 22:34 a 23:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.7 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.81 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.71 | 27-30 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.61 | 9-15 |
| 029 Reforma - Bucareli | 30 / 32 | 0.00 | 0.41 | 27-32 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.41 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.30 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 5 / 26 | 0.07 | 0.00 | 1-6 |
| 003 Reforma - Insurgentes | 25 / 30 | 0.00 | 0.03 | 22-28 |
| 085 Rosas Moreno - Sullivan | 7 / 13 | 0.00 | 0.02 | 6-10 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 450 (29/30) a 270 (1/31)
2. Llevar **5 bicis** de 086 (14/15) a 048 (0/10)
3. Llevar **7 bicis** de 029 (30/32) a 114 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3064 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.176 | 0.107 |
| Persistencia | 0.166 | 0.090 |
| Persistencia 0/1 | 0.166 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
