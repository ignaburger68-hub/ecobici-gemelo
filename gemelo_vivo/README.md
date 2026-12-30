# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 09:27 (hora de Ciudad de México).

## Último pronóstico: 30/12 09:27 a 10:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 12-15 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.98 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 1 / 21 | 0.77 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.68 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 2 / 15 | 0.56 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.53 | 9-14 |
| 119 Turín-Abraham González | 3 / 28 | 0.47 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.45 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 5 / 11 | 0.03 | 0.21 | 3-11 |
| 112 Av. Morelos-Abraham González | 5 / 23 | 0.14 | 0.00 | 2-10 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (15/15) a 086 (0/17)
2. Llevar **6 bicis** de 085 (12/14) a 260 (1/21)
3. Llevar **6 bicis** de 118 (13/18) a 020 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3080 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.176 | 0.107 |
| Persistencia | 0.165 | 0.090 |
| Persistencia 0/1 | 0.165 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
