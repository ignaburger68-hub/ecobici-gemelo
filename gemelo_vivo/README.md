# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 16:15 (hora de Ciudad de México).

## Último pronóstico: 04/12 16:15 a 17:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 11 / 11 | 0.09 | 0.96 | 1-10 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.88 | 25-33 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.87 | 15-20 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.83 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.82 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 20 | 0.75 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 27 / 30 | 0.00 | 0.68 | 25-30 |
| 119 Turín-Abraham González | 18 / 21 | 0.00 | 0.67 | 12-21 |
| 116 Londres-Roma | 15 / 17 | 0.00 | 0.63 | 10-17 |
| 115 Roma-Dinamarca | 6 / 26 | 0.60 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (19/20) a 020 (1/18)
2. Llevar **13 bicis** de 029 (32/33) a 115 (6/26)
3. Llevar **11 bicis** de 098 (27/30) a 256 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1265 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.044 |
| Sin resincronizar | 0.220 | 0.094 |
| Persistencia | 0.222 | 0.078 |
| Persistencia 0/1 | 0.222 | 0.078 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
