# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 06:21 (hora de Ciudad de México).

## Último pronóstico: 30/12 06:21 a 07:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 12 / 12 | 0.00 | 0.99 | 9-12 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.98 | 0.00 | 1-5 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.98 | 22-29 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.77 | 0.00 | 0-2 |
| 116 Londres-Roma | 1 / 22 | 0.66 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.57 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.32 | 14-20 |
| 086 Sullivan-Insurgentes | 7 / 15 | 0.21 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 4 / 10 | 0.16 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 16 / 20 | 0.00 | 0.10 | 14-19 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 085 (12/12) a 114 (1/23)
2. Llevar **7 bicis** de 450 (30/30) a 116 (1/22)
3. Llevar **7 bicis** de 260 (20/21) a 020 (1/21)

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
