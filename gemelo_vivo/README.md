# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 08:59 (hora de Ciudad de México).

## Último pronóstico: 11/12 08:59 a 09:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 13-15 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.99 | 18-21 |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 0.99 | 8-13 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.93 | 22-30 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.81 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 17 | 0.80 | 0.01 | 1-10 |
| 031 Hamburgo - Insurgentes | 26 / 35 | 0.00 | 0.78 | 27-35 |
| 048 Independencia - Azueta | 1 / 10 | 0.68 | 0.08 | 1-8 |
| 008 Reforma - General Prim | 12 / 17 | 0.00 | 0.63 | 11-17 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.62 | 25-30 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 113 (15/15) a 041 (4/30)
2. Llevar **10 bicis** de 116 (21/21) a 086 (2/14)
3. Llevar **10 bicis** de 031 (26/35) a 020 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1737 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
