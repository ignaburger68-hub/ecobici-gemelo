# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 19:29 (hora de Ciudad de México).

## Último pronóstico: 10/12 19:29 a 20:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.3 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 26-33 |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 1.00 | 26-31 |
| 270 De la República-Ponciano Arr | 26 / 26 | 0.00 | 1.00 | 21-26 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 24-28 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.99 | 15-19 |
| 115 Roma-Dinamarca | 1 / 21 | 0.96 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 1 / 11 | 0.90 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 21 | 0.90 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.90 | 22-26 |
| 086 Sullivan-Insurgentes | 9 / 10 | 0.12 | 0.86 | 2-10 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (31/31) a 115 (1/21)
2. Llevar **16 bicis** de 029 (33/33) a 114 (1/21)
3. Llevar **9 bicis** de 450 (28/28) a 113 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1710 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.206 | 0.085 |
| Persistencia 0/1 | 0.206 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
