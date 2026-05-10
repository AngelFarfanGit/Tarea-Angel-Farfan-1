# Pipeline de Análisis — Heart Disease Dataset

Análisis exploratorio del dataset cardiovascular de la UCI.
El pipeline carga, limpia y analiza 303 registros clínicos
para explorar patrones asociados a enfermedades cardíacas.

## Autor
Angel Gregorio Farfan Ttica
Instituto de Analítica y Negocios — Lima, Perú
Curso 1: Git & GitHub para Data Science

## Instalación
pip install ucimlrepo pandas matplotlib seaborn

## Ejecución
Abrir y ejecutar el notebook main.ipynb en orden.

## Estructura del proyecto
data/ Datos generados por el notebook (ignorados por Git)
outputs/ Figuras y resúmenes generados (ignorados por Git)
main.ipynb Notebook principal del pipeline
README.md Descripción del proyecto
.gitignore Archivos excluidos del control de versiones

## Historial de la Fase 1
6027553 (HEAD -> main) feat: analisis exploratorio con tres visualizaciones
22acc46 feat: limpieza de valores invalidos y duplicados
061fc94 feat: inspeccion inicial del dataset
e1a89d8 feat: cargar dataset cardiovascular desde UCI
cd58a89 chore: agregar notebook principal del pipeline
a1ed5bc chore: inicializar estructura del proyecto
## Resultado clave
El 45.9% de los pacientes del dataset presenta enfermedad cardíaca.
## Decisiones del historial

En la Fase 2 se usó ‘git reset HEAD~1‘ para deshacer un commit
cuyo mensaje no era descriptivo ("cambios"). Los archivos
modificados se conservaron y se volvieron a commitear con
un mensaje que explica claramente qué cambió y por qué.
- Rama visualizaciones: boxplot de colesterol agregado.

## Historial final del proyecto
* 9880314 (HEAD -> main) feat: Esperaba un error en README
*   0020993 Merge branch 'feature/visualizaciones'
|\  
| * 66eda19 (feature/visualizaciones) docs: registrar cambio en README rama visualizaciones
| * 1cdf88e feat: agregar boxplot de colesterol por condicion
* | 4fef760 Esperaba error en el README
|/  
* 4c52092 docs: documentar correccion de historial en README
* 44ecbbf docs: agregar resultado clave del EDA en README
* fc033da docs: registrar historial de fase 1 en README
* 6027553 feat: analisis exploratorio con tres visualizaciones
* 22acc46 feat: limpieza de valores invalidos y duplicados
* 061fc94 feat: inspeccion inicial del dataset