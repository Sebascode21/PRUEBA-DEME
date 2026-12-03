# Análisis de la demanda eléctrica en España (2023–2026) con pandas y SQL

**Autor:** Sebastián Parras

**Contexto:** Prueba individual de la Sesión 03 · Career TechHUB (Cruz Roja × Upgrade Hub)

## Qué contiene

| Archivo | Descripción |
|---|---|
| `Prueba_individual_plantilla.ipynb` | Cuaderno con mis respuestas: parte A (pandas), parte B (SQL) y parte D (explicación) |
| `datos/electricidad.db` | Base de datos SQLite usada en la parte B (proporcionada en el curso) |
| `datos/electricidad_para_panel.xlsx` | Tabla de días usada en la parte A (proporcionada en el curso) |
| `requirements.txt` | Librerías necesarias |

## Cómo ejecutarlo

```bash
git clone https://github.com/Sebascode21/PRUEBA-DEME.git
cd PRUEBA-DEME
pip install -r requirements.txt
```

Después abre `Prueba_individual_plantilla.ipynb` en VS Code o Jupyter y ejecuta todas las celdas (**Run All**).

## Resultados principales

> Los datos terminan el 15/11/2026, así que 2026 es un año incompleto y hay que tenerlo en cuenta al compararlo con los demás.

- **Días por encima de 800 GWh:** 115 en total (16 en 2023, 10 en 2024, 25 en 2025 y 64 en 2026).
- **Laborables vs. descanso:** en los días de descanso se consume entre un 13,6 % y un 14,4 % menos cada año.
- **Mes con más y menos demanda media:** máximo en julio de 2026 (814,8 GWh) y mínimo en abril de 2023 (610,6 GWh).
- **Días más calurosos:** de los 5 días más calurosos, tres son de agosto de 2025, uno de agosto de 2023 y uno de junio de 2025. Solo el 23/08/2023 (miércoles) supera los 800 GWh: tres de ellos caen en fin de semana y cuatro en agosto, así que el tipo de día pesa más que el calor.
- **Solar fotovoltaica:** crece cada año, de 37,45 TWh (14,21 %) en 2023 a 55,41 TWh (22,40 %) en 2026.
- **Días de lluvia:** Bilbao (611) casi dobla a Barcelona (350); le siguen Madrid (305), Zaragoza (269), Sevilla (239) y Valencia (218).

## Notas

- El **reto opcional** (con `LAG`) no está realizado.
- La parte C (Excel / Power BI) no se evalúa en esta prueba.
- **Uso de IA:** la he usado para que me explicara ejercicios y para encontrar errores de sintaxis. El análisis y las conclusiones son míos.
