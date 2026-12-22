# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 08:08 (hora de Ciudad de México).

## Último pronóstico: 22/12 08:08 a 09:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 1 / 21 | 0.91 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 9 / 15 | 0.00 | 0.81 | 12-15 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.76 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.69 | 0.00 | 0-9 |
| 116 Londres-Roma | 18 / 23 | 0.00 | 0.64 | 18-23 |
| 026 Reforma - Versalles | 11 / 15 | 0.00 | 0.58 | 10-15 |
| 256 Gómez Farías-Sadi Carnot | 6 / 22 | 0.56 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 5 / 13 | 0.38 | 0.01 | 0-7 |
| 118 Liverpool-Dinamarca | 11 / 19 | 0.00 | 0.32 | 11-19 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.30 | 0.01 | 4-16 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (9/15) a 260 (1/21)
2. Llevar **11 bicis** de 116 (18/23) a 020 (2/22)
3. Llevar **7 bicis** de 026 (11/15) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2505 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.189 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
