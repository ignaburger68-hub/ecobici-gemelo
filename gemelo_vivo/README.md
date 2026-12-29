# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 06:35 (hora de Ciudad de México).

## Último pronóstico: 29/12 06:35 a 07:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 1.00 | 32-34 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.97 | 26-30 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.73 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.62 | 0.00 | 0-4 |
| 116 Londres-Roma | 1 / 23 | 0.62 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 9 | 0.01 | 0.40 | 4-9 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.37 | 9-14 |
| 115 Roma-Dinamarca | 2 / 23 | 0.20 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 27 | 0.19 | 0.00 | 1-9 |
| 086 Sullivan-Insurgentes | 8 / 17 | 0.13 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (34/34) a 118 (1/19)
2. Llevar **5 bicis** de 085 (12/14) a 114 (1/19)
3. Llevar **7 bicis** de 098 (30/30) a 116 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2998 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
