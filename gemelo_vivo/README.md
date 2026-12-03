# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 01:43 (hora de Ciudad de México).

## Último pronóstico: 02/12 22:54 a 23:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 28 / 28 | 0.00 | 1.00 | 22-27 |
| 117 Londres-Nápoles | 0 / 25 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 26 / 26 | 0.00 | 0.98 | 21-26 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.86 | 27-29 |
| 116 Londres-Roma | 1 / 21 | 0.85 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 26 / 27 | 0.00 | 0.84 | 24-27 |
| 256 Gómez Farías-Sadi Carnot | 16 / 17 | 0.00 | 0.83 | 13-17 |
| 113 General Prim-Versalles | 1 / 13 | 0.80 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 25 / 27 | 0.00 | 0.73 | 24-27 |
| 086 Sullivan-Insurgentes | 7 / 10 | 0.02 | 0.65 | 5-10 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (26/26) a 117 (0/25)
2. Llevar **12 bicis** de 263 (28/28) a 116 (1/21)
3. Llevar **9 bicis** de 450 (28/29) a 113 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1154 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.039 |
| Sin resincronizar | 0.235 | 0.087 |
| Persistencia | 0.238 | 0.066 |
| Persistencia 0/1 | 0.238 | 0.066 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
