# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 16:29 (hora de Ciudad de México).

## Último pronóstico: 04/12 16:29 a 17:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 17 | 0.97 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.97 | 15-20 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.96 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 9 | 0.06 | 0.93 | 3-9 |
| 031 Hamburgo - Insurgentes | 30 / 30 | 0.00 | 0.91 | 15-28 |
| 113 General Prim-Versalles | 1 / 14 | 0.82 | 0.01 | 0-7 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.77 | 0.01 | 0-6 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.75 | 24-33 |
| 256 Gómez Farías-Sadi Carnot | 2 / 20 | 0.75 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 3 / 24 | 0.75 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (20/20) a 020 (0/17)
2. Llevar **14 bicis** de 029 (31/33) a 010 (3/24)
3. Llevar **12 bicis** de 031 (30/30) a 115 (5/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1266 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.044 |
| Sin resincronizar | 0.220 | 0.094 |
| Persistencia | 0.222 | 0.079 |
| Persistencia 0/1 | 0.222 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
