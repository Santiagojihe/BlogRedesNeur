---
layout: default
permalink: /trabajo1/
---

# Trabajo 1 – Optimización numérica, metaheurística y combinatoria

**Presentado por:**
<br>Santiago Jimenez Henao
<br>Catalina Arango Sierra
<br>Sara Castano Montoya
<br>Juan Diego Cifuentes

**Profesor:** Juan David Ospina Arango

**Monitor:** Andrés Mauricio Zapata Rincón

Martes 13 de Octubre de 2026

**Universidad Nacional de Colombia**<br>
**Facultad de Minas**<br>
**Redes Neuronales y Algoritmos Bioinspirados - 2026-02**

---

## Tabla de contenido

- Enlace Repositorio Git
- Videos
- Parte 1: Optimización numérica
  - Metodología y Regla de Comparación Justa
  - Resultados de los Experimentos
  - Visualización
  - Discusión
- Fundamentación Matemática Parte 1
  - Función de Rosenbrock
  - Función de Rastrigin
  - Algoritmos utilizados
- Uso de Inteligencia Artificial y Cacería de la Alucinación P1
- Parte 2: Optimización combinatoria
  - Problema
  - Fundamentación Matemática Parte 2
  - Fuentes de información
  - Resultados
  - Estudio del valor de la hora
  - Ruta para el vendedor
  - Uso de Inteligencia Artificial y Cacería de la Alucinación P2
- Referencias

---

## Enlace Repositorio Git

<https://github.com/jucifuenteso/Redes-neuronales-yalgoritmos-bioinspirados/tree/main/Trabajo_1>

---

## Videos

- [Santiago Jimenez Henao](https://drive.google.com/file/d/1cAEot-qNaMo2oGCS1wZtmxoKkx4vw8Tm/view?usp=sharing)
- [Catalina Arango Sierra](https://drive.google.com/file/d/1jtH615NblHxFm6ohqrvfq7ANSbqm5Bvk/view?usp=drivesdk)
- [Sara Castano Montoya](https://drive.google.com/file/d/1gWXkG7i49xTvUYD3ShzZHgscsw7HLJ-v/view?usp=drive_link)
- [Juan Diego Cifuentes](https://drive.google.com/file/d/1ciQNPTjeeMYVVu4BIQVzKwZAZrGtkulV/view?usp=sharing)

---

## Parte 1: Optimización numérica

### Metodología y Regla de Comparación Justa

Se compararon Rosenbrock y Rastrigin en 2D y 3D con cinco métodos: descenso por gradiente de paso fijo, descenso con backtracking, algoritmo genético (GA), enjambre de partículas (PSO) y evolución diferencial (DE). Se ejecutaron 30 corridas por configuración - 20 configuraciones en total - con semillas distintas entre corridas y semillas emparejadas entre métodos para que compartieran los puntos iniciales o las poblaciones iniciales correspondientes.

La métrica de éxito fue $$f(x_{\text{final}}) - f^* \leq 10^{-4}$$ con $$f^* = 0$$ para ambas funciones. El presupuesto por corrida fue de $$50.000\,n$$ evaluaciones equivalentes: 100.000 en 2D y 150.000 en 3D.

Cada algoritmo contabiliza por separado sus llamadas a la función y al gradiente. Para comparar métodos basados en gradiente con métodos de caja negra se usó:

$$\text{evaluaciones equivalentes} = n_f + 2n \cdot n_{\nabla f}.$$

La equivalencia cobra una evaluación de gradiente como $$2n$$ evaluaciones de $$f$$, el costo de aproximarla mediante diferencias centrales en $$n$$ dimensiones. Es una regla conservadora para el gradiente, pues en estos experimentos se dispone de gradientes analíticos y, con diferenciación automática en modo inverso, el costo de un gradiente sería un múltiplo pequeño del costo de $$f$$ (Griewank y Walther, 2008). Por eso también se reportan $$n_f$$ y $$n_{\nabla f}$$ por separado. El backtracking cuenta las evaluaciones de $$f$$ que usa para probar pasos; el descenso de paso fijo no cuenta las evaluaciones de $$f$$ que solo se usan para registrar la curva. La malla de fondo de las animaciones tampoco se contabiliza.

### Resultados de los Experimentos

Las tablas resumen 30 corridas por configuración. Media, desviación estándar (muestral), mejor y peor se refieren al valor final $$f(x_{\text{final}}) - f^*$$. "Eval. f", "Eval. ∇f" y "Eval. equiv." son promedios por corrida hasta que el método se detuvo. "Hasta el umbral" es la mediana, entre las corridas exitosas, de las evaluaciones equivalentes gastadas al cruzar por primera vez el umbral de éxito.

**Tabla 1.1.** *Resultados de la optimización de la función Rosenbrock en dos y tres dimensiones utilizando descenso por gradiente, algoritmos evolutivos, PSO y evolución diferencial*

**Rosenbrock 2D**

| Método | Media | Desv. est. | Mejor | Peor | Éxito (%) | Eval. f | Eval. ∇f | Eval. equiv. | Hasta el umbral |
|---|---|---|---|---|---|---|---|---|---|
| GD paso fijo | 2.47e-10 | 2.17e-10 | 2.92e-11 | 1.20e-09 | 100.0 | 0 | 25 000 | 100 000 | 34 276 |
| GD backtracking | 6.75e-13 | 3.04e-13 | 5.94e-13 | 2.25e-12 | 100.0 | 30 238 | 15 115 | 90 698 | 20 808 |
| GA | 3.88e-04 | 8.49e-04 | 6.40e-08 | 3.61e-03 | 63.3 | 21 344 | 0 | 21 344 | 10 480 |
| PSO | 6.90e-14 | 9.65e-14 | 1.25e-17 | 3.63e-13 | 100.0 | 11 853 | 0 | 11 853 | 1 780 |
| DE | 2.56e-30 | 4.64e-30 | 0 | 1.60e-29 | 100.0 | 6 339 | 0 | 6 339 | 1 120 |

**Rosenbrock 3D**

| Método | Media | Desv. est. | Mejor | Peor | Éxito (%) | Eval. f | Eval. ∇f | Eval. equiv. | Hasta el umbral |
|---|---|---|---|---|---|---|---|---|---|
| GD paso fijo | 8.57e-12 | 1.09e-11 | 1.05e-12 | 6.32e-11 | 100.0 | 0 | 24 906 | 149 437 | 45 306 |
| GD backtracking | 7.33e-13 | 1.32e-14 | 7.11e-13 | 7.55e-13 | 100.0 | 32 853 | 16 422 | 131 387 | 32 102 |
| GA | 1.13e-02 | 1.05e-02 | 1.90e-05 | 3.92e-02 | 6.7 | 149 964 | 0 | 149 964 | 94 668 |
| PSO | 4.63e-11 | 4.70e-11 | 1.39e-12 | 1.96e-10 | 100.0 | 96 330 | 0 | 96 330 | 26 010 |
| DE | 3.43e-03 | 1.88e-02 | 5.24e-25 | 1.03e-01 | 93.3 | 15 246 | 0 | 15 246 | 3 660 |

**Tabla 1.2.** *Resultados de la optimización de la función Rastrigin en dos y tres dimensiones utilizando descenso por gradiente, algoritmos evolutivos, PSO y evolución diferencial*

**Rastrigin 2D**

| Método | Media | Desv. est. | Mejor | Peor | Éxito (%) | Eval. f | Eval. ∇f | Eval. equiv. | Hasta el umbral |
|---|---|---|---|---|---|---|---|---|---|
| GD paso fijo | 14.19 | 9.98 | 0.995 | 40.79 | 0.0 | 0 | 7.7 | 30.7 | — |
| GD backtracking | 11.48 | 8.82 | 0.995 | 31.84 | 0.0 | 71.7 | 31.5 | 197.8 | — |
| GA | 8.39e-09 | 3.89e-08 | 0 | 2.14e-07 | 100.0 | 6 232 | 0 | 6 232 | 994 |
| PSO | 0 | 0 | 0 | 0 | 100.0 | 8 931 | 0 | 8 931 | 2 100 |
| DE | 0 | 0 | 0 | 0 | 100.0 | 7 252 | 0 | 7 252 | 2 120 |

**Rastrigin 3D**

| Método | Media | Desv. est. | Mejor | Peor | Éxito (%) | Eval. f | Eval. ∇f | Eval. equiv. | Hasta el umbral |
|---|---|---|---|---|---|---|---|---|---|
| GD paso fijo | 23.61 | 11.76 | 1.990 | 44.77 | 0.0 | 0 | 8.3 | 49.6 | — |
| GD backtracking | 20.83 | 12.95 | 0.995 | 42.78 | 0.0 | 73.4 | 32.4 | 268.0 | — |
| GA | 2.25e-11 | 9.03e-11 | 0 | 4.86e-10 | 100.0 | 13 166 | 0 | 13 166 | 2 436 |
| PSO | 0 | 0 | 0 | 0 | 100.0 | 15 796 | 0 | 15 796 | 5 010 |
| DE | 0 | 0 | 0 | 0 | 100.0 | 15 466 | 0 | 15 466 | 6 900 |

**Figura 1.1.** *Valor final de cada corrida*

![Valores finales de las 30 corridas para Rosenbrock en 2D y 3D.]({{ "/assets/images/figura-1-1.png" | relative_url }})

**Figura 1.2.** *Valor final de cada corrida*

![Valores finales de las 30 corridas para Rastrigin en 2D y 3D.]({{ "/assets/images/figura-1-2.png" | relative_url }})

**Figura 1.3.** *Convergencia con el mismo presupuesto*

![Convergencia de los métodos para Rosenbrock en 2D y 3D frente a las evaluaciones equivalentes de la función.]({{ "/assets/images/figura-1-3.png" | relative_url }})

**Figura 1.4.** *Convergencia con el mismo presupuesto*

![Convergencia de los métodos para Rastrigin en 2D y 3D frente a las evaluaciones equivalentes de la función.]({{ "/assets/images/figura-1-4.png" | relative_url }})

### Visualización

Cada animación muestra los cinco métodos en 2D avanzando al mismo ritmo de evaluaciones equivalentes. Se anima la corrida 0, sin escogerla.

**Animación 1.1.** *Optimización de Rosenbrock en 2D*

![Animación de los cinco métodos optimizando la función de Rosenbrock en 2D.]({{ "/assets/images/optimizacion_rosenbrock_2d.gif" | relative_url }})

**Animación 1.2.** *Optimización de Rastrigin en 2D*

![Animación de los cinco métodos optimizando la función de Rastrigin en 2D.]({{ "/assets/images/optimizacion_rastrigin_2d.gif" | relative_url }})

### Discusión

**Rosenbrock - un mínimo, pero un valle difícil.** La función tiene un único mínimo global (Rosenbrock, 1960), aunque no es globalmente convexa. Cerca del óptimo es localmente convexa, pero su valle curvo y estrecho produce mal condicionamiento: $$\kappa$$ es aproximadamente 2 508 en 2D y 2 950 en 3D. El gradiente fue muy fiable: ambos descensos tuvieron 100 % de éxito y valores finales muy pequeños. Sin embargo, el paso fijo necesitó una mediana de 34 276 evaluaciones equivalentes en 2D y 45 306 en 3D para cruzar el umbral. El backtracking lo hizo con 20 808 y 32 102, respectivamente.

DE y PSO también alcanzaron el umbral en todas las corridas 2D; sus medianas fueron menores: 1 120 y 1 780 evaluaciones equivalentes. En 3D, PSO tuvo 100 % de éxito y una mediana de 26 010; DE usó 3 660 hasta el umbral, pero falló en 2 de 30 corridas. GA fue menos fiable - 63.3 % de éxito en 2D y 6.7 % en 3D -, mostrando que no todos los métodos heurísticos se adaptan bien al valle estrecho.

**Rastrigin - cuencas bien condicionadas, muchas soluciones locales.** Rastrigin es globalmente no convexa y multimodal, con 121 mínimos locales en 2D y 1 331 en 3D dentro del dominio estudiado. Cada cuenca es aproximadamente redonda y está bien condicionada localmente ($$\kappa \approx 1$$), por lo que el gradiente converge rápido una vez dentro de ella. El problema es llegar a la cuenca correcta: en las 30 corridas principales, ninguno de los descensos alcanzó el umbral; el mínimo local más bajo no global tiene valor cercano a 0.995. Un experimento adicional de 10 000 inicializaciones estimó para el descenso de paso fijo una probabilidad de éxito de 0.94 % en 2D y 0.09 % en 3D. En cambio, GA, PSO y DE lograron 100 % de éxito en ambas dimensiones, con medianas de 994–2 120 evaluaciones equivalentes en 2D y 2 436–6 900 en 3D.

**Balance.** El gradiente aportó precisión y confiabilidad en el caso de un único mínimo, pero pagó el costo del condicionamiento de Rosenbrock y no escapó de los mínimos locales de Rastrigin. Los heurísticos aportaron exploración global y fueron más eficientes en estas pruebas, sobre todo en Rastrigin; a cambio, su éxito no es garantizado, como muestran los resultados de DE y GA en Rosenbrock 3D. La comparación también depende del precio atribuido al gradiente: si se contara cada gradiente como una sola evaluación de $$f$$, en Rosenbrock 3D el paso fijo superaría a PSO, aunque DE seguiría usando menos evaluaciones para cruzar el umbral.

---

## Fundamentación Matemática Parte 1

### Función de Rosenbrock

Rosenbrock (1960) planteó esta función, conocida también como función del valle o del plátano, para poner a prueba métodos de optimización. Su dificultad está en la forma: llegar al valle parabólico es fácil, pero avanzar por él hasta el mínimo es lento porque es largo, estrecho y casi plano.

En dos dimensiones se escribe

$$f(x, y) = (a - x)^2 + b(y - x^2)^2,$$

con mínimo global en $$(a, a^2)$$, donde $$f = 0$$. Se usan los valores habituales $$a = 1$$ y $$b = 100$$. Para $$n$$ dimensiones implementamos la forma encadenada (Shang y Qiu, 2006):

$$f(\mathbf{x}) = \sum_{i=1}^{n-1} \left[ 100\,(x_{i+1} - x_i^2)^2 + (1 - x_i)^2 \right], \qquad x_i \in [-2.048,\ 2.048],$$

cuyo mínimo global es $$\mathbf{x}^* = (1, \ldots, 1)$$. Para $$n$$ entre 4 y 30 esta forma tiene además un mínimo local (Shang y Qiu, 2006); nuestros experimentos solo usan $$n = 2$$ y $$n = 3$$.

### Función de Rastrigin

La función de Rastrigin se atribuye a Rastrigin (1974), en su versión de dos variables, y su forma para $$n$$ variables se difundió como problema de prueba con trabajos como el de Mühlenbein et al. (1991). Combina un paraboloide con un término coseno que crea una rejilla de mínimos locales, por lo que sirve para evaluar la capacidad de un método de escapar de ellos. Está definida por

$$f(\mathbf{x}) = An + \sum_{i=1}^{n} \left[ x_i^2 - A\cos(2\pi x_i) \right], \qquad x_i \in [-5.12,\ 5.12],$$

con $$A = 10$$. El mínimo global es $$\mathbf{x}^* = \mathbf{0}$$, con $$f(\mathbf{x}^*) = 0$$. Dentro del dominio, el máximo se alcanza en $$x_i = \pm 4.52299366\ldots$$ y vale aproximadamente $$40.353\,n$$ (80.707 en 2D y 121.060 en 3D).

### Algoritmos utilizados

Todos resuelven $$\min f(\mathbf{x})$$ con $$\mathbf{x} \in D = [l, u]^n$$. En lo que sigue, $$\Pi_D$$ denota la proyección (recorte) sobre $$D$$ y $$m = 20n$$ es el tamaño de población de los tres métodos heurísticos. Los valores de los parámetros son los de `config.yaml` en el repositorio.

#### Descenso por gradiente con paso fijo

Desde un punto inicial uniforme en $$D$$, avanza en la dirección contraria al gradiente con un paso constante (Ospina Arango y Zapata Rincón, 2026a):

$$\mathbf{x}_{k+1} = \Pi_D\!\left( \mathbf{x}_k - \alpha \nabla f(\mathbf{x}_k) \right),$$

con $$\alpha = 10^{-3}$$ para Rosenbrock y $$\alpha = 2.5 \times 10^{-3}$$ para Rastrigin. Se detiene cuando la norma del gradiente proyectado cumple

$$\frac{1}{\alpha} \left\Vert \mathbf{x}_{k+1} - \mathbf{x}_k \right\Vert_2 < 10^{-6}$$

o cuando se agota el presupuesto.

#### Descenso por gradiente con backtracking

Usa la misma dirección, pero escoge el paso $$\alpha_k$$ reduciéndolo por un factor $$\beta$$ hasta cumplir la condición de Armijo sobre el paso proyectado (Ospina Arango y Zapata Rincón, 2026a):

$$\mathbf{x}^{+}(\alpha) = \Pi_D\!\left( \mathbf{x}_k - \alpha \nabla f(\mathbf{x}_k) \right),$$

$$f\!\left(\mathbf{x}^{+}(\alpha)\right) \le f(\mathbf{x}_k) + c_1 \nabla f(\mathbf{x}_k)^{\top} \left( \mathbf{x}^{+}(\alpha) - \mathbf{x}_k \right),$$

con $$c_1 = 10^{-4}$$ y $$\beta = 0.5$$. Cada iteración empieza probando $$\alpha = \min(1,\ \alpha_{k-1}/\beta)$$ y, mientras la condición no se cumpla, hace $$\alpha \leftarrow \beta\alpha$$.

#### Algoritmo genético con codificación real (GA)

1. **Selección por torneo.** Cada padre es el mejor de 3 individuos tomados al azar.
2. **Cruce BLX-$$\alpha$$** (Eshelman y Schaffer, 1993), con probabilidad $$0.9$$ y $$\alpha = 0.5$$. Dados los padres $$\mathbf{p}$$ y $$\mathbf{q}$$, cada componente del hijo $$\mathbf{h}$$ se sortea como

   $$h_j \sim U\!\left( \min(p_j, q_j) - \alpha d_j,\ \max(p_j, q_j) + \alpha d_j \right), \qquad d_j = \vert p_j - q_j \vert .$$

   Si no hay cruce, $$\mathbf{h} = \mathbf{p}$$.
3. **Mutación gaussiana**, componente a componente con probabilidad $$p_m = 0.2$$:

   $$h_j \leftarrow \Pi_D\!\left( h_j + b_j \varepsilon_j \right), \qquad b_j \sim \text{Bernoulli}(p_m), \quad \varepsilon_j \sim \mathcal{N}\!\left(0,\ (0.1\,(u - l))^2\right).$$

4. **Elitismo.** La nueva población está formada por el $$10\,\%$$ mejor de la anterior más los hijos.

#### Optimización por enjambre de partículas (PSO)

Cada partícula $$i$$ tiene posición $$\mathbf{x}_i$$, velocidad $$\mathbf{v}_i$$ y recuerda su mejor posición $$\mathbf{b}_i$$; el enjambre recuerda la mejor posición global $$\mathbf{g}$$ (Ospina Arango y Zapata Rincón, 2026b):

$$\mathbf{v}_i^{t+1} = \text{clip}\!\left( w\,\mathbf{v}_i^{t} + c_1\,\mathbf{r}_1 \odot (\mathbf{b}_i - \mathbf{x}_i^{t}) + c_2\,\mathbf{r}_2 \odot (\mathbf{g} - \mathbf{x}_i^{t}),\ -v_{\max},\ v_{\max} \right),$$

$$\mathbf{x}_i^{t+1} = \Pi_D\!\left( \mathbf{x}_i^{t} + \mathbf{v}_i^{t+1} \right),$$

donde $$\mathbf{r}_1, \mathbf{r}_2 \sim U(0,1)^n$$, $$\odot$$ es el producto componente a componente, $$w = 0.729$$, $$c_1 = c_2 = 1.494$$ (Clerc y Kennedy, 2002) y $$v_{\max} = 0.5\,(u - l)/2$$. Si una componente se sale de $$D$$, se ubica en el borde y su velocidad se pone en cero.

#### Evolución diferencial (DE/rand/1/bin)

Para cada individuo $$\mathbf{x}_i$$ (Storn y Price, 1997):

- **Mutación**, con índices $$r_1, r_2, r_3$$ distintos entre sí y de $$i$$, y $$F = 0.5$$:

  $$\mathbf{v}_i = \Pi_D\!\left( \mathbf{x}_{r_1} + F\,(\mathbf{x}_{r_2} - \mathbf{x}_{r_3}) \right).$$

- **Cruce binomial**, con $$CR = 0.9$$ y $$j_{\text{rand}}$$ una componente escogida al azar:

  $$u_{ij} = \begin{cases} v_{ij} & \text{si } \text{rand}_j < CR \text{ o } j = j_{\text{rand}}, \\ x_{ij} & \text{en otro caso.} \end{cases}$$

- **Selección** uno a uno:

  $$\mathbf{x}_i \leftarrow \begin{cases} \mathbf{u}_i & \text{si } f(\mathbf{u}_i) \le f(\mathbf{x}_i), \\ \mathbf{x}_i & \text{en otro caso.} \end{cases}$$

#### Criterio de parada de los métodos heurísticos

GA, PSO y DE se detienen cuando el mejor valor no mejora más de $$10^{-10}$$ durante 100 generaciones seguidas, o cuando se agota el presupuesto.

---

## Uso de Inteligencia Artificial y Cacería de la Alucinación P1

### Prompt A

> "Lee estos archivos y analízalos para las siguientes instrucciones que te daré (*Material de estudio de la clase*)
> Ahora debes hacer los siguiente 1.considera de la siguientes funciones las 2 mas facil y óptima a trabajar:
> -Función de Rosenbrock
> -Función de Rastrigin
> -Función de Schwefel
> -Función de Griewank
> -Función de Goldstein-Price
> -Función de las seis jorobas de camello
>
> Ahora continua con los siguientes puntos y reglas a trabajar:
> 2. Optimicen las funciones en dos y tres dimensiones con descenso por gradiente partiendo de una condición inicial aleatoria.
> 3. Optimicen las mismas funciones con algoritmos evolutivos, optimización por enjambre de partículas (PSO) y evolución diferencial.
> 4. Representen con un GIF animado o un video el proceso de optimización del descenso por gradiente y de al menos uno de los métodos heurísticos.
>
> Regla de comparación justa
>
> Para comparar métodos deben contar las evaluaciones de forma explícita y justificada:
> -Reporten por separado el número de evaluaciones de f y el número de evaluaciones de f.
> -Propongan y justifiquen una equivalencia entre ambas. Por ejemplo, aproximar el gradiente por diferencias centrales cuesta 2n evaluaciones de f en dimensión n.
> -Hagan varias corridas independientes (al menos 30 por configuración) y reporten estadísticas: media, desviación estándar, mejor y peor valor, y la tasa de éxito con un umbral que ustedes definan.
>
> Discusión
> ¿Qué aportaron los métodos de descenso por gradiente y qué aportaron los métodos heurísticos? Respondan con base en el valor final de la función objetivo y el número de evaluaciones, apoyándose en la geometría de cada función (convexidad local, número de mínimos locales, condicionamiento).
>
> Todo esto haz que quede en la carpeta llamada Parte1"

A partir de este prompt, la IA generó el código de la Parte 1, corrió el experimento de 30 corridas, produjo las figuras y los GIF, y redactó un borrador del informe con su lista de referencias (`Trabajo_1/Parte1/README_P1.md` en el repositorio).

### Prompt B

> «Pasame las citas y referencias que hayas usado para realizar esto en normas apa 7»

### Prompt C

> «laas que dicen Doi.org no llevan a ninguna parte»

### Prompt D

> «en base a lo que hiciste del archivo parte 1 , resuelve esto:» seguido del enunciado del punto 5.

### Hallazgo: una cita que no respalda la afirmación

**Prompts.** El A para el informe, el B para la lista de referencias, el C para revisar los DOI y el D para hacer la cacería.

**Qué hizo la IA.** En el borrador de `README_P1.md` afirmó que Rosenbrock tiene un solo mínimo para $$n = 2$$ y $$n = 3$$, y le atribuyó esa afirmación a Kok y Sandrock (2009). Al pedirle las referencias, reconoció que había citado de memoria, sin abrir los artículos.

**Cómo lo sospechamos.** Al probar los enlaces DOI dudamos de la bibliografía. Los DOI sí resolvían, pero eso solo demuestra que el artículo existe, no que diga lo que se le atribuye.

**Evidencia.** El resumen de Kok y Sandrock (2009) se puede leer en el [repositorio de la Universidad de Pretoria](https://repository.up.ac.za/handle/2263/13845). Analiza dos variantes de la función extendida y no establece el resultado para $$n = 3$$ que se le había atribuido. La fuente que corresponde para el número de mínimos de la forma encadenada es [Shang y Qiu (2006)](https://doi.org/10.1162/evco.2006.14.1.119).

**Corrección.** Se eliminó la atribución a Kok y Sandrock para $$n = 2$$ y $$n = 3$$, y en este informe se cita a Shang y Qiu (2006) (sección *Función de Rosenbrock*). El borrador `README_P1.md` se conserva en el repositorio del código tal como se ejecutó.

**Lección aprendida.** Verificar una cita tiene dos pasos: comprobar que la fuente existe y comprobar, leyéndola, que dice lo que se le atribuye. El primero se puede automatizar; el segundo lo debe hacer quien firma el informe.

---

## Parte 2: Optimización combinatoria

### Problema

Un vendedor debe recorrer las 47 capitales de provincia de la España peninsular (se excluyen Palma, Las Palmas de Gran Canaria y Santa Cruz de Tenerife por ser insulares, y Ceuta y Melilla por no ser provincias ni accesibles por carretera desde la península). El recorrido es cerrado: el vendedor vuelve a la ciudad de salida.

### Retos

- Encuentren el orden óptimo del recorrido usando colonias de hormigas y algoritmos genéticos.
- El costo de desplazamiento, teniendo en cuenta: valor de la hora, costo de peajes y costo del combustible.

Esta parte del trabajo compara dos metaheurísticas de naturaleza muy distinta sobre el mismo problema combinatorio: colonia de hormigas (ACO) y algoritmo genético (GA).

### Fundamentación Matemática Parte 2

Sea un conjunto de N = 47 ciudades, indexadas por i = 1, ..., N. El objetivo es encontrar el recorrido cerrado que visita cada ciudad exactamente una vez y regresa a la ciudad de origen, minimizando el costo total del viaje.

Una solución se representa como una permutación $$\pi = (\pi_0, \pi_1, \ldots, \pi_{N-1})$$, donde $$\pi_i \in \lbrace 1, \ldots, N \rbrace$$.

El costo de ir de la ciudad $$i$$ a la ciudad $$j$$ es:

$$C_{i,j} = \underbrace{v_h \cdot t_{i,j}}_{\text{tiempo}} + \underbrace{p_{i,j}}_{\text{peaje}} + \underbrace{\frac{d_{ij}}{100} \cdot \gamma \cdot \rho_c}_{\text{combustible}}$$

- $$v_h$$: valor de la hora del vendedor (EUR/h).
- $$t_{ij}$$: tiempo de viaje por carretera entre i y j (h).
- $$p_{ij}$$: costo de peaje en el trayecto por carretera entre i y j (EUR).
- $$d_{ij}$$: distancia por carretera entre i y j (km).
- $$\gamma$$ (gamma): consumo homologado del vehículo elegido (L/100 km).
- $$\rho_c$$: precio del combustible (EUR/L).

#### Metodología: colonia de hormigas (ACO)

Ant System clásico (Dorigo et al., 1996), implementado a partir del material de clase (Ospina Arango, 2020, 2026a). En cada iteración, cada una de las hormigas construye una ruta completa visitando las 47 ciudades sin repetir, eligiendo la siguiente ciudad de forma probabilística.

El atractivo de ir de la ciudad i a la j es el inverso de su costo:

$$\eta_{i,j} = \frac{1}{C_{i,j}}$$

**Probabilidad de transición.** Estando en la ciudad i, la hormiga k elige la siguiente ciudad j (no visitada) con probabilidad:

$$p_{i,j}^{k} = \frac{\tau_{ij}^{\alpha} \cdot \eta_{ij}^{\beta}}{\sum_{l \in \text{no visitadas}} \tau_{il}^{\alpha} \cdot \eta_{il}^{\beta}}$$

donde $$\tau_{ij}$$ es la feromona acumulada en el arco (i, j), $$\alpha$$ pondera la importancia de la feromona y $$\beta$$ la del atractivo.

**Actualización de feromona:**

$$\tau_{i,j} \leftarrow (1 - \rho)\,\tau_{i,j} + \sum_{k=1}^{m} \Delta\tau_{i,j}^{k}, \qquad \Delta\tau_{i,j}^{k} = \frac{Q}{L_K}$$

donde $$\rho$$ es la tasa de evaporación, $$L_K$$ es el costo total de la ruta de la hormiga k, y Q es una constante de depósito.

Hiperparámetros: ver Tabla 2.2.

#### Metodología: algoritmo genético (GA)

**1. Planteamiento del problema**

El objetivo es encontrar la ruta cerrada de costo mínimo que visite exactamente una vez N = 47 ciudades (capitales provinciales peninsulares) y regrese al punto de origen. Dado que es un problema simétrico ($$c_{ij} = c_{ji}$$ y $$c_{ii} = 0$$), el número de rutas posibles es $$(N-1)!$$, lo cual resulta inviable de resolver mediante fuerza bruta.

**2. Función de costo**

El costo de ir de la ciudad i a la ciudad j combina tres variables: tiempo de viaje, peajes y consumo de combustible:

$$C_{i,j} = v_h \cdot t_{i,j} + p_{i,j} + \frac{d_{ij}}{100} \cdot \gamma \cdot \rho_c$$

Donde:

- `t_ij`: Tiempo de viaje entre i y j en horas.
- `p_ij`: Costo de peajes entre i y j en euros.
- `d_ij`: Distancia por carretera entre i y j en kilómetros.
- `valor_hora`: Costo de oportunidad del tiempo en EUR/hora.
- `consumo`: Litros consumidos por cada 100 km.
- `precio_combustible`: Costo del combustible en EUR/litro.

**Costo Total del Recorrido π**

$$C(\pi) = \sum_{i=0}^{N-2} c_{\pi_i,\,\pi_{i+1}} + c_{\pi_{N-1},\,\pi_0}$$

**3. Operadores del algoritmo genético**

*Concepto.* Siguiendo el material de clase (Ospina Arango, 2026b), mantiene una población de soluciones representadas como permutaciones de longitud N. Aplica operadores adaptados que garantizan recorridos válidos sin repetir ni omitir ciudades.

*Componentes principales:*

- **Codificación y Evaluación:** Representación mediante permutaciones de las 47 ciudades. La aptitud del individuo es su costo total C(π).
- **Selección por torneo:** se toma al azar un conjunto $$S$$ de $$k = 3$$ rutas y es progenitor la de menor costo:

  $$\pi^{\text{padre}} = \arg\min_{\pi \in S} C(\pi).$$

- **Cruce de orden (OX)**, con probabilidad $$0.9$$: se sortean dos cortes $$a \le b$$, se copia el tramo del padre $$\pi^P$$ y las posiciones restantes se llenan, de izquierda a derecha, con las ciudades que faltan en el orden en que aparecen en la madre $$\pi^M$$:

  $$h_t = \pi^P_t \quad (a \le t < b), \qquad (h_t)_{t \notin [a, b)} = \pi^M \setminus \lbrace \pi^P_a, \ldots, \pi^P_{b-1} \rbrace .$$

- **Mutación por intercambio (swap)**, con probabilidad $$p_m = 0.2$$: se sortean dos posiciones $$r, s$$ y

  $$h_r \leftrightarrow h_s.$$

- **Elitismo:** las $$e = \text{round}(0.1 \cdot 150) = 15$$ mejores rutas pasan sin cambios a la siguiente generación.

**4. Criterio de Parada y Reporte**

Ambos algoritmos ejecutan un número prefijado de iteraciones o generaciones $$n_{iter}/n_{generaciones}$$. La solución reportada corresponde al mejor recorrido global registrado durante el proceso, desglosado en:

- Costo total C(π).
- Desglose individual de costos por tiempo, peajes y combustible.

### Fuentes de información

Para construir la matriz de costos se usaron Nominatim (OpenStreetMap contributors, 2026) para las coordenadas, la Table API de OSRM (Project OSRM, s. f.) para tiempos y distancias por carretera y HERE Routing API v8 (HERE Technologies, 2026) para los peajes. Las matrices se simetrizan promediando los dos sentidos de cada trayecto (tiempos y distancias) o consultando un solo sentido (peajes). El procedimiento está en `get_data.py`.

**Tabla 2.1.** *Fuentes de información utilizadas para la construcción de la matriz de costos.*

| Datos | Fuente | Fecha de consulta |
|---|---|---|
| Coordenadas de las 47 capitales | Nominatim (OpenStreetMap) | 10 de octubre de 2026 |
| Tiempo y distancia por carretera entre ciudades | OSRM Table API (router.project-osrm.org) | 11 de octubre de 2026 |
| Costo de peajes por trayecto | HERE Routing API v8 | 11 de octubre de 2026 |

*Fuente: Elaboración propia a partir de las APIs de Nominatim, OSRM y HERE Routing.*

### Vehículo, precio del combustible y valor de la hora

**Tabla 2.1b.** *Parámetros económicos usados en todas las ejecuciones (`Trabajo_1/Parte2/config.yaml`).*

| Parámetro | Valor | Referencia |
|---|---|---|
| Vehículo | Dacia Duster 1.3 TCe 130 CV 4x2 (2019–2024), gasolina | Vehículo de referencia para el consumo usado |
| Consumo mixto $$\gamma$$ | 6,5 L/100 km | [Ficha técnica en ZePerfs](https://zeperfs.com/es/fiche9715-dacia-duster-ii-1-3-tce.htm) (ZePerfs, s. f.) |
| Precio del combustible $$\rho_c$$ | 1,75 EUR/L (gasolina 95) | La media nacional fue de 1,785 EUR/L el 9 de octubre ([Demócrata, 2026a](https://www.democrata.es/economia/precio-gasolina-hoy-9-octubre-2026/)) y de 1,731 EUR/L el 30 de octubre de 2026 ([Demócrata, 2026b](https://www.democrata.es/economia/precio-gasolina-hoy-30-octubre-2026/)) |
| Valor de la hora $$v_h$$ | 20 EUR/h | Supuesto, contrastado con datos del INE (2026) en el estudio del valor de la hora |

**Tabla 2.2.** *Hiperparámetros configurados para el algoritmo de Colonia de Hormigas (ACO).*

| Parámetro | Símbolo | Valor |
|---|---|---|
| Número de hormigas | m | 47 |
| Iteraciones | — | 300 |
| Peso de feromona | α | 1 |
| Peso de atractivo | β | 2 |
| Tasa de evaporación | ρ | 0,1 |
| Constante de depósito | Q | 1 |
| Feromona inicial | τ₀ | 1 |
| Semilla | — | 1983 |

*Fuente: Elaboración propia.*

En la tabla 2.2 se muestra la configuración de los parámetros clave para el algoritmo basado en hormigas. Se estableció una cantidad de hormigas equivalente al número de ciudades y una evaporación moderada para equilibrar la exploración y la explotación de las rutas.

**Tabla 2.3.** *Hiperparámetros configurados para el Algoritmo Genético (GA).*

| Parámetro | Valor |
|---|---|
| Tamaño de población | 150 |
| Generaciones | 400 |
| Probabilidad de cruce | 0,9 |
| Probabilidad de mutación | 0,2 |
| Fracción de élite | 0,1 |
| Tamaño de torneo | 3 |
| Semilla | 1983 |

*Fuente: Elaboración propia.*

En la tabla 2.3 se presentan los parámetros configurados para el algoritmo genético. Los dos algoritmos no tienen el mismo presupuesto: ACO evalúa 14 100 rutas (47 hormigas × 300 iteraciones) y GA evalúa 54 150 rutas nuevas (150 iniciales + 135 hijos × 400 generaciones).

### Resultados

**Tabla 2.4.** *Resultados comparativos de optimización para los algoritmos ACO y GA (semilla 1983).*

| Método | Costo total (EUR) | Horas totales | Costo tiempo (EUR) | Costo peajes (EUR) | Km totales | Costo combustible (EUR) |
|---|---|---|---|---|---|---|
| ACO | 2491,51 | 83,6 | 1672 | 61,46 | 6664,2 | 758,05 |
| GA | 3274,27 | 106,1 | 2121,8 | 167,9 | 8655,6 | 984,57 |

*Fuente: Elaboración propia a partir de las corridas del algoritmo.*

En la tabla 2.4 se compara el desempeño final de ambos algoritmos evaluando costo total, horas, peajes, kilómetros y costo de combustible. Como se observa, ACO superó claramente al GA, encontrando una ruta significativamente más económica (2.491,51 EUR frente a 3.274,27 EUR de GA), recorriendo menos distancia (6.664,2 km frente a 8.655,6 km) y requiriendo menor tiempo de viaje (83,6 horas frente a 106,1 horas).

**Figura 2.1.** *Curvas de convergencia del costo mínimo encontrado por iteración o generación para ACO y GA.*

![Curvas de convergencia del costo mínimo encontrado por ACO y GA.]({{ "/assets/images/figura-2-1.png" | relative_url }})

*Fuente: Elaboración propia.*

La figura muestra el mejor costo encontrado hasta cada iteración o generación, sobre las mismas 47 ciudades. ACO converge antes y a un valor más bajo (deja de mejorar hacia la iteración 130), mientras que GA mejora de forma más gradual y se estanca hacia la generación 275, a pesar de tener 100 generaciones más (400 frente a 300) y de evaluar casi cuatro veces más rutas.

Estos resultados corresponden a una corrida por algoritmo (semilla 1983). Como ambos métodos son estocásticos, la diferencia observada es válida para esta ejecución y no permite, por sí sola, estimar la variabilidad entre semillas.

**Figura 2.2.** *Mejor ruta obtenida mediante la colonia de hormigas (ACO) a través de las capitales peninsulares de España.*

![Mejor ruta encontrada por ACO a través de las capitales peninsulares de España.]({{ "/assets/images/figura-2-2.png" | relative_url }})

*Fuente: Elaboración propia.*

La figura muestra el recorrido cerrado sobre las 47 capitales en el plano longitud–latitud. En general la ruta conecta capitales vecinas, aunque conserva al menos un cruce en el norte y algunos tramos largos (por ejemplo, Girona–Valencia, de 442 km), por lo que no hay garantía de que sea la ruta óptima.

**Figura 2.3.** *Mejor ruta obtenida mediante el algoritmo genético (GA) a través de las capitales peninsulares de España.*

![Mejor ruta encontrada por el algoritmo genético a través de las capitales peninsulares de España.]({{ "/assets/images/figura-2-3.png" | relative_url }})

*Fuente: Elaboración propia.*

En esta figura se observa la mejor ruta hallada por el algoritmo genético. A diferencia de la ruta de ACO, aquí se notan varios cruces de líneas; un segmento que se cruza a sí mismo casi siempre se puede acortar intercambiando el orden de visita. Esto es consistente con que el GA no haya alcanzado el desempeño del ACO.

### Estudio del valor de la hora

El valor de la hora es el parámetro que más pesa en la función de costo: con 20 EUR/h, el tiempo representa el 67 % del costo de la ruta de ACO. Como referencia, en el segundo trimestre de 2026 el coste laboral en España fue de **22,32 EUR por hora pagada** y de **26,18 EUR por hora efectiva** ([INE, 2026](https://www.ine.es/dyngs/Prensa/es/ETCL2T26.htm)). Son promedios de toda la economía y miden el costo para la empresa, no el salario de un vendedor, pero sirven para acotar el parámetro. Los 20 EUR/h usados quedan por debajo de ambos, así que son un valor conservador.

Para medir la sensibilidad, recalculamos el costo de las dos rutas ya obtenidas con distintos valores de $$v_h$$.

**Tabla 2.5.** *Sensibilidad del costo de las rutas obtenidas al valor de la hora.*

| Valor de la hora (EUR/h) | Costo ruta ACO (EUR) | Peso del tiempo en ACO | Costo ruta GA (EUR) | Diferencia GA − ACO (EUR) |
|---|---|---|---|---|
| 10,00 | 1.655,51 | 50 % | 2.213,37 | 557,86 |
| 15,00 | 2.073,51 | 60 % | 2.743,82 | 670,31 |
| 20,00 (usado) | 2.491,51 | 67 % | 3.274,27 | 782,76 |
| 22,32 (INE, hora pagada) | 2.685,46 | 69 % | 3.520,40 | 834,94 |
| 26,18 (INE, hora efectiva) | 3.008,16 | 73 % | 3.929,91 | 921,75 |
| 30,00 | 3.327,51 | 75 % | 4.335,17 | 1.007,66 |

*Fuente: Elaboración propia. Rutas fijas (semilla 1983); no se volvió a optimizar para cada valor.*

Cada euro adicional por hora encarece la ruta de ACO en 83,60 EUR y la de GA en 106,09 EUR. La ruta de ACO tiene menos horas y también menor costo de peajes más combustible, por lo que es la más barata de las dos para **cualquier** valor de la hora no negativo: la elección entre ellas no depende de este supuesto. Lo que sí podría cambiar al volver a optimizar con otro $$v_h$$ es el orden óptimo de visita.

### Ruta para el vendedor

**Recomendamos entregarle al vendedor la ruta encontrada por ACO**: es la de menor costo de las dos, con **2.491,51 EUR, 6.664,2 km, 83,6 horas de conducción y 61,46 EUR en peajes**. Sale de Madrid hacia Toledo y regresa a Madrid desde Guadalajara. Al ser un circuito cerrado, puede empezar en cualquier otra capital o recorrerlo en sentido contrario con el mismo costo.

**Tabla 2.6.** *Ruta a seguir, tramo por tramo.*

| # | Desde | Hasta | km | Horas | Peaje (EUR) | Costo (EUR) |
|---:|---|---|---:|---:|---:|---:|
| 1 | Madrid | Toledo | 74,3 | 1,04 | 0,00 | 29,25 |
| 2 | Toledo | Ciudad Real | 122,7 | 1,70 | 0,00 | 47,96 |
| 3 | Ciudad Real | Albacete | 215,0 | 2,43 | 0,00 | 73,06 |
| 4 | Albacete | Murcia | 153,8 | 1,87 | 0,00 | 54,89 |
| 5 | Murcia | Alicante | 89,2 | 1,16 | 0,00 | 33,35 |
| 6 | Alicante | Almería | 276,5 | 3,03 | 0,00 | 92,05 |
| 7 | Almería | Granada | 166,0 | 2,01 | 0,00 | 59,08 |
| 8 | Granada | Jaén | 94,6 | 1,16 | 0,00 | 33,96 |
| 9 | Jaén | Córdoba | 116,3 | 1,54 | 0,00 | 44,03 |
| 10 | Córdoba | Málaga | 160,9 | 2,00 | 4,30 | 62,60 |
| 11 | Málaga | Cádiz | 238,6 | 2,98 | 12,00 | 98,74 |
| 12 | Cádiz | Sevilla | 122,8 | 1,53 | 0,00 | 44,57 |
| 13 | Sevilla | Huelva | 91,1 | 1,08 | 0,00 | 31,96 |
| 14 | Huelva | Badajoz | 234,4 | 3,18 | 0,00 | 90,26 |
| 15 | Badajoz | Cáceres | 92,2 | 1,38 | 0,00 | 38,09 |
| 16 | Cáceres | Salamanca | 201,4 | 2,35 | 0,00 | 69,91 |
| 17 | Salamanca | Ávila | 112,5 | 1,36 | 0,00 | 40,00 |
| 18 | Ávila | Segovia | 68,8 | 1,00 | 7,25 | 35,08 |
| 19 | Segovia | Valladolid | 112,6 | 1,34 | 0,00 | 39,61 |
| 20 | Valladolid | Palencia | 56,8 | 0,84 | 0,00 | 23,26 |
| 21 | Palencia | Burgos | 92,4 | 1,15 | 0,00 | 33,51 |
| 22 | Burgos | Vitoria-Gasteiz | 116,6 | 1,40 | 0,00 | 41,26 |
| 23 | Vitoria-Gasteiz | Logroño | 63,2 | 1,12 | 0,00 | 29,59 |
| 24 | Logroño | Pamplona | 85,2 | 1,06 | 0,00 | 30,89 |
| 25 | Pamplona | San Sebastián | 83,1 | 1,10 | 2,65 | 34,10 |
| 26 | San Sebastián | Bilbao | 100,6 | 1,28 | 15,36 | 52,40 |
| 27 | Bilbao | Santander | 99,6 | 1,30 | 1,55 | 38,88 |
| 28 | Santander | Oviedo | 198,0 | 2,28 | 0,00 | 68,12 |
| 29 | Oviedo | A Coruña | 286,0 | 3,20 | 2,45 | 98,98 |
| 30 | A Coruña | Lugo | 96,2 | 1,15 | 2,45 | 36,39 |
| 31 | Lugo | Ourense | 89,2 | 1,12 | 0,00 | 32,55 |
| 32 | Ourense | Pontevedra | 93,6 | 1,27 | 0,00 | 36,05 |
| 33 | Pontevedra | Zamora | 351,2 | 4,38 | 0,00 | 127,55 |
| 34 | Zamora | León | 142,1 | 1,72 | 0,00 | 50,56 |
| 35 | León | Soria | 313,2 | 4,00 | 0,00 | 115,63 |
| 36 | Soria | Zaragoza | 161,8 | 2,26 | 0,00 | 63,60 |
| 37 | Zaragoza | Huesca | 74,8 | 1,09 | 0,00 | 30,31 |
| 38 | Huesca | Lleida | 115,4 | 1,43 | 0,00 | 41,73 |
| 39 | Lleida | Tarragona | 97,2 | 1,19 | 0,00 | 34,86 |
| 40 | Tarragona | Barcelona | 96,8 | 1,31 | 13,45 | 50,66 |
| 41 | Barcelona | Girona | 102,4 | 1,31 | 0,00 | 37,85 |
| 42 | Girona | Valencia | 442,4 | 4,92 | 0,00 | 148,72 |
| 43 | Valencia | Castellón de la Plana | 76,4 | 0,98 | 0,00 | 28,29 |
| 44 | Castellón de la Plana | Teruel | 143,4 | 1,86 | 0,00 | 53,51 |
| 45 | Teruel | Cuenca | 147,0 | 1,86 | 0,00 | 53,92 |
| 46 | Cuenca | Guadalajara | 136,9 | 2,05 | 0,00 | 56,57 |
| 47 | Guadalajara | Madrid | 59,0 | 0,83 | 0,00 | 23,31 |
| | | **Total** | **6664,2** | **83,60** | **61,46** | **2491,51** |

*Fuente: Elaboración propia a partir de la ejecución de ACO con semilla 1983 y las matrices del repositorio. Las horas son solo de conducción: no incluyen visitas, descansos ni noches de hotel.*

### Animaciones de la Parte 2

**Animación 2.1.** *Evolución de la mejor ruta encontrada por ACO*

![Animación de la evolución de la mejor ruta encontrada por la colonia de hormigas.]({{ "/assets/images/evolucion_aco.gif" | relative_url }})

**Animación 2.2.** *Evolución de la mejor ruta encontrada por GA*

![Animación de la evolución de la mejor ruta encontrada por el algoritmo genético.]({{ "/assets/images/evolucion_ga.gif" | relative_url }})

### Enlace al repositorio Git

<https://github.com/jucifuenteso/Redes-neuronales-yalgoritmos-bioinspirados/tree/main/Trabajo_1/Parte2>

### Enlace al video

<https://drive.google.com/file/d/1NhwNrMmYwBg5_-X95LWAWTkSCEgs7s7U/view?usp=sharing>

---

## Uso de Inteligencia Artificial y Cacería de la Alucinación P2

### Hallazgo 1: 37 capitales en lugar de 47

**Prompt.**

> Hola voy a realizar un trabajo de redes neuronales bioinspirados, te voy a compartir archivos de jupyter y pdfs del tema, aparte la rubruca del trabajo, necesito desarrllar unicamente la parte dos, explora que partes del material serian utiles y antes de generar codigo, exolicame como se haría y estructura, para ponernos de acuerdo.

**Qué hizo la IA.** Empezó a construir los datos del problema con 37 ciudades, cuando el enunciado pide las 47 capitales peninsulares.

**Evidencia.** El historial del repositorio conserva el archivo `matriz_peajes_37x37.csv`, subido en el commit [`bf7ba45`](https://github.com/jucifuenteso/Redes-neuronales-yalgoritmos-bioinspirados/commit/bf7ba45) del 13 de octubre.

**Corrección.** Los datos se rehicieron para las 47 capitales (commits [`b250ab0`](https://github.com/jucifuenteso/Redes-neuronales-yalgoritmos-bioinspirados/commit/b250ab0) y [`0ec3f19`](https://github.com/jucifuenteso/Redes-neuronales-yalgoritmos-bioinspirados/commit/0ec3f19)). La versión final usa matrices de 47 × 47.

**Lección aprendida.** Los tamaños y conteos que da la IA se deben contrastar con el enunciado antes de construir nada encima; una revisión de la forma de la matriz toma segundos.

### Hallazgo 2: fuentes oficiales que no contenían los datos

**Prompt.**

> Hola por favor dame paginas con la informacion de las coordenadas de las ciudades de españa, si son de sitios oficiales del gobierno, mucho mejor

**Qué hizo la IA.** Recomendó portales de datos abiertos del gobierno español como fuente de las coordenadas.

**Evidencia.** Al entrar a los sitios sugeridos no encontramos ninguna base de datos con lo que se necesitaba. Por eso la fuente que terminó usándose es otra: [`get_data.py`](https://github.com/jucifuenteso/Redes-neuronales-yalgoritmos-bioinspirados/blob/main/Trabajo_1/Parte2/get_data.py) obtiene las coordenadas de Nominatim.

**Corrección.** Se reemplazó la fuente por la API de Nominatim (OpenStreetMap) y se guardó el resultado en [`coordenadas_47_ciudades.csv`](https://github.com/jucifuenteso/Redes-neuronales-yalgoritmos-bioinspirados/blob/main/Trabajo_1/Parte2/coordenadas_47_ciudades.csv).

**Lección aprendida.** Que un sitio sea oficial y pertinente por su nombre no implica que tenga el dato. Antes de aceptar una fuente hay que abrirla y localizar el campo concreto que se va a usar.

### Hallazgo 3: una solución mucho más compleja de lo necesario

**Prompt.**

> Vamos a trabajar las distancias con latitud y longitud cierto? quiero que tanto los tiempos de carretera como el costo de pasajes, sean hechos manualmente, osea yo relleno eso en un excel, despues lo transformo en .csv. Entonces ahora genera los codigos por favor. voy a usarlo en google colab. dame como debe ser la estructura del excel para que al transformarlo a csv sea compatible con el codigo.

**Qué hizo la IA.** Propuso archivos de validación separados y un módulo de barridos de parámetros, y entregó un paquete con más código del requerido, parte de él redundante y con una modularización desproporcionada para el tamaño del problema.

**Evidencia.** La versión que finalmente se ejecuta en [`Trabajo_1/Parte2`](https://github.com/jucifuenteso/Redes-neuronales-yalgoritmos-bioinspirados/tree/main/Trabajo_1/Parte2) no necesita esos archivos: se corre con `main.py` y cuatro módulos cortos (`costos.py`, `aco_tsp.py`, `ga_tsp.py` y `visualizacion.py`), además de `get_data.py` para descargar los datos.

**Corrección.** Se descartó esa estructura y se dejó una función o clase por algoritmo, con los parámetros en `config.yaml`.

**Lección aprendida.** Conviene acordar primero el alcance y la lista mínima de archivos, y revisar lo que entrega la IA por lo que sobra además de por lo que falta.

---

## Referencias

Clerc, M., y Kennedy, J. (2002). The particle swarm—Explosion, stability, and convergence in a multidimensional complex space. *IEEE Transactions on Evolutionary Computation, 6*(1), 58–73.

Demócrata. (2026a, 9 de octubre). *Precio gasolina hoy en España: la 95 y el diésel siguen estables este viernes 9 de octubre*. <https://www.democrata.es/economia/precio-gasolina-hoy-9-octubre-2026/>

Demócrata. (2026b, 30 de octubre). *Precio gasolina hoy, 30 de octubre de 2026: cuánto cuesta la gasolina 95 y el diésel*. <https://www.democrata.es/economia/precio-gasolina-hoy-30-octubre-2026/>

Dorigo, M., Maniezzo, V., y Colorni, A. (1996). Ant system: Optimization by a colony of cooperating agents. *IEEE Transactions on Systems, Man, and Cybernetics, Part B (Cybernetics), 26*(1), 29–41. <https://doi.org/10.1109/3477.484436>

Eshelman, L. J., y Schaffer, J. D. (1993). Real-coded genetic algorithms and interval-schemata. En L. D. Whitley (Ed.), *Foundations of genetic algorithms* (Vol. 2, pp. 187–202). Morgan Kaufmann.

Griewank, A., y Walther, A. (2008). *Evaluating derivatives: Principles and techniques of algorithmic differentiation* (2.ª ed.). Society for Industrial and Applied Mathematics.

HERE Technologies. (2026). *HERE Routing API* [Documentación de API]. <https://developer.here.com>

Instituto Nacional de Estadística [INE]. (2026, 17 de septiembre). *Encuesta trimestral de coste laboral (ETCL). Segundo trimestre 2026* [Nota de prensa]. <https://www.ine.es/dyngs/Prensa/es/ETCL2T26.htm>

Kok, S., y Sandrock, C. (2009). Locating and characterizing the stationary points of the extended Rosenbrock function. *Evolutionary Computation, 17*(3), 437–453. <https://doi.org/10.1162/evco.2009.17.3.437>

Mühlenbein, H., Schomisch, M., y Born, J. (1991). The parallel genetic algorithm as function optimizer. *Parallel Computing, 17*(6–7), 619–632. <https://doi.org/10.1016/S0167-8191(05)80052-3>

OpenStreetMap contributors. (2026). *Nominatim* [Software de geocodificación]. <https://nominatim.openstreetmap.org>

Ospina Arango, J. D. (2020). *Ant Colony Optimization* [Notas de clase manuscritas no publicadas]. Universidad Nacional de Colombia, Departamento de Ciencias de la Computación y de la Decisión.

Ospina Arango, J. D. (2026a). *Ant_colony.ipynb: Ejemplo de problema del vendedor viajero con colonias de hormigas* [Material de clase no publicado]. Universidad Nacional de Colombia, Departamento de Ciencias de la Computación y de la Decisión.

Ospina Arango, J. D. (2026b). *Prep_Algoritmos_Evolutivos.ipynb: Introducción a los algoritmos evolutivos* [Material de clase no publicado]. Universidad Nacional de Colombia, Departamento de Ciencias de la Computación y de la Decisión.

Ospina Arango, J. D., y Zapata Rincón, A. M. (2026a). *Notas introductorias a la optimización numérica de funciones de valor real* [Notas de clase]. Universidad Nacional de Colombia, Facultad de Minas.

Ospina Arango, J. D., y Zapata Rincón, A. M. (2026b). *Optimización por enjambre de partículas (PSO)* [Diapositivas]. Universidad Nacional de Colombia, Facultad de Minas.

Project OSRM. (s. f.). *Open Source Routing Machine* [Software]. <https://project-osrm.org>

Rastrigin, L. A. (1974). *Sistemy ekstremal'nogo upravleniya* [Sistemas de control extremal]. Nauka.

Rosenbrock, H. H. (1960). An automatic method for finding the greatest or least value of a function. *The Computer Journal, 3*(3), 175–184. <https://doi.org/10.1093/comjnl/3.3.175>

Shang, Y.-W., y Qiu, Y.-H. (2006). A note on the extended Rosenbrock function. *Evolutionary Computation, 14*(1), 119–126. <https://doi.org/10.1162/evco.2006.14.1.119>

Storn, R., y Price, K. (1997). Differential evolution – A simple and efficient heuristic for global optimization over continuous spaces. *Journal of Global Optimization, 11*(4), 341–359.

ZePerfs. (s. f.). *Dacia Duster 1.3 TCe 130 CV: Ficha técnica y prestaciones*. <https://zeperfs.com/es/fiche9715-dacia-duster-ii-1-3-tce.htm>
