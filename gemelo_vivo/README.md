# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 15:56 (hora de Ciudad de México).

## Último pronóstico: 30/11 15:56 a 16:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 11 | 0.99 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 0 / 35 | 0.97 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 0 / 31 | 0.97 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.95 | 0.00 | 1-8 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.84 | 7-13 |
| 115 Roma-Dinamarca | 2 / 22 | 0.74 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.70 | 0.01 | 1-8 |
| 118 Liverpool-Dinamarca | 3 / 19 | 0.70 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 18 / 22 | 0.00 | 0.67 | 17-22 |
| 117 Londres-Nápoles | 5 / 29 | 0.67 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (18/22) a 555 (0/35)
2. Llevar **7 bicis** de 113 (11/13) a 026 (0/11)
3. Llevar **10 bicis** de 119 (17/25) a 115 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

979 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
