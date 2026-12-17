# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 17:57 (hora de Ciudad de México).

## Último pronóstico: 17/12 17:57 a 18:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 15 km/h · día hábil

El clima multiplica los **retiros por 0.73** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 10-16 |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.99 | 17-19 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.97 | 9-20 |
| 555 Ribera de San Cosme - Insurg | 27 / 33 | 0.00 | 0.95 | 31-33 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.90 | 29-33 |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.19 | 0.90 | 1-9 |
| 008 Reforma - General Prim | 1 / 15 | 0.85 | 0.00 | 0-5 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.84 | 17-23 |
| 118 Liverpool-Dinamarca | 3 / 16 | 0.73 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (27/33) a 026 (0/15)
2. Llevar **16 bicis** de 260 (18/19) a 255 (1/32)
3. Llevar **10 bicis** de 086 (16/16) a 008 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2190 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.196 | 0.105 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
