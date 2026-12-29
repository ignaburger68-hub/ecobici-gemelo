# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 18:54 (hora de Ciudad de México).

## Último pronóstico: 28/12 18:54 a 19:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.85** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 29-33 |
| 255 José Rosas Moreno-Guillermo  | 34 / 34 | 0.00 | 0.99 | 30-34 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.99 | 26-33 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.98 | 25-30 |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.98 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 25 / 25 | 0.00 | 0.98 | 16-24 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.94 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 13 / 14 | 0.00 | 0.86 | 8-14 |
| 260 Av. Juárez-Balderas | 14 / 18 | 0.00 | 0.72 | 13-18 |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.67 | 8-15 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (33/33) a 114 (1/23)
2. Llevar **9 bicis** de 029 (33/33) a 085 (0/11)
3. Llevar **15 bicis** de 450 (30/30) a 010 (3/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2977 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
