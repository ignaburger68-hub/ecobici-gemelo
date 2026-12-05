# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 19:07 (hora de Ciudad de México).

## Último pronóstico: 04/12 19:07 a 20:07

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
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 26-33 |
| 020 Reforma- Río Támesis | 0 / 16 | 0.99 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.99 | 18-20 |
| 010 Reforma - Ramírez | 0 / 24 | 0.98 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 25 / 29 | 0.00 | 0.96 | 24-29 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.93 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 0.89 | 9-16 |
| 026 Reforma - Versalles | 1 / 13 | 0.87 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.74 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 21 / 29 | 0.00 | 0.69 | 23-29 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (19/20) a 020 (0/16)
2. Llevar **17 bicis** de 555 (25/29) a 010 (0/24)
3. Llevar **17 bicis** de 029 (33/33) a 115 (5/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1277 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
