# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 17:18 (hora de Ciudad de México).

## Último pronóstico: 10/12 17:18 a 18:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 14 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.77** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 12 | 0.98 | 0.01 | 0-7 |
| 008 Reforma - General Prim | 1 / 13 | 0.91 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.88 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 30 / 33 | 0.00 | 0.84 | 26-33 |
| 115 Roma-Dinamarca | 4 / 21 | 0.84 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 9 / 11 | 0.06 | 0.78 | 3-11 |
| 048 Independencia - Azueta | 7 / 9 | 0.03 | 0.66 | 3-9 |
| 003 Reforma - Insurgentes | 25 / 28 | 0.00 | 0.63 | 20-28 |
| 010 Reforma - Ramírez | 5 / 22 | 0.48 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 6 / 14 | 0.46 | 0.02 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (30/33) a 115 (4/21)
2. Llevar **6 bicis** de 086 (9/11) a 026 (0/12)
3. Llevar **9 bicis** de 003 (25/28) a 008 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1701 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.207 | 0.085 |
| Persistencia 0/1 | 0.207 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
