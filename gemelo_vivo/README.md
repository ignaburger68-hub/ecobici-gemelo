# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 18:53 (hora de Ciudad de México).

## Último pronóstico: 04/12 18:53 a 19:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 18-20 |
| 116 Londres-Roma | 18 / 18 | 0.02 | 0.99 | 7-17 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.97 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 13 | 0.97 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 0.97 | 8-17 |
| 010 Reforma - Ramírez | 0 / 24 | 0.97 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 30 / 33 | 0.00 | 0.95 | 29-33 |
| 107-108 Tolsa-Balderas | 19 / 21 | 0.00 | 0.91 | 16-21 |
| 555 Ribera de San Cosme - Insurg | 20 / 29 | 0.00 | 0.84 | 22-29 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.67 | 0.01 | 0-6 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 260 (20/20) a 010 (0/24)
2. Llevar **11 bicis** de 029 (30/33) a 012 (1/13)
3. Llevar **15 bicis** de 555 (20/29) a 115 (8/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1276 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.095 |
| Persistencia | 0.221 | 0.079 |
| Persistencia 0/1 | 0.221 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
