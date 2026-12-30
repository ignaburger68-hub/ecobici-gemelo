# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 21:51 (hora de Ciudad de México).

## Último pronóstico: 29/12 21:51 a 22:51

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
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.69 | 10-15 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.61 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.61 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 3 / 26 | 0.35 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 27 / 33 | 0.00 | 0.25 | 26-33 |
| 260 Av. Juárez-Balderas | 16 / 21 | 0.00 | 0.20 | 13-21 |
| 450 Ramos Arizpe- Av México Teno | 21 / 30 | 0.00 | 0.13 | 21-29 |
| 012 Río Lerma - Villalongín | 4 / 14 | 0.08 | 0.00 | 1-6 |
| 031 Hamburgo - Insurgentes | 31 / 36 | 0.00 | 0.05 | 25-33 |
| 048 Independencia - Azueta | 5 / 11 | 0.01 | 0.05 | 3-9 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (13/15) a 270 (2/31)
2. Llevar **10 bicis** de 029 (27/33) a 114 (1/23)
3. Llevar **6 bicis** de 260 (16/21) a 010 (3/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3061 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
