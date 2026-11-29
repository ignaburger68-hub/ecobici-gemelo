# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 06:28 (hora de Ciudad de México).

## Último pronóstico: 29/11 06:28 a 07:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.6 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 1.00 | 0.00 | 0-0 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 1.00 | 30-31 |
| 020 Reforma- Río Támesis | 0 / 23 | 1.00 | 0.00 | 0-0 |
| 012 Río Lerma - Villalongín | 0 / 10 | 1.00 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.47 | 9-11 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.45 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.45 | 18-21 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.41 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 23 / 33 | 0.00 | 0.12 | 23-32 |
| 119 Turín-Abraham González | 26 / 29 | 0.00 | 0.09 | 24-28 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 270 (31/31) a 041 (1/30)
2. Llevar **6 bicis** de 260 (20/21) a 085 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

869 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
