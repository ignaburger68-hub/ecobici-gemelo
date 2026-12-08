# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 08:53 (hora de Ciudad de México).

## Último pronóstico: 08/12 08:53 a 09:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 1.00 | 12-14 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 1.00 | 13-15 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 1.00 | 15-18 |
| 117 Londres-Nápoles | 26 / 31 | 0.00 | 0.99 | 27-31 |
| 020 Reforma- Río Támesis | 22 / 22 | 0.00 | 0.98 | 18-22 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.97 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 0 / 28 | 0.96 | 0.00 | 1-11 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.96 | 0.01 | 0-8 |
| 115 Roma-Dinamarca | 23 / 27 | 0.00 | 0.95 | 25-27 |
| 031 Hamburgo - Insurgentes | 28 / 36 | 0.00 | 0.92 | 31-36 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (26/31) a 270 (0/31)
2. Llevar **12 bicis** de 113 (12/14) a 256 (1/20)
3. Llevar **18 bicis** de 115 (23/27) a 555 (0/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1522 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.214 | 0.093 |
| Persistencia | 0.215 | 0.079 |
| Persistencia 0/1 | 0.215 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
