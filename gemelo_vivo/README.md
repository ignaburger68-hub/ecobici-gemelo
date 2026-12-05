# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 18:11 (hora de Ciudad de México).

## Último pronóstico: 04/12 18:10 a 19:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.99 | 19-20 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 22 / 22 | 0.00 | 0.98 | 17-22 |
| 116 Londres-Roma | 16 / 16 | 0.01 | 0.92 | 8-16 |
| 048 Independencia - Azueta | 7 / 9 | 0.01 | 0.86 | 5-9 |
| 113 General Prim-Versalles | 3 / 13 | 0.85 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 24 | 0.77 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 29 / 32 | 0.00 | 0.77 | 28-32 |
| 012 Río Lerma - Villalongín | 4 / 13 | 0.73 | 0.01 | 0-5 |
| 115 Roma-Dinamarca | 6 / 24 | 0.61 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (19/20) a 115 (6/24)
2. Llevar **10 bicis** de 107-108 (22/22) a 085 (0/13)
3. Llevar **14 bicis** de 029 (29/32) a 010 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1273 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.095 |
| Persistencia | 0.221 | 0.079 |
| Persistencia 0/1 | 0.221 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
