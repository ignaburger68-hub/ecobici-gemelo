# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 07:46 (hora de Ciudad de México).

## Último pronóstico: 30/12 07:46 a 08:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.77 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 12 / 13 | 0.01 | 0.72 | 7-13 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.69 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 10 | 0.65 | 0.00 | 0-5 |
| 116 Londres-Roma | 1 / 22 | 0.52 | 0.00 | 1-9 |
| 555 Ribera de San Cosme - Insurg | 31 / 34 | 0.00 | 0.49 | 24-33 |
| 113 General Prim-Versalles | 10 / 15 | 0.00 | 0.48 | 9-15 |
| 026 Reforma - Versalles | 9 / 14 | 0.00 | 0.40 | 9-14 |
| 119 Turín-Abraham González | 4 / 26 | 0.37 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 555 (31/34) a 086 (2/15)
2. Llevar **7 bicis** de 113 (10/15) a 020 (1/21)
3. Llevar **5 bicis** de 085 (12/13) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3073 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
