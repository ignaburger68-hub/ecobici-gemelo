# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 10:10 (hora de Ciudad de México).

## Último pronóstico: 11/12 10:10 a 11:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 12-15 |
| 117 Londres-Nápoles | 31 / 31 | 0.00 | 1.00 | 28-31 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 1.00 | 18-22 |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 0.99 | 10-13 |
| 010 Reforma - Ramírez | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.98 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 26-30 |
| 086 Sullivan-Insurgentes | 0 / 12 | 0.97 | 0.01 | 0-6 |
| 031 Hamburgo - Insurgentes | 32 / 34 | 0.00 | 0.95 | 31-34 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.91 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (31/31) a 041 (0/30)
2. Llevar **15 bicis** de 114 (22/22) a 256 (1/21)
3. Llevar **20 bicis** de 031 (32/34) a 107-108 (7/59)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1742 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
