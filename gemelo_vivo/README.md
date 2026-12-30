# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 11:07 (hora de Ciudad de México).

## Último pronóstico: 30/12 11:07 a 12:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.98 | 15-18 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.98 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 13 / 13 | 0.00 | 0.98 | 10-13 |
| 048 Independencia - Azueta | 0 / 11 | 0.97 | 0.01 | 0-5 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.75 | 11-15 |
| 026 Reforma - Versalles | 1 / 14 | 0.57 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 30 / 34 | 0.00 | 0.56 | 29-34 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.49 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 27 / 30 | 0.00 | 0.36 | 25-30 |
| 114 Lucerna-Abraham González | 20 / 23 | 0.00 | 0.35 | 18-23 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 118 (18/18) a 048 (0/11)
2. Llevar **9 bicis** de 031 (30/34) a 086 (0/17)
3. Llevar **6 bicis** de 085 (13/13) a 026 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3087 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.165 | 0.089 |
| Persistencia 0/1 | 0.165 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
