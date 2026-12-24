# Curso de Tolerancias Geométricas

## Índice

- [Objetivo del curso](#objetivo-del-curso)
- [1. Presentación](#1-presentación)
  - [1.1 Normas de tolerancias geométricas](#11-normas-de-tolerancias-geométricas)
  - [1.2 Necesidades de la norma](#12-necesidades-de-la-norma)
  - [1.3 Simbología de las tolerancias geométricas](#13-simbología-de-las-tolerancias-geométricas)
- [2. Datums o referencias](#2-datums-o-referencias)
  - [Target point (puntos de referencia)](#target-point-puntos-de-referencia)
  - [Otros sistemas de referenciación](#otros-sistemas-de-referenciación)
  - [Alineación por RPS](#alineación-por-rps)
  - [Resumen de simbología](#resumen-de-simbología)
- [3. Tolerancias de elementos simples](#3-tolerancias-de-elementos-simples)
  - [3.1 Rectitud](#31-rectitud)
  - [3.2 Planitud](#32-planitud)
  - [3.3 Redondez](#33-redondez)
  - [3.4 Cilindricidad](#34-cilindricidad)
  - [3.5 Otras geometrías](#35-otras-geometrías)
- [4. Tolerancias de elementos simples o relacionados (errores de perfil)](#4-tolerancias-de-elementos-simples-o-relacionados-errores-de-perfil)
  - [4.1 Perfil, "forma"](#41-perfil-forma)
  - [4.2 Perfil, "forma y posición"](#42-perfil-forma-y-posición)
- [5. Tolerancias de elementos asociados](#5-tolerancias-de-elementos-asociados)
  - [5.1 Tolerancias de orientación](#51-tolerancias-de-orientación)
  - [5.2 Tolerancias de localización](#52-tolerancias-de-localización)
  - [5.3 Tolerancias de oscilación](#53-tolerancias-de-oscilación)

---

## Objetivo del curso

**¿Por qué este curso de Tolerancias geométricas?**

Tecnología, fiabilidad, eficacia, criterio. Son palabras que si se hacen realidad son de gran valor en el mundo industrial, por lo tanto, el control de esas palabras es sumamente importante para los departamentos técnicos o para un Laboratorio de Metrología.

Es decir, no hemos querido realizar simplemente un curso de pura simbología teórica, sino que, sin menospreciar lo anterior, hemos querido ir más allá diseñando un curso en el cual cubrimos de una forma práctica todos los aspectos que se deben conocer para la acotación e interpretación de un plano y que sin duda un diseñador o un metrólogo deben conocer, como, por ejemplo:

- Lenguaje de especificación de planos:
  - Acotación básica, interpretación y medición.
- Lenguaje aplicable a métodos de medición:
  - Utillajes de fijación / medición.
  - Utillajes flexibles.
  - Máquinas de medir por coordenadas 3D.

Básicamente con este curso se pretende potenciar el nivel actual de los técnicos e ingenieros involucrados con la acotación e interpretación de los planos, sobre todo cuando se aplican tolerancias geométricas. Este curso ayudará a mejorar el nivel de calidad de la interpretación de las tolerancias geométricas.

### Perfil asistentes

Personal técnico que necesite alcanzar un conocimiento en profundidad de la interpretación de planos con tolerancias geométricas y conocer los cálculos que realiza para obtener los resultados.

---

## 1. Presentación

### 1.1 Normas de tolerancias geométricas

Este documento está basado en las normas UNE 1121-2, ISO 1101 y ASME Y14.5M.

El **dimensionamiento geométrico y tolerancia (GD&T**, por sus siglas en inglés) es un sistema para definir y comunicar tolerancias de fabricación. Es un lenguaje usado en dibujos de diseño mecánico compuesto por símbolos que son usados para describir explícitamente la geometría nominal de una pieza o elemento y su variación permitida o tolerancia.

Este sistema de dimensionamiento y tolerancias hace posible la fabricación en serie de infinidad de piezas y partes que posteriormente deben ser perfectamente ensambladas, para formar un conjunto utilizable para el fin que ha sido diseñado.

#### ISO 1101:2008

En 1926, veintidós países se reunieron para fundar una federación internacional de los comités nacionales de normalización, la ISA (International Standardizing Associations).

Este fue sustituido por el Organismo Internacional de Normalización ISO (International Standards Organization), creado en 1947 y encargado de coordinar, unificar y desarrollar la normalización con carácter mundial mediante la publicación de las conocidas "normas ISO".

Cuenta con 110 estados miembros representados por sus organismos nacionales de normalización, comprometidos en respetar las reglas establecidas por el ISO.

En España por ejemplo es AENOR (Agencia Española de Normalización), en Argentina el IRAM (Instituto Argentino de Racionalización de Materiales) y en Estados Unidos el ANSI (American National Standards Institute).

#### ASME Y14.5M (1994)

**ASME** es el acrónimo de *American Society of Mechanical Engineers* (Sociedad Americana de Ingenieros Mecánicos).

Es una asociación de profesionales, que ha generado un código de diseño, construcción, inspección y pruebas para equipos. Este código es usado en todo el mundo. A día de hoy, son más de 130.000 miembros.

#### UNE 1-121-1 (-2/-1M...)

Las conocidas como **normas UNE** (acrónimo de **U**na **N**orma **E**spañola) son un conjunto de normas tecnológicas creadas por los comités técnicos de normalización (CTN), de los que forman parte todas las entidades y agentes implicados e interesados en los trabajos del comité. Por regla general estos comités suelen estar formados por ENAC (Entidad Nacional de Acreditación), fabricantes, consumidores y usuarios, administración, laboratorios y centros de investigación.

Tras su creación, tienen un período de seis meses de prueba en la que son revisadas públicamente, para después ser redactadas definitivamente por la comisión, bajo las siglas UNE. Son actualizadas periódicamente.

Las normas se numeran siguiendo una clasificación decimal. El código que designa una norma está estructurado de la siguiente manera:

| Norma | A | B | C |
|---|---|---|---|
| UNE | 1 | 032 | 82 |

- **A**: comité técnico de normalización del que depende la norma.
- **B**: número de norma emitida por dicho comité. Complementado cuando se trata de una revisión 'R', una modificación 'M' o un complemento 'C'.
- **C**: revisión/año de edición de la norma.

Para un perfecto seguimiento de los distintos apartados, y que el estudio de estos los podamos ir compaginando con la propia norma, hemos seguido como guía el cuadro de tolerancias geométricas que aparece en la propia norma:

| Elementos | Tipo de tolerancia | Características | Símbolo |
|---|---|---|:---:|
| Elementos simples | Forma | Rectitud | ⏤ |
| Elementos simples | Forma | Planicidad | ⏥ |
| Elementos simples | Forma | Redondez | ○ |
| Elementos simples | Forma | Cilindricidad | ⌭ |
| Elementos simples o asociados | Forma | Forma de una línea | ⌒ |
| Elementos simples o asociados | Forma | Forma de una superficie | ⌓ |
| Elementos asociados | Orientación | Paralelismo | ∥ |
| Elementos asociados | Orientación | Perpendicularidad | ⟂ |
| Elementos asociados | Orientación | Inclinación | ∠ |
| Elementos asociados | Situación | Posición | ⌖ |
| Elementos asociados | Situación | Concentricidad / Coaxialidad | ◎ |
| Elementos asociados | Situación | Simetría | ⌯ |
| Elementos asociados | Oscilación | Circular | ↗ |
| Elementos asociados | Oscilación | Total | ⌰ |

#### Diferencias entre ASME e ISO

| Characteristic | ASME Y14.5M | ISO 1101 |
|---|:---:|:---:|
| Straightness | ⏤ | ⏤ |
| Flatness | ⏥ | ⏥ |
| Angularity | ∠ | ∠ |
| Perpendicularity | ⟂ | ⟂ |
| Parallelism | ∥ | ∥ |
| Concentricity | ◎ | ◎ \* |
| Position | ⌖ | ⌖ |
| Circularity (Roundness) | ○ | ○ |
| Symmetry | ⌯ | ⌯ |
| Profile of line | ⌒ | ⌒ |
| Profile of surface | ⌓ | ⌓ |
| Runout (circular) | ↗ | ↗ |
| Runout (total) | ⌰ | ⌰ |
| Cylindricity | ⌭ | ⌭ |
| Datum feature | Letra en recuadro con triángulo | Letra en recuadro con triángulo |
| Maximum Material Condition (MMC) | Ⓜ | Ⓜ |
| Least Material Condition (LMC) | Ⓛ | Ⓛ |
| Datum target | Círculo dividido (A1) | Círculo dividido (A1) |
| Projected tolerance zone | Ⓟ | Ⓟ |
| Basic dimensions (untoleranced dim) | Cota en recuadro (.500) | Cota en recuadro (.500) |
| Free state condition | Ⓕ | Ⓕ |
| Tangent plane | Ⓣ | (Proposed) |
| All around | Círculo en el codo de la flecha | Círculo en el codo de la flecha |
| Spherical diameter | SØ | SØ |

\* También se usa para coaxialidad (*also used for coaxiality*).

Otros símbolos adicionales que también veremos en este manual:

| Descripción | Símbolo |
|---|:---:|
| Máxima condición de material | Ⓜ |
| Mínima condición de material | Ⓛ |
| Zona de tolerancia proyectada | Ⓟ |
| Plano tangente | Ⓣ |
| Estado libre | Ⓕ |
| Dimensión auxiliar (*reference dimension* in ASME) | (50) |

### 1.2 Necesidades de la norma

El diseñador deberá tener en cuenta que un plano es un documento que una persona, sin ningún conocimiento previo de la pieza ni de su funcionalidad, y únicamente con el plano, debe ser capaz de fabricarla o verificarla, sin dejar lugar a dudas o malas interpretaciones.

#### Requisitos para una buena comunicación

- Acotación clara para una correcta fabricación y verificación.
- Conocer el lenguaje gráfico de la acotación por las personas que intervienen en el proceso.
- No dar por evidentes detalles que puede que no lo sean para otras personas.
- Ponerse en el lugar del diseñador tratando de interpretar el plano cuando falten detalles.

#### ¿Qué define una tolerancia geométrica?

> ***"Una tolerancia geométrica aplicada a un elemento define la zona de tolerancia dentro de la cual el elemento debe estar contenido"***

- Dentro de dicha zona el elemento puede tener cualquier forma u orientación, salvo indicación más restrictiva.
- La tolerancia se aplica a la totalidad de la longitud o superficie del elemento, salvo que se especifique de otro modo.
- Para rectitud y planicidad, la orientación de la superficie o línea ideal será aquella en la que la distancia con respecto a la superficie o línea efectiva del elemento a controlar sea el mínimo valor posible.

![Distancia mínima en rectitud y planicidad](../Imagenes/04-rectitud-planicidad-distancia-minima.png)

**La distancia h₁ debe ser igual o menor que la tolerancia especificada.**

- Para la redondez o cilindricidad, los dos círculos concéntricos o cilindros coaxiales deben situarse de forma que la distancia radial entre ellos sea cero.

![Radio máximo y radio mínimo en redondez](../Imagenes/05-redondez-radio-maximo-minimo.png)

Calculamos el centro del círculo o el eje del cilindro de regresión por todos los puntos tocados.

Desde el centro del círculo o del eje, calculamos el radio mínimo, corresponde con el punto más cercano al centro.

Calculamos el radio máximo, corresponde con el punto más alejado del centro.

**La resta de los dos radios deberá ser igual o menor que la tolerancia especificada.**

### 1.3 Simbología de las tolerancias geométricas

**Rectángulo de tolerancias:** elemento gráfico donde se especifican las indicaciones necesarias en cuanto a las tolerancias. Divididos en dos o más compartimentos, la información debe aparecer en el siguiente orden:

1. Tipo de tolerancia.
2. Máximo error permitido. Hay tres posibilidades: sin símbolo, con Ø o con SØ.
3. Referencia primaria (A).
4. Referencia secundaria (B).
5. Referencia terciaria (C).

![Rectángulo de tolerancias](../Imagenes/06-rectangulo-de-tolerancias.png)

#### Elemento controlado

La conexión entre el rectángulo de tolerancia y el elemento controlado se debe realizar de la siguiente manera:

- **Referido a línea o superficie:** sobre el contorno del elemento o en su prolongación, pero no como continuación de una línea de cota.

![Referido a línea o superficie](../Imagenes/07-referido-a-linea-o-superficie.png)

- **Referido a eje o plano de simetría:** prolongación sobre la línea de cota del elemento en cuestión.

![Referido a eje o plano de simetría](../Imagenes/08-referido-a-eje-o-plano-de-simetria.png)

- **Referido a eje o plano de simetría de varios elementos:** sobre el eje que es común a dichos elementos.

![Referido a eje común de varios elementos](../Imagenes/09-referido-a-eje-comun.png)

#### Zonas de tolerancia

- Medida en la dirección de la flecha que une el rectángulo de tolerancia con el elemento en cuestión, salvo que el valor venga precedido del símbolo Ø.

![Zona de tolerancia en la dirección de la flecha](../Imagenes/10-zona-direccion-flecha.png)

- En general, la dirección de la tolerancia es perpendicular a la línea o superficie en cuestión.

![Zona de tolerancia perpendicular a la superficie](../Imagenes/11-zona-perpendicular.png)

- Cuando se desee que dicha dirección no sea normal, se debe especificar.

![Zona de tolerancia en una dirección especificada](../Imagenes/12-zona-direccion-especificada.png)

- Zonas individuales de tolerancia de igual valor pueden indicarse de la siguiente manera:

![Zonas individuales de igual valor](../Imagenes/13-zonas-individuales-igual-valor.png)

- Se podrá escribir "zona común" encima del rectángulo de tolerancia, al indicar una zona de tolerancia común para varios elementos diferentes.

![Zona común](../Imagenes/14-zona-comun.png)

#### Especificaciones restrictivas

- Tolerancia aplicada a longitud parcial. Se colocará la longitud justo detrás del valor de tolerancia separado por una barra.

![Tolerancia aplicada a longitud parcial](../Imagenes/15-tolerancia-longitud-parcial.png)

- Se colocará en otro compartimento, debajo del primero, cuando se trate de una especificación referida a un elemento concreto completada con otra referida a una parte de él.

![Tolerancia total completada con una parcial](../Imagenes/16-tolerancia-total-y-parcial.png)

---

## 2. Datums o referencias

Lo primero que nos debemos plantear cuando nos enfrentamos al plano de una pieza es dónde establecer las referencias o Datums. Es indiferente que seamos nosotros los que estemos desarrollando el plano, o seamos los que debamos interpretarlo para su fabricación o verificación. Si lo enfocamos desde el punto de vista del diseñador, nos interesará establecer unas referencias que simulen el montaje de la pieza, de esta forma conseguiremos que los errores provocados en la fabricación o los errores detectados al verificar la pieza coincidan con la realidad del montaje de la pieza.

**Tenemos que tener en cuenta que la mayoría de las discrepancias en la correlación de medidas se debe a que los sistemas de referencia establecidos se han hecho de forma diferente. Por este motivo, a este proceso es al que deberemos poner más cuidado tanto al especificar el plano, como al verificar la pieza.**

Los Datums se reflejan por letras mayúsculas, dentro de una caja rectangular y con una línea que va a apoyar a la cara de referencia o línea de Datum.

![Representación de los datums](../Imagenes/17-datums-representacion.png)

![Ejemplos de uso de datums](../Imagenes/18-datums-ejemplos.png)

### Target point (puntos de referencia)

Aunque esté claro dónde debemos establecer nuestros Datums y queden perfectamente especificados sus Datums primario, secundario y terciario, en ocasiones puede interesar que reflejemos cómo se materializan estos Datums. Por ejemplo: el Datum A es un plano, pero obtendremos diferencias si lo materializamos con tres puntos, o si lo materializamos por más, e incluso si los puntos seleccionados son diferentes cada vez. Estas diferencias dependerán de la calidad del propio plano (de su planitud).

![Target points](../Imagenes/19-target-points.png)

### Otros sistemas de referenciación

En piezas de revolución, la filosofía de trabajo debe de ser la misma, pero en la mayoría de los casos, en lugar de tener un plano de trabajo como referencia o datum principal, tendremos un eje (tridimensional). Este hecho se reflejará usando dos letras, por ejemplo A-B. Una sección de la pieza será la referencia A, y otra la B, por lo que la línea tridimensional que une sus centros será la referencia A-B:

![Eje común A-B](../Imagenes/20-eje-comun-a-b.png)

### Alineación por RPS

El sistema de referencia estudiado hasta ahora es el establecido en las normas internacionales, pero en el sector de automoción se utiliza en ocasiones un sistema de alineación por puntos, denominados RPS (Reference Points System). Su funcionamiento es el mismo que el de los targets points, pero en este caso, cada RPS lleva asociada su coordenada tridimensional de ubicación, generalmente en coordenadas vehículo:

![Coordenadas vehículo](../Imagenes/21-coordenadas-vehiculo.png)

![Ejemplo de RPS en una pieza](../Imagenes/22-ejemplo-rps-pieza.png)

#### Dimensiones recomendadas para acotar los RPS

**Table 1 – Recommended standard values**

| Designation | Nominal dimension (mm) | Tol. (mm) |
|---|---|:---:|
| Round hole | see VW 01077 | – |
| Square | 10 / 15 / 20 / 25 | +1 |
| Rectangular | 6 x 20 / 10 x 20 / 15 x 20 | +1 |
| Circle | Ø 15 / Ø 20 / Ø 25 | +1 |
| Ring surfaces | Radius inner circle: hole radius or radius runout for plunged holes + 1 mm.<br>Radius outer circle: radius inner circle + 5 mm. For design see also Production Equipment standard 39 D690. | +1 |

For further standard values, see VW 01077 and PHS 387 "RPS Standard Template Catalog".

![Tabla 1 de dimensiones recomendadas, con su representación gráfica](../Imagenes/23-dimensiones-rps-tabla-1.png)

**Table 2 – Recommended standard values**

| Designation | Nominal dimension W x L | Tol. |
|---|---|:---:|
| Long hole | see VW 01078 | – |
| Long hole in angular position | see VW 01078 | – |

For further standard values, see VW 01078 and PHS 387 "RPS Standard Template Catalog".

![Tabla 2 de dimensiones recomendadas, con su representación gráfica](../Imagenes/24-dimensiones-rps-tabla-2.png)

#### Nomenclatura

| Ejemplo | Designation with numbering | Symbol | Fixing direction(s) |
|---|---|---|---|
| RPS 1 H xy | RPS 1 | H: hole as main mounting | xy |
| RPS 3 F z | RPS 3 | F: surface as main mounting | z |
| RPS 101 f z | RPS 101 | f: surface as auxiliary mounting | z |

#### RPS principales o secundarios

**Table 3**

| Grupo | Numeración | Letras | Significado |
|---|---|---|---|
| Main reference points (capital letters) | 1 to 6 | H | hole / pin |
| Main reference points (capital letters) | 1 to 6 | F | surface / point |
| Main reference points (capital letters) | 1 to 6 | T | theoretical point, formed out of two secondary reference points |
| System of rigid bodies, joint or movable sled (capital letters) | 51 to 99 | H/F/T | hole/pin/surface/point |
| Secondary reference points (lower case letters) | from 101 | h | hole / pin |
| Secondary reference points (lower case letters) | from 101 | f | surface / point |
| Secondary reference points (lower case letters) | 21 to 50 | f/h | secondary reference points forming a "T" (symmetry) |
| Fixation directions (lower case letters) | from 101 | x, y, z | for component-oriented reference systems parallel to the coordinate system grid |
| Fixation directions (lower case letters) | from 101 | a, b, c | for component-oriented reference systems in rotated condition |

#### Tabla de RPS en el plano

RPS Table part no.: SFA_035_937____SOP_TOPVIEW_ENDISE

**RPS y coordenadas globales (Global coordinates)**

| RPS | x/a | y/b | z/c |
|---|---:|---:|---:|
| RPS_001_Fz | 1022,63 | 469,38 | -57,34 |
| RPS_002_Fz | 969,79 | 465,47 | -55,12 |
| RPS_003_Fz | 957,87 | 192,67 | -11,67 |
| RPS_004_Hy | 1022,85 | 469,37 | -50,37 |
| RPS_005_Hx | 970,01 | 465,47 | -48,14 |
| RPS_006_Hy | 958,05 | 193,04 | 4,96 |

**Tipo de apoyo (Mounting type / Note)**

| RPS | Mounting type / Note |
|---|---|
| RPS_001_Fz | Circular surface Ø20 (+1) |
| RPS_002_Fz | Circular surface Ø20 (+1) |
| RPS_003_Fz | Circular surface Ø1 (+1) |
| RPS_004_Hy | Slotted hole Ø8 x 11 mm length |
| RPS_005_Hx | Slotted hole Ø8 x 11 mm length |
| RPS_006_Hy | Slotted hole Ø8 x 11 mm length |

**Coordenadas locales (Local coordinates) y tolerancias (Tolerances)**

| RPS | x/a | y/b | z/c | Tol. x/a | Tol. y/b | Tol. z/c |
|---|---:|---:|---:|:---:|:---:|:---:|
| RPS_001_Fz | 0,00 | 0,00 | 0,00 | 0 / 0 | 0 / 0 | 0 / 0 |
| RPS_002_Fz | -52,84 | -3,91 | 2,22 | +0,5 / -0,5 | +0,2 / -0,2 | 0 / 0 |
| RPS_003_Fz | -64,77 | -276,70 | 45,67 | +0,5 / -0,5 | +0,6 / -0,6 | 0 / 0 |
| RPS_004_Hy | 0,22 | 0,00 | 6,97 | +0,2 / -0,2 | 0 / 0 | 0 / 0 |
| RPS_005_Hx | -52,62 | -3,91 | 9,20 | +0,5 / -0,5 | +0,2 / -0,2 | 0 / 0 |
| RPS_006_Hy | -64,58 | -276,34 | 62,30 | +0,5 / -0,5 | 0 / 0 | +0,5 / -0,5 |

**Punto de referencia y ángulo de rotación**

| | x | y | z |
|---|---:|---:|---:|
| Reference point | 1022,63 | 469,38 | -57,34 |
| Theor. angle of rotat. around axis | 0,00 | 0,00 | 0,00 |

#### Ejemplos RPS

En las tres tablas siguientes, la última columna (Pos.) corresponde al símbolo de tolerancia de posición; los valores **en negrita** aparecen recuadrados en el original (cotas básicas) y "x" significa *to be defined in SET*.

**Ejemplo 1: sistema paralelo a los ejes**

![Ejemplo RPS 1](../Imagenes/28-ejemplo-rps-1.png)

Reference point: x: 515, y: 275, z: 725. Theor. angle of rotat. around axis: sin valores.

| RPS / Funct. point | x | y | z | Mounting type / note | AE x/a | AE y/b | AE z/c | Tol. x/a | Tol. y/b | Tol. z/c | Pos. |
|---|---:|---:|---:|---|---:|---:|---:|:---:|:---:|:---:|:---:|
| 1Hxy | 515 | 275 | 725 | Hole Ø 14,5+0,2 | 0 | 0 | | 0 | 0 | | |
| 2Hx | 520 | 365 | 725 | Long hole 13+0,2 x 26+0,4 | 5 | 90 | 0 | 0 | | | |
| 3Fz | 515 | 275 | 725 | Surface Ø 34,5+1 | | | | | | 0 | |
| 4Fz | 600 | 380 | 725 | Surface 10+1 x 20+1 | 85 | 105 | 0 | | | 0 | |
| 5Fz | 490 | 385 | 725 | Surface 10+1 x 20+1 | 25 | 110 | 0 | | | 0 | |
| 101fz | 610 | 275 | 725 | Surface 10+1 x 20+1 | 95 | 0 | 0 | | | "x" | |
| a1 | 595 | 350 | 725 | Hole Ø 8+0,2 | **80** | **75** | | | | | 0,4 |

**Ejemplo 2: sistema girado, con el punto de referencia en la pieza**

![Ejemplo RPS 2](../Imagenes/30-ejemplo-rps-2.png)

Reference point: x: 515, y: 275, z: 725. Theor. angle of rotat. around axis: x: 0°, y: 25°, z: 0°.

| RPS / Funct. point | x | y | z | Mounting type / note | AE1 x/a | AE2 y/b | AE3 z/c | Tol. x/a | Tol. y/b | Tol. z/c | Pos. |
|---|---:|---:|---:|---|---:|---:|---:|:---:|:---:|:---:|:---:|
| 1Hab | 515 | 275 | 725 | Hole Ø 14,5+0,2 | 0 | 0 | | 0 | 0 | | |
| 2Ha | 519,5 | 365 | 722,9 | Long hole 13+0,2 x 26+0,4 | 5 | 90 | 0 | 0 | | | |
| 3Fc | 515 | 275 | 725 | Surface Ø 34,5+1 | | | | | | 0 | |
| 4Fc | 592 | 380 | 689,1 | Surface 10+1 x 20+1 | 85 | 105 | 0 | | | 0 | |
| 5Fc | 492,3 | 385 | 735,6 | Surface 10+1 x 20+1 | 25 | 110 | 0 | | | 0 | |
| 101fc | 601,1 | 275 | 684,8 | Surface 10+1 x 20+1 | 95 | 0 | 0 | | | "x" | |
| a1 | 587,5 | 350 | 691,2 | Hole Ø 8+0,2 | **80** | **75** | | | | | 0,4 |

**Ejemplo 3: sistema girado, con el punto de referencia fuera de la pieza**

![Ejemplo RPS 3](../Imagenes/32-ejemplo-rps-3.png)

Reference point: x: 550, y: 350, z: 650. Theor. angle of rotat. around axis: x: 0°, y: 25°, z: 0°.

| RPS / Funct. point | x | y | z | Mounting type / note | AE1 x/a | AE2 y/b | AE3 z/c | Tol. x/a | Tol. y/b | Tol. z/c | Pos. |
|---|---:|---:|---:|---|---:|---:|---:|:---:|:---:|:---:|:---:|
| 1Hab | 550 | 275 | 732,8 | Hole Ø 14,5+0,2 | 35 | 75 | 75 | 0 | 0 | | |
| 2Ha | 554,5 | 365 | 730,6 | Long hole 13+0,2 x 26+0,4 | 30 | 15 | 75 | 0 | | | |
| 3Fc | 550 | 275 | 732,8 | Surface Ø 34,5+1 | | | | | | 0 | |
| 4Fc | 627 | 380 | 696,8 | Surface 10+1 x 20+1 | 50 | 30 | 75 | | | 0 | |
| 5Fc | 527,3 | 385 | 743,3 | Surface 10+1 x 20+1 | 60 | 35 | 75 | | | 0 | |
| 101fc | 636,1 | 275 | 692,6 | Surface 10+1 x 20+1 | 60 | 75 | 75 | | | "x" | |
| a1 | 622,5 | 350 | 699 | Hole Ø 8+0,2 | **45** | **0** | | | | | 0,4 |

### Resumen de simbología

| Elementos | Tipo de tolerancia | Características geométricas | Símbolo |
|---|---|---|:---:|
| Elementos aislados | Forma | Rectitud | ⏤ |
| Elementos aislados | Forma | Planicidad | ⏥ |
| Elementos aislados | Forma | Redondez, Circularidad | ○ |
| Elementos aislados | Forma | Cilindricidad | ⌭ |
| Elementos aislados o asociados | Forma | Perfil de una línea | ⌒ |
| Elementos aislados o asociados | Forma | Perfil de una superficie | ⌓ |
| Elementos asociados | Orientación | Perpendicularidad | ⟂ |
| Elementos asociados | Orientación | Angularidad, Inclinación | ∠ |
| Elementos asociados | Orientación | Paralelismo | ∥ |
| Elementos asociados | Posición | Simetría | ⌯ |
| Elementos asociados | Posición | Posición | ⌖ |
| Elementos asociados | Posición | Concentricidad, Coaxialidad | ◎ |
| Elementos asociados | Oscilación | Recorrido (Oscilación) circular | ↗ |
| Elementos asociados | Oscilación | Recorrido (Oscilación) total | ⌰ |

**Modificadores ASME**

| Símbolo | Significado |
|:---:|---|
| Ⓕ | Estado libre |
| Ⓛ | Condición de mínimo material (LMC) |
| Ⓜ | Condición de máximo material (MMC) |
| Ⓟ | Zona de tolerancia proyectada |
| Ⓢ | Indiferencia dimensional (RFS) |
| Ⓣ | Plano tangente |
| Ⓤ | Unilateral |

**Modificadores ISO**

| Grupo | Campo | Valores |
|---|---|---|
| Tolerance zone | Shape | Ø, SØ |
| Tolerance zone | Size | 0,2 · 0,2-0,4 · 0,2/50 · 0,2/75x30 · 0,2/Ø80 · 0,2/50x30° · 0,2/10°x30° |
| Tolerance zone | Combined or separate zone | CZ, SZ |
| Tolerance zone | Adjusted zone | UZ, OZ, VA, >< |
| Toleranced feature | Filter | G, S, SW, etc. |
| Toleranced feature | Associated toleranced feature | Ⓒ, Ⓖ, Ⓝ, Ⓣ, Ⓧ |
| Toleranced feature | Derived feature | Ⓐ, Ⓟ |
| Characteristic | Association | C, CE, CI, G, GE, GI, X, N |
| Characteristic | Parameter | P, V, T, Q |
| – | Material condition | Ⓜ, Ⓛ, Ⓡ |
| – | State | Ⓕ |

---

## 3. Tolerancias de elementos simples

Las tolerancias a estudiar son tolerancias que están definidas para poder evaluar la "calidad" de una geometría. Hay normalizados cuatro tipos de errores de formas en elementos simples: rectitud, planitud, redondez y cilindricidad. Estos cuatro tipos de errores son los únicos estandarizados. Es posible que en algún plano veamos símbolos que quieran dar a entender otro tipo de error (conicidad, esfericidad, etc.), pero estos no están normalizados.

**Hay que remarcar que, para determinar estos errores, no interviene ninguna referencia externa a la geometría a verificar, ya que esta es su propia referencia.**

Para el caso de rectitud, nos podemos encontrar dos casos: uno sin indicación de diámetro en la tolerancia, que llamaremos rectitud bidimensional, y un segundo caso, que es con la indicación de diámetro en la tolerancia, que lo denominaremos como rectitud tridimensional.

La rectitud bidimensional es usada básicamente para caras, y la tridimensional se usa para ejes de cuerpos.

### 3.1 Rectitud

#### Rectitud bidimensional

![Indicación de rectitud bidimensional: 0.2](../Imagenes/37-rectitud-bidimensional-indicacion.png)

**El valor de rectitud bidimensional será la menor distancia posible, entre dos líneas paralelas a la construida por regresión, entre las cuales queden contenidos todos los puntos que han intervenido en dicha regresión.**

![Ejemplo de rectitud bidimensional](../Imagenes/39-rectitud-bidimensional.png)

#### Rectitud tridimensional

![Indicación de rectitud tridimensional: Ø 0.2](../Imagenes/38-rectitud-tridimensional-indicacion.png)

**El error de rectitud tridimensional sería el cilindro de menor diámetro con el mismo eje que hemos construido, que contenga todos los centros usados para la construcción del eje.**

![Ejemplo de rectitud tridimensional](../Imagenes/40-rectitud-tridimensional.png)

### 3.2 Planitud

![Indicación de planitud: 0.2](../Imagenes/41-planitud-indicacion.png)

Para el caso de planitud, estamos prácticamente en un caso similar a la rectitud bidimensional, pero ahora sí deberemos tomar puntos en toda la cara acotada, independientemente de la vista en la que se haya acotado. Ahora sí nos interesa evaluar la totalidad de la superficie.

Con puntos de toda la superficie, construiremos un plano por regresión. El error de planitud será la distancia mínima, entre dos planos paralelos al construido por regresión, entre los cuales estén contenidos todos los puntos utilizados en la regresión.

![Planos paralelos al plano de regresión](../Imagenes/42-planitud-planos.png)

![Error de planitud respecto al plano de regresión](../Imagenes/43-planitud-regresion.png)

### 3.3 Redondez

![Indicación de redondez: 0.2](../Imagenes/44-redondez-indicacion.png)

El error de redondez es un parámetro bidimensional. Como en todos los errores de forma elementales, usaremos la misma metodología:

Capturaremos puntos del círculo a evaluar y construiremos un círculo por regresión (o mejor ajuste).

Con centro en el centro del círculo construido, construiremos dos nuevos círculos, uno que pase por el punto más alejado de los usados en la regresión, y otro que pase por el punto más cercano.

El error de redondez será la diferencia de los radios de estas dos circunferencias.

![Error de redondez](../Imagenes/45-redondez.png)

### 3.4 Cilindricidad

![Indicación de cilindricidad: 0.2](../Imagenes/46-cilindricidad-indicacion.png)

Para el caso de cilindricidad, nuevamente volvemos a tratar un parámetro tridimensional. El método de operación es el mismo de todos los errores de forma: construiremos un cilindro por regresión o mejor ajuste, con una serie de puntos del contorno del cilindro, usaremos el eje de este cilindro como referencia de alineación, y ahora respecto a este eje, determinaremos el punto más alejado y el punto más cercano. Manteniendo como eje el determinado en la regresión, construiremos dos cilindros, usando como radios la distancia del punto más alejado y la del punto más cercano. La diferencia de los radios de estos cilindros será nuestro error de cilindricidad.

![Error de cilindricidad, vista en sección](../Imagenes/47-cilindricidad-seccion.png)

![Error de cilindricidad, vista a lo largo del eje](../Imagenes/48-cilindricidad-eje.png)

### 3.5 Otras geometrías

Aunque las estudiadas son las únicas geometrías normalizadas para determinar errores de forma, en algún plano nos podrían querer indicar un error de forma en un cono, esfera, etc. Nosotros lo deberemos interpretar como un error de perfil en superficie. Este tipo de tolerancias serán estudiadas en el próximo capítulo.

---

## 4. Tolerancias de elementos simples o relacionados (errores de perfil)

Este tipo de tolerancias, al igual que las estudiadas en el capítulo anterior, controlan la calidad de una geometría. La diferencia principal radica en el concepto de que los errores de forma controlan geometrías simples (rectas, planos, círculos y cilindros) y siempre respecto a sí mismas, mientras que los errores de perfil pueden controlar cualquier tipo de geometría por compleja que esta sea, y además puede controlarlos respecto a sí mismo, o respecto a referencias externas o a los datums de la pieza. Ya por esta diferencia, podemos distinguir entre dos tipos de errores de perfil: "forma"; "forma y posición". Además, estas dos variantes se combinan con los dos tipos de errores de perfil normalizados: "de sección", "de superficie".

| Símbolo | Significado |
|:---:|---|
| ⌒ | Error de perfil de sección |
| ⌓ | Error de perfil en superficie |

### 4.1 Perfil, "forma"

#### Perfil de sección, "forma"

![Indicación de perfil de sección: 0.2](../Imagenes/49-perfil-seccion-indicacion.png)

Si capturamos puntos en la superficie de nuestra pieza, el error de perfil quedará definido como:

**La distancia mínima entre dos "perfiles" paralelos al perfil nominal, entre los cuales queden contenidos todos los puntos del perfil real de nuestra pieza.**

![Error de perfil de sección](../Imagenes/50-perfil-seccion-forma.png)

#### Perfil de superficie, "forma"

![Indicación de perfil de superficie: 0.2](../Imagenes/51-perfil-superficie-indicacion.png)

Nos seguirá sirviendo la propia definición del error de perfil:

**La distancia mínima entre dos "perfiles" paralelos al perfil nominal, entre los cuales queden contenidos todos los puntos del perfil real de nuestra pieza.**

La única diferencia al de perfil es que, para este caso, no debemos conformarnos únicamente con secciones independientes entre sí, por lo que capturaremos puntos en toda la superficie de la pieza, y los trataremos todos conjuntamente.

![Zona de tolerancia del perfil de superficie](../Imagenes/52-perfil-superficie-zona.png)

![Error de perfil de superficie](../Imagenes/53-perfil-superficie-forma.png)

### 4.2 Perfil, "forma y posición"

#### Perfil de sección, "forma y posición"

![Indicación de perfil de sección con datums: 0.4 A B C](../Imagenes/54-perfil-seccion-posicion-indicacion.png)

#### Perfil de superficie, "forma y posición"

![Indicación de perfil de superficie con datums: 0.4 A B C](../Imagenes/55-perfil-superficie-posicion-indicacion.png)

#### Ejemplos

![Ejemplo de acotación de perfil con dimensiones básicas](../Imagenes/56-perfil-ejemplo-acotacion.png)

En realidad, lo que se está haciendo en esta acotación, a través de dimensiones básicas, es definir un perfil teórico relativo a los datums, por lo tanto, en una posición definida, y la tolerancia nos determina el ancho de tolerancia admisible. Este ancho de tolerancia, si nada nos dice lo contrario, se repartirá simétricamente, es decir, **la máxima desviación admisible será la mitad de la tolerancia indicada.**

En la práctica, nuestra dinámica de actuación será básicamente la de ir trasladando nuestro centro de coordenadas a cada uno de los centros teóricos de nuestros arcos, e iremos capturando puntos en cada arco, extrayendo los radios polares de cada punto.

Anteriormente hemos visto que el ancho de tolerancia es simétrico siempre que no se indique lo contrario. Esto quiere decir que podemos encontrar modos de acotación que "rompan" esta simetría:

![Acotaciones que rompen la simetría de la tolerancia](../Imagenes/57-perfil-tolerancia-no-simetrica.png)

**Tolerancia asimétrica**

| Norma ISO | Norma ASME |
|---|---|
| ⌒ 0.4 UZ [+0.4] A B C | ⌒ 0.4 Ⓤ 0.4 A B C |

![Tolerancia asimétrica](../Imagenes/58-tolerancia-asimetrica.png)

**Tolerancia desplazada**

| Norma ISO | Norma ASME |
|---|---|
| ⌒ 0.4 UZ [-0.3] A B C | ⌒ 0.4 Ⓤ 0.1 A B C |

![Tolerancia desplazada](../Imagenes/59-tolerancia-desplazada.png)

---

## 5. Tolerancias de elementos asociados

Entramos en este capítulo en el estudio de tolerancias que pretenden controlar alguna característica de nuestra pieza, siempre en relación a otra cosa como puede ser otra propia característica de la pieza o los propios datums o referencias de esta. Es un tipo de control que únicamente tiene sentido si es relativo a algo. Por este motivo, **siempre deberá quedar claramente identificado el elemento de referencia** (normalmente a través de letra de Datum).

### 5.1 Tolerancias de orientación

Son tipos de tolerancias que controlan defectos angulares. Debemos recalcar que por más que se trata de controlar defectos angulares, los valores de error que obtendremos son valores lineales. Este hecho hace importantísimo que no perdamos nunca el orden y mantengamos siempre el concepto de cuál es el elemento que comprobamos y cuál es la referencia. **Nunca deberemos invertir este orden, ya que la interpretación de estas tolerancias no cumple la propiedad conmutativa.** No nos dará el mismo resultado el paralelismo de la cara A respecto a la B, que el paralelismo de la cara B respecto a la cara A. Al final de este capítulo veremos un ejemplo de esto.

#### 5.1.1 Paralelismo

![Indicación de paralelismo: 0,1 A](../Imagenes/60-paralelismo-indicacion.png)

Con el error de paralelismo, controlamos dos características de nuestra pieza, que deben ser paralelas, o bien, una característica que debe ser paralela a un datum. También podemos decir que controlamos estas características cuyo ángulo de referencia es de 0º.

Se nos pueden dar varios casos, pero en este curso analizaremos dos de ellos, ya que en el resto de los casos, bastará con aplicar estas mismas metodologías de interpretación.

##### Paralelismo de un plano a datum

**El error de paralelismo será la distancia mínima entre dos planos paralelos al plano datum, entre los cuales queden contenidos todos los puntos del plano a controlar.**

![Paralelismo de un plano a datum](../Imagenes/61-paralelismo-plano.png)

##### Paralelismo de un eje a datum

El error de paralelismo quedará definido por **el cilindro de menor diámetro, paralelo al eje de referencia, que contenga la totalidad del eje a controlar.**

![Paralelismo de un eje a datum](../Imagenes/62-paralelismo-eje.png)

> Estos mismos conceptos que hemos visto en "error de paralelismo", los podemos aplicar en los otros dos errores de orientación. De hecho, lo único que varía de un error a otro es el ángulo de referencia que aplicamos a cada uno de ellos:
>
> | Símbolo | Denominación | Ángulo referencia |
> |:---:|---|---|
> | ∥ | Error de paralelismo | 0º o 180º |
> | ⟂ | Error de perpendicularidad | 90º |
> | ∠ | Error de angularidad | Dimensión básica en plano |
>
> El ángulo siempre se tomará respecto al elemento que es referencia.

#### 5.1.2 Perpendicularidad

![Indicación de perpendicularidad: 0,06 A](../Imagenes/63-perpendicularidad-indicacion.png)

##### Perpendicularidad de un plano a datum

**El error de perpendicularidad será la distancia mínima entre dos planos perpendiculares al plano datum, entre los cuales queden contenidos todos los puntos del plano a controlar.**

![Perpendicularidad de un plano a datum](../Imagenes/64-perpendicularidad-plano.png)

##### Perpendicularidad tridimensional de un eje a datum

**El error de perpendicularidad quedará definido por el cilindro de menor diámetro, perpendicular al plano de referencia, que contenga la totalidad del eje a controlar.**

![Perpendicularidad de un eje a datum](../Imagenes/65-perpendicularidad-eje.png)

#### 5.1.3 Angularidad o inclinación

![Indicación de angularidad: 0,08 A](../Imagenes/66-angularidad-indicacion.png)

##### Angularidad de un plano a datum

Como siempre, daremos como definición un ancho de tolerancia. En este caso, el **error de angularidad será la distancia mínima entre dos planos paralelos entre sí y con un ángulo definido como básico, al plano datum, entre los cuales queden contenidos todos los puntos del plano a controlar.**

![Angularidad de un plano a datum](../Imagenes/67-angularidad-plano.png)

##### Angularidad tridimensional de un eje a datum

El error de angularidad quedará definido por **el cilindro de menor diámetro, con ángulo básico al plano de referencia, que contenga la totalidad del eje a controlar.**

![Angularidad de un eje a datum](../Imagenes/68-angularidad-eje.png)

### 5.2 Tolerancias de localización

Como su nombre indica, estas tolerancias controlan errores en la posición de alguna geometría de la pieza, respecto a las referencias de la pieza o bien respecto a otra geometría de referencia.

#### 5.2.1 Posición o "posición verdadera"

La posición verdadera es uno de los errores de tolerancias geométricas de mayor uso y aplicación. También es en el que más habitualmente se usa la "condición de material" Ⓜ. En este capítulo, veremos cómo debemos aplicar tanto esta tolerancia, como la condición de material.

##### Posición verdadera "simple" en una dirección

![Indicación de posición en una dirección: 0.1 A](../Imagenes/69-posicion-una-direccion.png)

Como siempre, se trata de definir una zona de tolerancia. La posición verdadera "siempre" va asociada a alguna dimensión básica.

##### Posición verdadera "simple" en diámetro

![Indicación de posición en diámetro: Ø 0.1 B C](../Imagenes/70-posicion-diametro.png)

En este caso, la zona de tolerancia que se define es circular y tal y como hemos dicho en el apartado anterior, la posición verdadera "siempre" va asociada a alguna dimensión básica, y en este caso, serán 2, que son las que nos ubicarán el centro del círculo de tolerancia.

##### Posición verdadera en diámetro con condición de material

![Indicación de posición con condición de material: Ø 0.1 M, B M, C M](../Imagenes/71-posicion-condicion-material.png)

Vamos a empezar a trabajar un caso de condición de material. Comenzaremos a aplicarlo en el caso visto en el capítulo anterior, pero variando nuestra lectura real y añadiendo "bonificación" por Máxima condición de material tanto al elemento como a los propios datums de la pieza.

**Ejemplo:**

![Ejemplo de posición con máxima condición de material](../Imagenes/72-posicion-ejemplo-mmc.png)

##### Posición verdadera en rotación

Este es un caso particular de la posición verdadera compuesta, en la que los elementos a verificar forman un círculo:

![Posición verdadera en rotación](../Imagenes/73-posicion-rotacion.png)

#### 5.2.2 Concentricidad / coaxialidad

El error de concentricidad se refiere a la localización del centro de un círculo respecto de otro. Si en lugar de hablar del centro de círculos, hablamos de cilindros o ejes, nuestro concepto cambiará de bidimensional a tridimensional, y también podremos llamarle coaxialidad. Durante nuestra explicación, veremos que en realidad estamos hablando de un caso particular de la posición verdadera, en la cual el datum es un círculo o cilindro, y las dimensiones básicas teóricas de localización del elemento son "cero".

![Indicación de concentricidad: Ø 0.1 A](../Imagenes/74-concentricidad-indicacion.png)

![Ejemplo e interpretación de la coaxialidad](../Imagenes/75-concentricidad-coaxialidad.png)

#### 5.2.3 Simetría

El error de simetría marca una zona de tolerancia en torno a la referencia (simétrica), que debe cumplir la característica. En realidad, la podríamos considerar como un error en posición verdadera simple en una dirección, pero con dimensión básica de 0.

![Indicación de simetría: 0.06 B](../Imagenes/76-simetria-indicacion.png)

![Ejemplo e interpretación de la simetría](../Imagenes/77-simetria-ejemplo.png)

![Evaluación de la simetría de una ranura](../Imagenes/78-simetria-interpretacion.png)

### 5.3 Tolerancias de oscilación

#### Oscilación circular (o de sección)

![Indicación de oscilación circular: 0.05 A-B](../Imagenes/79-oscilacion-circular-indicacion.png)

El error de oscilación nos delimita una zona de tolerancia entre el punto más alto y el más bajo de la característica a verificar, haciendo rotar la pieza por el eje de referencia.

![Ejemplo de oscilación circular](../Imagenes/80-oscilacion-circular.png)

En este caso, deberemos apoyar la pieza por el cilindro A y el cilindro B, de forma que este eje sea nuestra referencia. Por ejemplo, sobre una mesa de planitud, podríamos situar nuestra pieza entre dos bloques en "V" por el cilindro A y el cilindro B.

Si situamos un reloj comparador sobre nuestra pieza, en su tangente máximo, y damos una revolución a la pieza, podremos apreciar en el comparador un punto máximo y otro punto mínimo.

El error de oscilación será la diferencia entre el máximo y el mínimo.

Este error de oscilación, en sentido perpendicular al eje, se le llama **"oscilación radial"**. Si fuera en sentido paralelo al eje, se le llamaría **"oscilación axial"**.

#### Oscilación total (o de superficie)

![Indicación de oscilación total: 0.05 A-B](../Imagenes/81-oscilacion-total-indicacion.png)

La oscilación total nos define lo mismo que la circular, una zona de tolerancia entre el punto más alto y el más bajo de la característica a verificar, haciendo rotar la pieza por el eje de referencia. La diferencia radica en que tal y como hemos visto en la oscilación circular, este parámetro se evalúa de forma independiente en cada sección, mientras que en la oscilación total se realiza de forma global.

![Ejemplo de oscilación total](../Imagenes/82-oscilacion-total.png)

Tal y como vemos en nuestro ejemplo, se trata de evaluar el cilindro central respecto al eje que forman los cilindros A y B. Para la evaluación práctica, usaremos el mismo montaje que hemos usado para la oscilación circular.

![Montaje sobre bloques en V y mesa de planitud](../Imagenes/83-oscilacion-total-montaje.png)

Si situamos un reloj comparador sobre nuestra pieza, en su tangente máxima, realizaremos el siguiente proceso:

1. **"Establecemos el cero"** del comparador y damos una revolución a la pieza, podremos apreciar en el comparador un punto máximo y otro punto mínimo.
2. Moveremos el comparador a otra sección, pero ahora **no debemos establecer un nuevo cero.**
3. Volveremos a obtener un punto máximo y mínimo para esta nueva sección.
4. Deberemos comparar si el máximo de esta sección es mayor que el obtenido hasta ahora. Si fuera así tomaremos este máximo como nuevo máximo y si no, conservaremos el anterior.
5. Deberemos comparar si el mínimo de esta sección es menor que el obtenido hasta ahora. Si fuera así tomaremos este mínimo como nuevo mínimo y si no, conservaremos el anterior.
6. Repetiremos desde el punto 2 al 5, en todas las secciones a verificar a lo largo de la característica que verificamos.
7. Finalmente, obtendremos un único máximo y un único mínimo para toda la pieza.

**La diferencia entre el máximo y el mínimo obtenido será nuestro error de oscilación.**
