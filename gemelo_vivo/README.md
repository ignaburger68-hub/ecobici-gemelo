# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 19:42 (hora de Ciudad de México).

## Último pronóstico: 30/12 19:42 a 20:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 13-16 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 18-20 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.95 | 29-33 |
| 031 Hamburgo - Insurgentes | 32 / 34 | 0.00 | 0.82 | 27-34 |
| 255 José Rosas Moreno-Guillermo  | 32 / 33 | 0.00 | 0.78 | 27-33 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.76 | 20-29 |
| 003 Reforma - Insurgentes | 27 / 29 | 0.00 | 0.66 | 23-29 |
| 270 De la República-Ponciano Arr | 28 / 30 | 0.00 | 0.54 | 23-30 |
| 048 Independencia - Azueta | 6 / 9 | 0.05 | 0.54 | 3-9 |
| 116 Londres-Roma | 17 / 19 | 0.00 | 0.50 | 10-18 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 086 (16/16) a 010 (6/26)
2. Llevar **12 bicis** de 260 (20/20) a 041 (2/24)
3. Llevar **11 bicis** de 029 (32/33) a 020 (3/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3123 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.174 | 0.107 |
| Persistencia | 0.164 | 0.090 |
| Persistencia 0/1 | 0.164 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
