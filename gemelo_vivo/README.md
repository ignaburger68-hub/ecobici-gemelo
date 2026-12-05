# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 19:22 (hora de Ciudad de México).

## Último pronóstico: 04/12 19:22 a 20:22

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
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 23-32 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.97 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 26 | 0.91 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 16 | 0.86 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 13 | 0.84 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 26 / 29 | 0.00 | 0.82 | 22-29 |
| 010 Reforma - Ramírez | 1 / 24 | 0.73 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.73 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 6 / 27 | 0.49 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 6 / 9 | 0.11 | 0.48 | 2-9 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (33/33) a 003 (1/26)
2. Llevar **11 bicis** de 555 (26/29) a 020 (1/16)
3. Llevar **7 bicis** de 260 (10/19) a 085 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1278 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.095 |
| Persistencia | 0.221 | 0.080 |
| Persistencia 0/1 | 0.221 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
