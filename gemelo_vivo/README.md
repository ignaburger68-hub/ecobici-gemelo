# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 10:53 (hora de Ciudad de México).

## Último pronóstico: 30/12 10:52 a 11:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.99 | 14-18 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.98 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 13 / 13 | 0.00 | 0.98 | 9-13 |
| 048 Independencia - Azueta | 1 / 10 | 0.76 | 0.01 | 0-6 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.70 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.68 | 10-15 |
| 026 Reforma - Versalles | 1 / 15 | 0.64 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 31 / 35 | 0.00 | 0.55 | 30-35 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.36 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.32 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 118 (18/18) a 020 (0/19)
2. Llevar **4 bicis** de 085 (13/13) a 048 (1/10)
3. Llevar **9 bicis** de 031 (31/35) a 086 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3086 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.176 | 0.107 |
| Persistencia | 0.165 | 0.089 |
| Persistencia 0/1 | 0.165 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
