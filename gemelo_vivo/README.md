# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 09:41 (hora de Ciudad de México).

## Último pronóstico: 30/12 09:41 a 10:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 085 Rosas Moreno - Sullivan | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 260 Av. Juárez-Balderas | 0 / 21 | 0.98 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.75 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.70 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.69 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.68 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 1 / 15 | 0.62 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 3 / 28 | 0.53 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 15 / 18 | 0.00 | 0.35 | 12-18 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (15/15) a 260 (0/21)
2. Llevar **7 bicis** de 085 (13/13) a 256 (1/23)
3. Llevar **8 bicis** de 118 (15/18) a 020 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3081 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
