# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 18:15 (hora de Ciudad de México).

## Último pronóstico: 30/12 18:15 a 19:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 30 / 31 | 0.00 | 1.00 | 28-31 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 12-16 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.99 | 29-35 |
| 255 José Rosas Moreno-Guillermo  | 33 / 33 | 0.00 | 0.99 | 29-33 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.94 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 26 | 0.00 | 0.88 | 22-26 |
| 450 Ramos Arizpe- Av México Teno | 24 / 29 | 0.00 | 0.85 | 25-29 |
| 260 Av. Juárez-Balderas | 13 / 19 | 0.00 | 0.74 | 15-19 |
| 029 Reforma - Bucareli | 27 / 33 | 0.00 | 0.72 | 28-33 |
| 026 Reforma - Versalles | 1 / 13 | 0.67 | 0.04 | 1-10 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (30/31) a 112 (0/22)
2. Llevar **9 bicis** de 031 (35/35) a 008 (2/16)
3. Llevar **11 bicis** de 086 (16/16) a 263 (8/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3117 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.164 | 0.089 |
| Persistencia 0/1 | 0.164 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
