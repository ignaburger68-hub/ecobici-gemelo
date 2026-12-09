# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 18:54 (hora de Ciudad de México).

## Último pronóstico: 08/12 18:54 a 19:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 16-20 |
| 555 Ribera de San Cosme - Insurg | 29 / 30 | 0.00 | 1.00 | 26-30 |
| 116 Londres-Roma | 19 / 19 | 0.01 | 0.98 | 8-18 |
| 026 Reforma - Versalles | 12 / 12 | 0.01 | 0.98 | 5-12 |
| 029 Reforma - Bucareli | 31 / 34 | 0.00 | 0.97 | 28-34 |
| 118 Liverpool-Dinamarca | 0 / 16 | 0.97 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 1 / 29 | 0.93 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.91 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 2 / 12 | 0.83 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 3 / 21 | 0.79 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/30) a 117 (1/29)
2. Llevar **14 bicis** de 029 (31/34) a 115 (3/21)
3. Llevar **13 bicis** de 260 (20/20) a 020 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1564 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
