# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 21:30 (hora de Ciudad de México).

## Último pronóstico: 22/12 21:30 a 22:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 1.00 | 8-11 |
| 026 Reforma - Versalles | 0 / 14 | 0.98 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.86 | 16-21 |
| 115 Roma-Dinamarca | 2 / 23 | 0.78 | 0.00 | 0-2 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.74 | 14-20 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.73 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.70 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.69 | 11-17 |
| 010 Reforma - Ramírez | 3 / 24 | 0.47 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 30 / 34 | 0.00 | 0.24 | 28-34 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 048 (11/11) a 115 (2/23)
2. Llevar **9 bicis** de 260 (20/21) a 026 (0/14)
3. Llevar **8 bicis** de 086 (15/17) a 118 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2561 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.187 | 0.108 |
| Persistencia | 0.183 | 0.096 |
| Persistencia 0/1 | 0.183 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
