# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 22:19 (hora de Ciudad de México).

## Último pronóstico: 29/12 22:19 a 23:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.75 | 9-15 |
| 450 Ramos Arizpe- Av México Teno | 27 / 30 | 0.00 | 0.59 | 26-30 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.48 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 29 / 32 | 0.00 | 0.26 | 26-31 |
| 010 Reforma - Ramírez | 5 / 26 | 0.12 | 0.00 | 1-6 |
| 085 Rosas Moreno - Sullivan | 7 / 13 | 0.00 | 0.04 | 5-11 |
| 026 Reforma - Versalles | 8 / 15 | 0.01 | 0.00 | 4-9 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (14/15) a 270 (0/31)
2. Llevar **11 bicis** de 450 (27/30) a 114 (0/23)
3. Llevar **5 bicis** de 029 (29/32) a 048 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3063 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
