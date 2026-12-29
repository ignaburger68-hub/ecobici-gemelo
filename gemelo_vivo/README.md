# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 07:03 (hora de Ciudad de México).

## Último pronóstico: 29/12 07:03 a 08:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.83 | 29-33 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.81 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 12 / 13 | 0.00 | 0.62 | 7-13 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.59 | 0.00 | 0-3 |
| 116 Londres-Roma | 1 / 23 | 0.55 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 5 / 17 | 0.49 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.32 | 26-29 |
| 115 Roma-Dinamarca | 2 / 23 | 0.27 | 0.00 | 1-7 |
| 117 Londres-Nápoles | 2 / 31 | 0.25 | 0.00 | 1-8 |
| 048 Independencia - Azueta | 4 / 9 | 0.13 | 0.00 | 1-5 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 029 (32/33) a 118 (1/19)
2. Llevar **6 bicis** de 085 (12/13) a 086 (5/17)
3. Llevar **6 bicis** de 098 (29/30) a 116 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2999 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
