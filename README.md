# Algoritmo Backpropagation

A multilayer neural network trained with backpropagation, written from scratch in plain Java (no ML libraries), with a Swing desktop UI to configure, train and test it.

![Java](https://img.shields.io/badge/Java-8-orange)
![Swing](https://img.shields.io/badge/UI-Swing-blue)
![JFreeChart](https://img.shields.io/badge/charts-JFreeChart-lightgrey)
![NetBeans](https://img.shields.io/badge/build-NetBeans%20%2F%20Ant-green)

## What it does

- Builds a fully connected feed-forward network with a configurable architecture (input neurons, any number of hidden layers with their own size, output neurons).
- Loads a training set from a `.txt` file delimited by comma, semicolon, tab or space.
- Trains the network with gradient descent for a chosen number of iterations and learning rate.
- Plots the cost (squared error) per iteration with JFreeChart.
- Lets you enter a new input vector and shows the network's output.

All linear algebra (matrix product, transpose, element-wise product, column mean) is implemented by hand in `Arreglo`.

## How the algorithm is implemented

The core lives in `src/algoritmo_bp/`:

| Class | Role |
| --- | --- |
| `CapaNeuronal` | One layer: weight matrix `pesos` and bias row `bias`, initialised uniformly in `[-1, 1]` |
| `Algoritmo_bp` | `crearRed` builds the network; `entrenamiento` runs the forward pass and, when `train` is true, backpropagation |
| `CapaEntrenamiento` | Stores each layer's pre-activation `z` and activation `a` during a pass |
| `Delta` | Stores each layer's error term during backpropagation |
| `FormulasML` | Sigmoid, its derivative, MSE and its derivative, random initialisation |
| `Arreglo` | Matrix utilities on `double[][]` |

Each call to `entrenamiento` processes the whole dataset as one batch (rows of `X` are samples).

**Forward pass**, for every layer `l`:

```
z(l) = a(l-1) · W(l) + b(l)
a(l) = sigmoid(z(l)),   sigmoid(x) = 1 / (1 + e^-x)
```

**Cost**: squared error `(a - y)^2`, averaged over samples for each output neuron. It is printed every iteration, and the first output's value is added to the cost chart.

**Backward pass**, from the output layer to the first hidden layer:

```
output layer:  δ(L) = (a(L) - y) ⊙ a(L) ⊙ (1 - a(L))
hidden layer:  δ(l) = (δ(l+1) · W(l+1)ᵀ) ⊙ a(l) ⊙ (1 - a(l))

W(l) ← W(l) - lr · a(l-1)ᵀ · δ(l)
b(l) ← b(l) - lr · mean(δ(l))
```

## Using the app

The entry point is `Formulario.frm_entrenamiento` (the "Entrenamiento Neuronal" window):

1. Set the number of input neurons, output neurons and hidden layers; you are asked for the size of each hidden layer.
2. Load a `.txt` training file and choose its delimiter. Each line is one sample: the input values first, followed by the expected output values (the last *N* columns, where *N* is the number of output neurons).
3. Set the learning rate and the number of iterations, then train. A window shows the cost curve.
4. Open the test window (`frm_prueba`), type an input vector separated by spaces, and the network's output is shown.

`algoritmo_bp.Algoritmo_bp` also has a console `main` with a hard-coded example: a 7-12-6 network trained for 2500 iterations at learning rate 1.5 on 7 one-hot inputs, then printing the predicted outputs.

## Tech stack

- Java 8 (`javac.source`/`javac.target` 1.8)
- Swing (forms designed with the NetBeans GUI builder, `.form` files)
- JFreeChart for the cost chart
- NetBeans Ant project (`build.xml`, `nbproject/`)

## Project structure

```
src/
├── algoritmo_bp/      # Neural network and math (no UI dependencies except JFreeChart's XYSeries)
│   ├── Algoritmo_bp.java
│   ├── CapaNeuronal.java
│   ├── CapaEntrenamiento.java
│   ├── Delta.java
│   ├── FormulasML.java
│   └── Arreglo.java
└── Formulario/        # Swing UI
    ├── frm_entrenamiento.java   # configuration and training (main class)
    ├── frm_prueba.java          # testing a trained network
    └── gestionA.java            # reads the training file
build.xml, nbproject/  # NetBeans / Ant build
```

## Build and run

JFreeChart is not included in the repository. `nbproject/project.properties` points to local JAR paths (`jfreechart-1.5.0.jar`, plus `jfreechart-1.0.19.jar` and `jcommon-1.0.23.jar`), so update those references to where the JARs live on your machine.

**NetBeans**: open the folder as a project, fix the library references under *Project Properties → Libraries*, then *Run*. The main class is `Formulario.frm_entrenamiento`.

**Command line** (JDK 8+, with the JFreeChart JAR downloaded):

```bash
mkdir -p out
javac -encoding UTF-8 -cp path/to/jfreechart-1.5.0.jar -d out $(find src -name "*.java")
cp src/Formulario/*.jpg src/Formulario/*.png out/Formulario/
java -cp "out:path/to/jfreechart-1.5.0.jar" Formulario.frm_entrenamiento
```

Use `;` instead of `:` in the classpath on Windows.

## Author

Alexander Obispo Buendía, [@AlexanderHOB](https://github.com/AlexanderHOB)
