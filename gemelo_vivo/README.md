# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 18:26 (hora de Ciudad de México).

## Último pronóstico: 28/12 18:25 a 19:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 0.99 | 30-33 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.97 | 15-18 |
| 450 Ramos Arizpe- Av México Teno | 27 / 30 | 0.00 | 0.90 | 26-30 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.87 | 10-15 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.77 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.70 | 10-16 |
| 098 Emilio Dondé-Av. Balderas | 26 / 28 | 0.00 | 0.57 | 22-28 |
| 010 Reforma - Ramírez | 2 / 26 | 0.56 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 29 / 33 | 0.00 | 0.46 | 24-33 |
| 029 Reforma - Bucareli | 23 / 31 | 0.00 | 0.45 | 23-31 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (32/33) a 114 (2/23)
2. Llevar **14 bicis** de 260 (17/18) a 010 (2/26)
3. Llevar **18 bicis** de 450 (27/30) a 255 (6/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2975 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.169 | 0.090 |
| Persistencia 0/1 | 0.169 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
