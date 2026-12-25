# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 18:01 (hora de Ciudad de México).

## Último pronóstico: 24/12 18:01 a 19:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 1 / 23 | 0.84 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.82 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 1 / 28 | 0.69 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 12 / 14 | 0.00 | 0.55 | 8-14 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.39 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.36 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 7 / 14 | 0.18 | 0.00 | 1-8 |
| 048 Independencia - Azueta | 5 / 10 | 0.03 | 0.18 | 3-10 |
| 270 De la República-Ponciano Arr | 22 / 32 | 0.00 | 0.17 | 22-32 |
| 117 Londres-Nápoles | 9 / 31 | 0.15 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 086 (12/14) a 116 (1/23)
2. Llevar **11 bicis** de 270 (22/32) a 020 (1/22)
3. Llevar **8 bicis** de 555 (16/34) a 098 (1/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2689 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.176 | 0.095 |
| Persistencia 0/1 | 0.176 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
