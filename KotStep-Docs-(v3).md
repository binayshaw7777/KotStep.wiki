# KotStep v3 Documentation

Welcome to the KotStep v3 (3.0.0 and above) documentation! This guide will help you understand and implement the new components and features introduced in this release.

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Core Components](#core-components)
    - [KotStepStyle](#kotstepstyle)
    - [StepStyle](#stepstyle)
    - [StepStyles](#stepstyles)
    - [LineStyle](#linestyle)
    - [LineStyles](#linestyles)
    - [LineType](#linetype)
    - [BorderStyle](#borderstyle)
    - [IconStyle](#iconstyle)
    - [StepLayoutStyle](#steplayoutstyle)
    - [StepState](#stepstate)
    - [Steps](#adding-steps-to-kotstep)
        - [Step With Title](#step-with-title)
        - [Step with Image Icon](#step-with-image-vector-icon)
        - [Step with Custom Composable](#step-with-custom-composable-content)
        - [Step with Defalt Style](#important-please-note)
4. [Usage Examples](#usage-examples)
5. [Customization](#customization)
6. [Migration Guide](#migration-guide)

---

## Introduction

KotStep v3 introduces a new Domain-Specific Language (DSL) for defining steps in your Android applications. This release focuses on flexibility, customization, and ease of use, allowing developers to create dynamic and visually appealing step-based UIs.

---

## Getting Started
[![](https://jitpack.io/v/binayshaw7777/kotstep.svg)](https://jitpack.io/#binayshaw7777/kotstep)
![Downloads](https://jitpack.io/v/binayshaw7777/KotStep/month.svg)

To get started with KotStep in your Android Jetpack Compose project, 
### 1. Add it in your root `build.gradle` at the end of repositories:

```gradle
// For Groovy
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}
```

```kotlin
// For Kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

### 2. Add the following dependency to your app's `build.gradle.kts` (Kotlin) or `build.gradle` (Groovy) file:

```groovy
// For Groovy
dependencies {
    implementation 'com.github.binayshaw7777:KotStep:$currentVersion'
}
```

```kotlin
// For Kotlin
dependencies {
    implementation("com.github.binayshaw7777:KotStep:$currentVersion")
}
```

Sync your project and ensure you have the necessary Compose dependencies in your app.

And that was all about installation guide. You may directly jump into [Usage Examples](#usage-examples) to checkout the proper usage of the new KotStep.

---

## Core Components

### KotStepStyle
Defines the overall style for the KotStep Stepper.

```kotlin
@ExperimentalKotStep
@Immutable
data class KotStepStyle(
    val stepLayoutStyle: StepLayoutStyle = StepLayoutStyle.Vertical,
    val itemPadding: Dp = 8.dp,
    val showCheckMarkOnDone: Boolean = true,
    val ignoreCurrentState: Boolean = false,
    val stepStyle: StepStyles = StepStyles.default(),
    val lineStyle: LineStyles = LineStyles.default()
)
```

| Property            | Type              | Default Value          | Description                          |
|---------------------|-------------------|------------------------|--------------------------------------|
| `stepLayoutStyle`   | `StepLayoutStyle` | `Vertical`             | Layout orientation.                  |
| `itemPadding`       | `Dp`              | `8.dp`                 | Padding around each step.            |
| `showCheckMarkOnDone` | `Boolean`       | `true`                 | Show checkmark on done steps. (Does not shows check mark on Done State if set to false)        |
| `ignoreCurrentState` | `Boolean`       | `false`                | Ignore current step state. (Only considers Todo and Done state, i.e. No more Current State) |
| `stepStyle`         | `StepStyles`     | `StepStyles.default()` | Step appearance for all 3 states.                    |
| `lineStyle`         | `LineStyles`     | `LineStyles.default()` | Line appearance for all 3 states.                    |


#### Read about `ignoreCurrentState` property: [Learn more](https://github.com/binayshaw7777/KotStep/issues/35#issuecomment-2793997957)
---

### StepStyle
Defines an individual step's visual style.

```kotlin
@ExperimentalKotStep
@Immutable
data class StepStyle(
    val stepColor: Color = Color.Gray,
    val stepSize: Dp = 24.dp,
    val stepShape: Shape = CircleShape,
    val textStyle: TextStyle = TextStyle(color = Color.Black, fontSize = 16.sp),
    val iconStyle: IconStyle = IconStyle(),
    val borderStyle: BorderStyle = BorderStyle()
) {
    companion object {
        fun defaultTodo() = StepStyle(stepColor = Color.Gray.copy(alpha = 0.3f))
        fun defaultCurrent() = StepStyle(stepColor = Color.Blue)
        fun defaultDone() = StepStyle(stepColor = Color.Green)
    }
}
```

| Property      | Type         | Default Value               | Description                  |
|---------------|--------------|-----------------------------|------------------------------|
| `stepColor`   | `Color`      | `Color.Gray`                | Background color.             |
| `stepSize`    | `Dp`         | `24.dp`                     | Size of the step.             |
| `stepShape`   | `Shape`      | `CircleShape`               | Shape of the step.            |
| `textStyle`   | `TextStyle`  | `black, 16sp`               | Text style. (If step has title)                  |
| `iconStyle`   | `IconStyle`  | `IconStyle()`               | Icon style. (If step has Image Vector Icon)                  |
| `borderStyle` | `BorderStyle`| `BorderStyle()`             | Border style.                 |

- **Recommendations**: Font size and icon size should be ≤ 75% of `stepSize` or `stepSize * 0.75f`.
- **Companion Methods**:
  | Method         | Description                  |
  |----------------|------------------------------|
  | `defaultTodo()`| Returns a semi-transparent gray style. |
  | `defaultCurrent()` | Returns a blue style.     |
  | `defaultDone()`| Returns a green style.      |

---

### StepStyles
Encapsulates styles for step states (todo, current, done).

```kotlin
@ExperimentalKotStep
@Immutable
data class StepStyles(
    val onTodo: StepStyle,
    val onCurrent: StepStyle,
    val onDone: StepStyle
) {
    companion object {
        fun default() = StepStyles(
            onTodo = StepStyle.defaultTodo(),
            onCurrent = StepStyle.defaultCurrent(),
            onDone = StepStyle.defaultDone()
        )
    }
}
```

| Property    | Type        | Description                  |
|-------------|-------------|------------------------------|
| `onTodo`    | `StepStyle` | Style for "todo" state.      |
| `onCurrent` | `StepStyle` | Style for current step.      |
| `onDone`    | `StepStyle` | Style for completed steps.   |

- **Companion Method**:
  | Method   | Description                  |
  |----------|------------------------------|
  | `default()` | Returns default styles.   |

---

### BorderStyle
Defines a border's style.

```kotlin
@ExperimentalKotStep
data class BorderStyle(
    val width: Dp = 1.dp,
    val color: Color = Color.Unspecified,
    val shape: Shape = CircleShape
)
```

| Property | Type    | Default Value     | Description           |
|----------|---------|-------------------|-----------------------|
| `width`  | `Dp`    | `1.dp`            | Border width.         |
| `color`  | `Color` | `Color.Unspecified` | Border color.         |
| `shape`  | `Shape` | `CircleShape`     | Border shape.         |

---

### IconStyle
Defines an icon's style.

```kotlin
@ExperimentalKotStep
data class IconStyle(
    val iconTint: Color = Color.Unspecified,
    val iconSize: Dp = 16.dp
)
```

| Property   | Type    | Default Value     | Description          |
|------------|---------|-------------------|----------------------|
| `iconTint` | `Color` | `Color.Unspecified` | Icon tint.           |
| `iconSize` | `Dp`    | `16.dp`           | Icon size. (It is recommeded to use size <= **75% of `stepSize`**)           |

---

### LineStyle
Defines line styling for progress indicators.

```kotlin
@ExperimentalKotStep
@Immutable
data class LineStyle(
    val lineColor: Color = Color.Gray,
    val progressColor: Color = Color.Green,
    val lineLength: Dp = 16.dp,
    val lineThickness: Dp = 2.dp,
    val linePadding: PaddingValues = PaddingValues(0.dp),
    val lineStrokeCap: StrokeCap = StrokeCap.Square,
    val progressStrokeCap: StrokeCap = StrokeCap.Square,
    val lineType: LineType = LineType.Solid,
    val progressType: LineType = LineType.Solid,
) {
    companion object {
        fun defaultTodo() = LineStyle(lineColor = Color.Gray.copy(alpha = 0.3f), progressColor = Color.Gray.copy(alpha = 0.3f))
        fun defaultCurrent() = LineStyle(lineColor = Color.Gray.copy(alpha = 0.3f), progressColor = Color.Blue)
        fun defaultDone() = LineStyle(lineColor = Color.Gray.copy(alpha = 0.3f), progressColor = Color.Green)
    }
}
```

| Property           | Type            | Default Value          | Description                   |
|--------------------|-----------------|------------------------|-------------------------------|
| `lineColor`        | `Color`         | `Color.Gray`           | Base/Track line color.              |
| `progressColor`    | `Color`         | `Color.Green`          | Progress color.               |
| `lineLength`       | `Dp`            | `16.dp`                | Segment length. (taken as **Height** for Vertical and **Width** for Horizontal)              |
| `lineThickness`    | `Dp`            | `2.dp`                 | Line thickness.               |
| `linePadding`      | `PaddingValues` | `PaddingValues(0.dp)`  | Line padding (only **start** + **end** taken for Horizontal & **top** + **bottom** taken for Vertical).                 |
| `lineStrokeCap`    | `StrokeCap`     | `StrokeCap.Square`     | Base/Tracl line cap.                |
| `progressStrokeCap`| `StrokeCap`     | `StrokeCap.Square`     | Progress cap.                 |
| `lineType`         | `LineType`      | `Solid`                | Base/Track line type.               |
| `progressType`     | `LineType`      | `Solid`                | Progress type.                |

- **Companion Methods**:
  | Method         | Description                  |
  |----------------|------------------------------|
  | `defaultTodo()`| Returns semi-transparent gray style. |
  | `defaultCurrent()` | Returns gray line with blue progress. |
  | `defaultDone()`| Returns gray line with green progress. |

---

### LineStyles
Encapsulates line styles for states (todo, current, done).

```kotlin
@ExperimentalKotStep
@Immutable
data class LineStyles(
    val onTodo: LineStyle,
    val onCurrent: LineStyle,
    val onDone: LineStyle
) {
    companion object {
        fun default() = LineStyles(
            onTodo = LineStyle.defaultTodo(),
            onCurrent = LineStyle.defaultCurrent(),
            onDone = LineStyle.defaultDone()
        )
    }
}
```

| Property    | Type        | Description                  |
|-------------|-------------|------------------------------|
| `onTodo`    | `LineStyle` | Style for "todo" state.      |
| `onCurrent` | `LineStyle` | Style for current state.     |
| `onDone`    | `LineStyle` | Style for "done" state.      |

- **Companion Method**:
  | Method   | Description                  |
  |----------|------------------------------|
  | `default()` | Returns default styles.   |

---

### LineType
Defines line types.

```kotlin
@ExperimentalKotStep
@Immutable
sealed class LineType {
    @Immutable
    data object Solid : LineType()

    @Immutable
    data class Dashed(
        val dashLength: Dp = 10.dp,
        val gapLength: Dp = 15.dp
    ) : LineType()

    @Immutable
    data class Dotted(
        val gapLength: Dp = 8.dp
    ) : LineType()
}
```

| Variant  | Description                              |
|----------|------------------------------------------|
| `Solid`  | Continuous, unbroken line.               |
| `Dashed` | Alternating dashes and gaps (e.g., `Dashed(dashLength = 5.dp, gapLength = 5.dp)`). |
| `Dotted` | Dots with gaps (e.g., `Dotted(gapLength = 8.dp)`). |

---

### StepLayoutStyle
Defines stepper orientation.

```kotlin
@ExperimentalKotStep
@Immutable
enum class StepLayoutStyle {
    Vertical,
    Horizontal,
}
```

| Value      | Description                          |
|------------|--------------------------------------|
| `Vertical` | Steps arranged vertically, indicator at the top. |
| `Horizontal` | Steps arranged horizontally, indicator at the start. |

---

### StepState
Defines step states.

```kotlin
@ExperimentalKotStep
sealed class StepState {
    data object Todo : StepState()
    data object Current : StepState()
    data object Done : StepState()
}
```

| Variant  | Description          |
|----------|----------------------|
| `Todo`   | Step not yet started.|
| `Current`| Step currently active.|
| `Done`   | Step completed.      |


---

## Adding Steps to KotStep

KotStep allows you to add steps to the stepper component using different methods, supporting titles, icons, or custom composable content. Each step can include optional callbacks for click and completion events, as well as a label. Below are the variants for adding steps, along with their properties and usage examples.

### Step Addition Variants

- #### Step with Title
   Adds a step using a title.

    ```kotlin
    step(
        title = "1",
        onClick = {
            // Do something
        },
        isCollapsible = true
    )
    ```

    You can also incorporate labels or supporting composable content to your step like:

    ```kotlin
    step(
        title = "1",
        onClick = {
            // Do something
        },
        label = {
            // Your Composable...
            Box() {
                Text("Hello world.")
            }
        },
        isCollapsible = true
    )
    ```

    | Property    | Type              | Default Value | Description                          |
    |-------------|-------------------|---------------|--------------------------------------|
    | `title`     | `String`          | -             | The title of the step (must not be blank). |
    | `onClick`   | `() -> Unit`     | `{}`          | Callback invoked when the step is clicked. |
    | `onDone`    | `() -> Unit`     | `{}`          | Callback invoked when the step is completed. |
    | `isCollapsible`     | `Boolean` | `false`     | Set true to allow the progress to collapse on click. |
    | `label`     | `@Composable () -> Unit` | `{}`     | Composable content for the step's label. |

<br>

- #### Step with Image Vector Icon
  Adds a step using an `ImageVector` icon.

    ```kotlin
    step(
        icon = Icons.Default.Star,
        onClick = {
            // Do something
        },
        isCollapsible = true
    )
    ```
    
    You can also incorporate labels or supporting composable content to your step like:

    ```kotlin
    step(
        icon = Icons.Default.Star,
        onClick = {
            // Do something
        },
        label = {
            // Your Composable...
            Box() {
                Text("Hello world.")
            }
        },
        isCollapsible = true
    )
    ```

    | Property    | Type              | Default Value | Description                          |
    |-------------|-------------------|---------------|--------------------------------------|
    | `icon`      | `ImageVector`     | -             | The image vector icon for the step.  |
    | `onClick`   | `() -> Unit`     | `{}`          | Callback invoked when the step is clicked. |
    | `onDone`    | `() -> Unit`     | `{}`          | Callback invoked when the step is completed. |
    | `isCollapsible`     | `Boolean` | `false`     | Set true to allow the progress to collapse on click. |
    | `label`     | `@Composable () -> Unit` | `{}`     | Composable content for the step's label. |

<br>

- #### Step with Custom Composable Content
    Adds a step using custom composable content.

    ```kotlin
    step(
        content = {
            Image(
                painter = painterResource(R.drawable.kotlin),
                contentDescription = null,
                modifier = Modifier.size(16.dp)
            )
        },
        onClick = {
            // Do something
        },
        isCollapsible = true
    )
    ```
    
    You can also incorporate labels or supporting composable content to your step like:

    ```kotlin
    step(
        content = {
            Image(
                painter = painterResource(R.drawable.kotlin),
                contentDescription = null,
                modifier = Modifier.size(16.dp)
            )
        },
        onClick = {
            // Do something
        },
        label = {
            // Your Composable...
            Box() {
                Text("Hello world.")
            }
        },
        isCollapsible = true
    )
    ```

    | Property    | Type              | Default Value | Description                          |
    |-------------|-------------------|---------------|--------------------------------------|
    | `content`   | `@Composable () -> Unit` | `null`    | Composable content for the step.     |
    | `onClick`   | `() -> Unit`     | `{}`          | Callback invoked when the step is clicked. |
    | `onDone`    | `() -> Unit`     | `{}`          | Callback invoked when the step is completed. |
    | `isCollapsible`     | `Boolean` | `false`     | Set true to allow the progress to collapse on click. |
    | `label`     | `@Composable () -> Unit` | `{}`     | Composable content for the step's label. |

<br>

### ***IMPORTANT: Please Note***
- #### Step with Custom Composable Content
    Adds a step using custom composable content.
    This means it will use default Step.

    ```kotlin
    step(
        onClick = {
            // Do something
        },
        isCollapsible = true
    )
    ```

     You can also incorporate labels or supporting composable content to your step like:

    ```kotlin
    step(
        onClick = {
            // Do something
        },
        label = {
            // Your Composable...
            Box() {
                Text("Hello world.")
            }
        },
        isCollapsible = true
    )
    ```

### Usage Example

Below is an example demonstrating how to use all three step variants within a `KotStep` block to create a vertical stepper.

```kotlin
@Composable
fun VerticalStepExample() {
    KotStep(
        modifier = Modifier.verticalScroll(rememberScrollState()),
        currentStep = { 0f },
        style = getKotStepStyle()
    ) {
        step(title = "1")
        step(icon = Icons.Default.Star)
        step(
            content = {
                Image(
                    painter = painterResource(R.drawable.kotlin),
                    contentDescription = null,
                    modifier = Modifier.size(16.dp)
                )
            },
            label = {
                Box() {
                    Text("Hello world.")
                }
            },
            isCollapsible = true
        )
        step()
    }
}
```

- **Explanation**:
  - The first step uses a title ("1").
  - The second step uses a star icon from `Icons.Default.Star`.
  - The third step uses a custom `Image` composable with a Kotlin logo with a label/supporting composable of Text "Hello World" wrapped inside Box layout. It is also collapsible in nature by setting `isCollapsible = true` in its param.
  - The forth one is the default step component.
  - `modifier` enables vertical scrolling, `currentStep` sets the initial step (0-based index as a float), and `style` applies custom styling via `getKotStepStyle()`.

---

## Usage Examples

### Vertical Step Example

```kotlin
@Composable
fun VerticalStepExample() {

    val kotStepStyle = KotStepStyle(
        ...
        stepLayoutStyle = StepLayoutStyle.Vertical
        ...
    )

    // Note: `verticalScroll` is used in order to allow scrolling. Use it when the steps are not visible.
    KotStep(
        modifier = Modifier.verticalScroll(rememberScrollState()),
        currentStep = { 0f },
        style = kotStepStyle
    ) {
        step(title = "1")
        step(icon = Icons.Default.Star)
        step(
            content = {
                Image(
                    painter = painterResource(R.drawable.kotlin),
                    contentDescription = null,
                    modifier = Modifier.size(16.dp)
                )
            },
            label = {
                Box() {
                    Text("Hello world.")
                }
            },
            isCollapsible = true
        )
        step()
    }
}
```

### Horizontal Step Example

```kotlin
@Composable
fun HorizontalStepExample() {

    val kotStepStyle = KotStepStyle(
        ...
        stepLayoutStyle = StepLayoutStyle.Horizontal
        ...
    )

    // Note: `horizontalScroll` is used in order to allow scrolling. Use it when the steps are not visible.
    KotStep(
        modifier = Modifier.horizontalScroll(rememberScrollState()),
        currentStep = { 0f },
        style = kotStepStyle
    ) {
        step(title = "1")
        step(icon = Icons.Default.Star)
        step(
            content = {
                Image(
                    painter = painterResource(R.drawable.kotlin),
                    contentDescription = null,
                    modifier = Modifier.size(16.dp)
                )
            },
            label = {
                Box() {
                    Text("Hello world.")
                }
            },
            isCollapsible = true
        )
        step()
    }
}
```

---

## Customization

KotStep 3.0.0 offers extensive customization options through the `KotStepStyle`. This allows you full control over Step and Line/Progress customizations.

### Example Customization

```kotlin
val customStyle = KotStepStyle(
    lineColor = Color.Blue,
    progressColor = Color.Red,
    lineType = LineType.Dashed(dashLength = 8.dp, gapLength = 8.dp),
    progressType = LineType.Dotted(gapLength = 4.dp)
)

KotStep(
    modifier = Modifier.fillMaxWidth(),
    currentStep = { 0f },
    style = customStyle
) {
    step(title = "Custom Step")
}
```

<br>

#### A fully customized KotStepStyle would like this:

```kotlin
// Wrap this in a util function code gets messy.
val kotStepStyle = KotStepStyle(
    stepLayoutStyle = StepLayoutStyle.Vertical,
    showCheckMarkOnDone = false,
    ignoreCurrentState = false,
    stepStyle = StepStyles.default().copy(
        onTodo = StepStyle.defaultTodo().copy(
            stepSize = 50.dp,
            stepColor = Color.Gray,
            borderStyle = BorderStyle(width = 2.dp, color = Color.Red)
        ),
        onCurrent = StepStyle.defaultTodo().copy(
            stepSize = 60.dp,
            stepColor = Color.DarkGray,
            borderStyle = BorderStyle(width = 2.dp, color = Color.Gray)
        ),
        onDone = StepStyle.defaultTodo().copy(
            stepSize = 50.dp,
            stepColor = Color.Green,
            borderStyle = BorderStyle(width = 2.dp, color = Color.DarkGray)
        )
    ),
    lineStyle = LineStyles.default().copy(
        onTodo = LineStyle.defaultTodo().copy(
            lineThickness = 10.dp,
            lineLength = 100.dp,
            linePadding = PaddingValues(2.dp),
        ),
        onCurrent = LineStyle.defaultCurrent().copy(
            lineThickness = 4.dp,
            lineLength = 100.dp,
            linePadding = PaddingValues(2.dp),
            lineType = LineType.Dashed(dashLength = 20.dp, gapLength = 10.dp),
            progressType = LineType.Dashed(dashLength = 20.dp, gapLength = 10.dp)
        ),
        onDone = LineStyle.defaultDone().copy(
            lineThickness = 5.dp,
            lineLength = 100.dp,
            linePadding = PaddingValues(2.dp),
            lineType = LineType.Dotted(gapLength = 10.dp),
            progressType = LineType.Dotted(gapLength = 10.dp)
        )
    )
)
```


---

## Migration Guide

If you are upgrading from a previous version of KotStep, follow these steps to migrate to the new DSL:

1. **Update Dependency**: Ensure your project uses the latest version of KotStep.
2. **Refactor Step Definitions**: Update your step definitions to use the new DSL syntax.
3. **Customize Styles**: Use the `KotStepStyle` and `LineType` classes to customize the appearance of your steps.

---

### FIN :\)
