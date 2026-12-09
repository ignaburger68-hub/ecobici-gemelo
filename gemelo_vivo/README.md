# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 18:25 (hora de Ciudad de México).

## Último pronóstico: 08/12 18:25 a 19:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 15-19 |
| 029 Reforma - Bucareli | 32 / 34 | 0.00 | 0.97 | 31-34 |
| 117 Londres-Nápoles | 1 / 28 | 0.91 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.89 | 0.00 | 0-4 |
| 116 Londres-Roma | 18 / 19 | 0.00 | 0.86 | 10-18 |
| 010 Reforma - Ramírez | 1 / 22 | 0.85 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 3 / 30 | 0.81 | 0.00 | 0-8 |
| 555 Ribera de San Cosme - Insurg | 16 / 31 | 0.00 | 0.76 | 26-31 |
| 026 Reforma - Versalles | 2 / 12 | 0.65 | 0.02 | 0-7 |
| 119 Turín-Abraham González | 20 / 22 | 0.00 | 0.57 | 12-21 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 260 (19/19) a 031 (3/30)
2. Llevar **20 bicis** de 029 (32/34) a 117 (1/28)
3. Llevar **14 bicis** de 555 (16/31) a 010 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1562 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
