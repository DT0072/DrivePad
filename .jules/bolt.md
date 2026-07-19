## 2024-05-24 - Compose Animation Recomposition
**Learning:** Animations triggering state reads in `Modifier.rotate()` cause continuous recomposition of the composable they are in. While not surprising, it is an easy trap to fall into in Jetpack Compose.
**Action:** Always prefer `Modifier.graphicsLayer { ... }` with a lambda when reading frequently changing state (like animation values) for transformations to defer the read to the drawing phase.
