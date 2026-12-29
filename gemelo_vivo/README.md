# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 18:11 (hora de Ciudad de México).

## Último pronóstico: 28/12 18:11 a 19:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.88 | 10-15 |
| 260 Av. Juárez-Balderas | 14 / 17 | 0.00 | 0.88 | 14-17 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.83 | 24-28 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.80 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 14 / 16 | 0.00 | 0.75 | 11-16 |
| 085 Rosas Moreno - Sullivan | 1 / 11 | 0.68 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 24 / 30 | 0.00 | 0.68 | 25-30 |
| 555 Ribera de San Cosme - Insurg | 23 / 31 | 0.00 | 0.67 | 24-31 |
| 031 Hamburgo - Insurgentes | 29 / 33 | 0.00 | 0.65 | 27-33 |
| 048 Independencia - Azueta | 1 / 9 | 0.52 | 0.15 | 1-8 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (14/17) a 114 (1/23)
2. Llevar **15 bicis** de 555 (23/31) a 010 (2/26)
3. Llevar **6 bicis** de 086 (14/15) a 085 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2974 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
