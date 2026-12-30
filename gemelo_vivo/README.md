# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 06:49 (hora de Ciudad de México).

## Último pronóstico: 30/12 06:49 a 07:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.0 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 12 / 12 | 0.00 | 0.99 | 7-12 |
| 116 Londres-Roma | 0 / 22 | 0.98 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.97 | 0.00 | 1-6 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.64 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 6 / 15 | 0.29 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 3 / 10 | 0.27 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.26 | 18-26 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.17 | 12-18 |
| 117 Londres-Nápoles | 3 / 31 | 0.07 | 0.00 | 2-8 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 085 (12/12) a 114 (0/23)
2. Llevar **7 bicis** de 450 (28/29) a 116 (0/22)
3. Llevar **6 bicis** de 260 (18/20) a 020 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3069 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
