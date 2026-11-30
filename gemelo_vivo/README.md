# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 13:05 (hora de Ciudad de México).

## Último pronóstico: 30/11 13:05 a 14:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 0 / 30 | 0.99 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.98 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.94 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.83 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 2 / 35 | 0.82 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.80 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 2 / 26 | 0.79 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 11 | 0.77 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.75 | 9-15 |
| 255 José Rosas Moreno-Guillermo  | 2 / 31 | 0.74 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (14/15) a 029 (0/30)
2. Llevar **12 bicis** de 114 (19/22) a 041 (3/31)
3. Llevar **17 bicis** de 107-108 (50/57) a 270 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

967 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
