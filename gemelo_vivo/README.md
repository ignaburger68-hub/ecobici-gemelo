# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 19:16 (hora de Ciudad de México).

## Último pronóstico: 30/11 19:16 a 20:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.5 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.78** y las **devoluciones por 0.83** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 1.00 | 28-34 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 17-20 |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.99 | 5-10 |
| 008 Reforma - General Prim | 0 / 14 | 0.95 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 0 / 29 | 0.93 | 0.00 | 0-9 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.92 | 0.01 | 0-7 |
| 115 Roma-Dinamarca | 1 / 22 | 0.80 | 0.00 | 0-9 |
| 113 General Prim-Versalles | 1 / 13 | 0.75 | 0.01 | 0-6 |
| 026 Reforma - Versalles | 10 / 11 | 0.01 | 0.75 | 6-11 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.75 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (34/34) a 117 (0/29)
2. Llevar **13 bicis** de 260 (20/20) a 114 (2/21)
3. Llevar **7 bicis** de 048 (10/10) a 115 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

993 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.111 | 0.035 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.239 | 0.058 |
| Persistencia 0/1 | 0.239 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
