# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 17:43 (hora de Ciudad de México).

## Último pronóstico: 08/12 17:43 a 18:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.99 | 15-20 |
| 116 Londres-Roma | 19 / 19 | 0.01 | 0.98 | 10-18 |
| 086 Sullivan-Insurgentes | 13 / 13 | 0.07 | 0.97 | 2-12 |
| 010 Reforma - Ramírez | 1 / 22 | 0.88 | 0.00 | 0-8 |
| 029 Reforma - Bucareli | 31 / 34 | 0.00 | 0.86 | 25-34 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.66 | 0.00 | 0-10 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.65 | 0.01 | 0-7 |
| 026 Reforma - Versalles | 3 / 11 | 0.54 | 0.16 | 1-10 |
| 113 General Prim-Versalles | 12 / 13 | 0.14 | 0.54 | 1-11 |
| 012 Río Lerma - Villalongín | 6 / 12 | 0.50 | 0.06 | 0-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (19/20) a 010 (1/22)
2. Llevar **14 bicis** de 029 (31/34) a 270 (2/31)
3. Llevar **10 bicis** de 116 (19/19) a 031 (14/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1559 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.095 |
| Persistencia | 0.213 | 0.082 |
| Persistencia 0/1 | 0.213 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
