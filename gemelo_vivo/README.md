# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 10:38 (hora de Ciudad de México).

## Último pronóstico: 30/12 10:38 a 11:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.98 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.98 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.83 | 14-18 |
| 048 Independencia - Azueta | 1 / 11 | 0.72 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 15 | 0.64 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 2 / 21 | 0.54 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 30 / 35 | 0.00 | 0.44 | 29-35 |
| 119 Turín-Abraham González | 2 / 28 | 0.44 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.41 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 118 (17/18) a 086 (0/17)
2. Llevar **6 bicis** de 085 (13/13) a 020 (0/19)
3. Llevar **5 bicis** de 031 (30/35) a 048 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3085 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.176 | 0.107 |
| Persistencia | 0.165 | 0.089 |
| Persistencia 0/1 | 0.165 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
