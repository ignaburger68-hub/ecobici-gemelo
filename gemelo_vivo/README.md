# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 19:28 (hora de Ciudad de México).

## Último pronóstico: 30/12 19:28 a 20:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.0 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 13-16 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.98 | 23-30 |
| 555 Ribera de San Cosme - Insurg | 31 / 32 | 0.00 | 0.97 | 19-30 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.93 | 17-20 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.93 | 21-29 |
| 116 Londres-Roma | 17 / 18 | 0.00 | 0.75 | 11-18 |
| 029 Reforma - Bucareli | 30 / 33 | 0.00 | 0.74 | 28-33 |
| 113 General Prim-Versalles | 1 / 14 | 0.71 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 31 / 33 | 0.00 | 0.67 | 26-33 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.67 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 555 (31/32) a 113 (1/14)
2. Llevar **12 bicis** de 086 (16/16) a 010 (6/26)
3. Llevar **13 bicis** de 260 (19/20) a 119 (6/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3122 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.174 | 0.107 |
| Persistencia | 0.164 | 0.089 |
| Persistencia 0/1 | 0.164 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
