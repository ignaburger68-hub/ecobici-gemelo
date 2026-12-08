# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 22:14 (hora de Ciudad de México).

## Último pronóstico: 07/12 22:14 a 23:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 031 Hamburgo - Insurgentes | 0 / 35 | 1.00 | 0.00 | 0-1 |
| 012 Río Lerma - Villalongín | 0 / 15 | 1.00 | 0.00 | 0-1 |
| 020 Reforma- Río Támesis | 0 / 18 | 1.00 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 26-30 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.95 | 25-33 |
| 010 Reforma - Ramírez | 1 / 25 | 0.93 | 0.00 | 0-1 |
| 113 General Prim-Versalles | 1 / 15 | 0.87 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 2 / 14 | 0.77 | 0.00 | 0-2 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (33/33) a 031 (0/35)
2. Llevar **20 bicis** de 098 (30/30) a 117 (0/29)
3. Llevar **15 bicis** de 255 (30/33) a 010 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1506 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.215 | 0.094 |
| Persistencia | 0.217 | 0.079 |
| Persistencia 0/1 | 0.217 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
