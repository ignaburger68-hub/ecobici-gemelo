# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 10:24 (hora de Ciudad de México).

## Último pronóstico: 11/12 10:24 a 11:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 22 / 22 | 0.00 | 1.00 | 19-22 |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.99 | 16-21 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 13-17 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.97 | 26-30 |
| 048 Independencia - Azueta | 8 / 8 | 0.12 | 0.97 | 1-7 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.95 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 19 / 20 | 0.00 | 0.93 | 15-20 |
| 115 Roma-Dinamarca | 25 / 26 | 0.00 | 0.78 | 20-26 |
| 026 Reforma - Versalles | 10 / 12 | 0.00 | 0.74 | 6-12 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 116 (22/22) a 041 (2/31)
2. Llevar **11 bicis** de 114 (21/21) a 260 (2/19)
3. Llevar **11 bicis** de 010 (19/20) a 020 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1743 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.206 | 0.096 |
| Persistencia | 0.204 | 0.087 |
| Persistencia 0/1 | 0.204 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
