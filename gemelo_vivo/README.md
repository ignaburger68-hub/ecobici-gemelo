# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 17:46 (hora de Ciudad de México).

## Último pronóstico: 25/12 17:46 a 18:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.0 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 2 / 29 | 0.76 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.75 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 1 / 14 | 0.72 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.70 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 27 / 31 | 0.00 | 0.65 | 27-31 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.50 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 3 / 25 | 0.33 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 2 / 9 | 0.32 | 0.03 | 1-6 |
| 113 General Prim-Versalles | 4 / 14 | 0.29 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 4 / 17 | 0.27 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 270 (27/31) a 117 (2/29)
2. Llevar **7 bicis** de 260 (12/20) a 041 (1/30)
3. Llevar **8 bicis** de 555 (16/34) a 020 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2759 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.172 | 0.092 |
| Persistencia 0/1 | 0.172 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
