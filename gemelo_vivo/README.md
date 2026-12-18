# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 13:13 (hora de Ciudad de México).

## Último pronóstico: 18/12 13:13 a 14:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 1.00 | 10-13 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.98 | 0.01 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.91 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.81 | 26-30 |
| 114 Lucerna-Abraham González | 19 / 21 | 0.00 | 0.58 | 15-21 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.54 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 3 / 18 | 0.45 | 0.00 | 0-6 |
| 116 Londres-Roma | 19 / 23 | 0.00 | 0.44 | 16-23 |
| 118 Liverpool-Dinamarca | 14 / 18 | 0.00 | 0.40 | 11-18 |
| 555 Ribera de San Cosme - Insurg | 7 / 32 | 0.39 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (13/13) a 041 (1/30)
2. Llevar **7 bicis** de 098 (29/30) a 085 (0/12)
3. Llevar **11 bicis** de 114 (19/21) a 555 (7/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2242 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.193 | 0.106 |
| Persistencia | 0.190 | 0.096 |
| Persistencia 0/1 | 0.190 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
