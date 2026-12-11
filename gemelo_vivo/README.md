# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 19:43 (hora de Ciudad de México).

## Último pronóstico: 10/12 19:43 a 20:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.1 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 0.99 | 25-31 |
| 115 Roma-Dinamarca | 0 / 21 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.98 | 15-19 |
| 048 Independencia - Azueta | 9 / 9 | 0.02 | 0.97 | 4-9 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.97 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.96 | 25-33 |
| 086 Sullivan-Insurgentes | 9 / 9 | 0.16 | 0.95 | 2-9 |
| 450 Ramos Arizpe- Av México Teno | 26 / 27 | 0.00 | 0.95 | 23-27 |
| 113 General Prim-Versalles | 1 / 12 | 0.87 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.86 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (31/31) a 115 (0/21)
2. Llevar **13 bicis** de 260 (19/19) a 114 (0/22)
3. Llevar **16 bicis** de 450 (26/27) a 031 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1711 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.206 | 0.086 |
| Persistencia 0/1 | 0.206 | 0.086 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
