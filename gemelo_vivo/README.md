# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 21:48 (hora de Ciudad de México).

## Último pronóstico: 09/12 21:48 a 22:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.4 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 23 | 0.98 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.98 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 31 / 32 | 0.00 | 0.97 | 29-32 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.70 | 6-10 |
| 026 Reforma - Versalles | 3 / 15 | 0.67 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 15 / 17 | 0.00 | 0.65 | 10-17 |
| 086 Sullivan-Insurgentes | 10 / 13 | 0.01 | 0.62 | 6-13 |
| 008 Reforma - General Prim | 1 / 16 | 0.55 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.55 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (31/32) a 115 (0/23)
2. Llevar **6 bicis** de 086 (10/13) a 020 (0/19)
3. Llevar **7 bicis** de 255 (27/30) a 012 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1648 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.211 | 0.083 |
| Persistencia 0/1 | 0.211 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
