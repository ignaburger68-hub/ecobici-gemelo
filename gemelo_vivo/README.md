# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 13:41 (hora de Ciudad de México).

## Último pronóstico: 10/12 13:41 a 14:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.7 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 9 | 1.00 | 0.01 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 1.00 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 0.97 | 23-30 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.96 | 6-13 |
| 555 Ribera de San Cosme - Insurg | 1 / 31 | 0.95 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 0.89 | 24-33 |
| 112 Av. Morelos-Abraham González | 1 / 19 | 0.75 | 0.00 | 0-6 |
| 116 Londres-Roma | 18 / 20 | 0.00 | 0.64 | 14-20 |
| 010 Reforma - Ramírez | 2 / 24 | 0.64 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 026 (14/14) a 041 (0/31)
2. Llevar **17 bicis** de 117 (30/30) a 555 (1/31)
3. Llevar **6 bicis** de 113 (13/13) a 048 (0/9)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1686 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.210 | 0.095 |
| Persistencia | 0.207 | 0.084 |
| Persistencia 0/1 | 0.207 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
