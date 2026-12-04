# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 17:42 (hora de Ciudad de México).

## Último pronóstico: 04/12 17:42 a 18:42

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
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 26-33 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 0.99 | 6-9 |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 0.95 | 16-20 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.94 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 14 / 14 | 0.10 | 0.93 | 2-13 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.91 | 0.00 | 1-10 |
| 031 Hamburgo - Insurgentes | 29 / 29 | 0.03 | 0.89 | 7-24 |
| 012 Río Lerma - Villalongín | 3 / 13 | 0.87 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 12 | 0.86 | 0.03 | 0-7 |
| 113 General Prim-Versalles | 4 / 14 | 0.80 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (33/33) a 115 (8/25)
2. Llevar **11 bicis** de 260 (17/20) a 085 (1/13)
3. Llevar **7 bicis** de 048 (9/9) a 012 (3/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1271 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.220 | 0.095 |
| Persistencia | 0.221 | 0.079 |
| Persistencia 0/1 | 0.221 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
