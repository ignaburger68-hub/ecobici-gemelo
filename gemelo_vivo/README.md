# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 19:02 (hora de Ciudad de México).

## Último pronóstico: 30/11 19:02 a 20:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.5 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 0 / 13 | 1.00 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 32 / 34 | 0.00 | 0.99 | 29-34 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.98 | 16-20 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.98 | 0.05 | 1-10 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.95 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.92 | 5-10 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.81 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.72 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 10 / 11 | 0.04 | 0.69 | 5-11 |
| 117 Londres-Nápoles | 2 / 28 | 0.65 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (32/34) a 113 (0/13)
2. Llevar **9 bicis** de 260 (19/20) a 086 (0/13)
3. Llevar **7 bicis** de 048 (9/10) a 118 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

992 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
