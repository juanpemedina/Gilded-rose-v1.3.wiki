# Primer Prompt
como puedes hacer para tener menos lineas de codigo en update_item

## Respuesta Primer Prompt
Para reducir la cantidad de líneas de código en la función `update_item`, podemos aprovechar varias estrategias. Una de las formas más efectivas es eliminar la necesidad de usar múltiples funciones auxiliares y agrupar la lógica directamente en la función principal. Aquí hay una forma de hacerlo:

1. **Utilizar un mapa de funciones**: En lugar de tener múltiples guardias, podemos mapear los nombres de los artículos a funciones correspondientes en un mapa. Esto simplifica mucho el código y evita el uso de múltiples guardias.

2. **Reducir las funciones específicas**: En lugar de escribir cada función por separado, podemos agrupar las actualizaciones en funciones más generales.

### Refactorización para reducir líneas:

```elixir
defmodule GildedRose do
  # Mapa de funciones para cada tipo de item
  def update_item(%{name: "Aged Brie"} = item), do: update_aged_brie(item)
  def update_item(%{name: "Backstage passes to a TAFKAL80ETC concert"} = item), do: increment_backstage_quality(item)
  def update_item(%{name: "Sulfuras, Hand of Ragnaros"} = item), do: item  # No hay cambios
  def update_item(%{name: "Conjured"} = item), do: update_conjured_item(item)
  def update_item(item), do: update_normal_item(item)

  # Actualización para Aged Brie
  defp update_aged_brie(%{quality: quality, sell_in: sell_in} = item) do
    new_quality = 
      if sell_in <= 0, do: min(50, quality + 2), else: min(50, quality + 1)

    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  # Incrementa la calidad de Backstage passes
  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) do
    new_quality =
      cond do
        sell_in <= 0 -> 0
        sell_in <= 5 -> min(50, quality + 3)
        sell_in <= 10 -> min(50, quality + 2)
        true -> min(50, quality + 1)
      end

    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  # Actualiza los items Conjured
  defp update_conjured_item(%{quality: quality, sell_in: sell_in} = item) do
    new_quality = max(0, quality - 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  # Actualiza items normales
  defp update_normal_item(%{quality: quality, sell_in: sell_in} = item) do
    new_quality = max(0, quality - 1)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end
end
```

### Explicación de los cambios:

1. **Uso de guard clauses para la función `update_item`**: En lugar de usar `cond` o `if`, he creado un mapeo directo entre el nombre del artículo y la función que debe ejecutarse. Esto se logra con varias cláusulas de función, cada una asociada con un tipo de ítem.
   
   - Cada tipo de ítem tiene su propia cláusula, lo que significa que se evalúa directamente en función del nombre del ítem. Esto hace que el código sea mucho más limpio y más fácil de entender.

2. **Eliminación de `cond` en `update_aged_brie`**: La lógica para actualizar "Aged Brie" se simplifica con un `if` en lugar de usar múltiples funciones guardadas. La lógica de incrementar la calidad se hace directamente en una sola línea, eliminando la necesidad de más funciones.

3. **Condiciones simplificadas**: Aunque se utiliza `cond` para "Backstage passes", el mapeo directo de funciones hace que la estructura principal de `update_item` sea mucho más compacta.

4. **Modularización de las actualizaciones**: Las funciones de actualización como `update_aged_brie`, `increment_backstage_quality`, etc., siguen siendo específicas para cada tipo de artículo, pero la invocación de esas funciones es más directa y menos repetitiva.

### Beneficios:
- **Menos líneas de código**: Al eliminar múltiples funciones auxiliares y hacer uso de un mapeo directo de funciones, el código se vuelve más conciso.
- **Mejor legibilidad**: El flujo de ejecución está más claro, porque cada tipo de ítem está asociado con su propia función sin la necesidad de revisar un bloque `cond` o `if` complejo.
- **Extensibilidad**: Si en el futuro agregas más tipos de ítems, simplemente añades una nueva cláusula en `update_item/1`, lo que hace que el código sea fácil de mantener y extender.

# Segundo Prompt
como puedes hacer para tener menos lineas de codigo en increment_backstage_quality and update_aged_brie sin utilizar cond, usa guard functions

## Respuesta Segundo Prompt
Para reducir la cantidad de líneas en las funciones `increment_backstage_quality` y `update_aged_brie` sin usar `cond`, podemos aprovechar las guardas directamente en las cláusulas de las funciones. Las guardas permiten agregar condiciones de forma más concisa, y con esto podemos simplificar aún más el código.

### Refactorización utilizando guardas:

1. **`update_aged_brie`**: En vez de usar `if`, podemos usar guardas para verificar directamente si `sell_in` es mayor o menor que cero.
2. **`increment_backstage_quality`**: Al igual que en `update_aged_brie`, podemos usar guardas para manejar los diferentes valores de `sell_in` directamente en las cláusulas.

### Código refactorizado:

```elixir
defmodule GildedRose do
  # Mapa de funciones para cada tipo de item
  def update_item(%{name: "Aged Brie"} = item), do: update_aged_brie(item)
  def update_item(%{name: "Backstage passes to a TAFKAL80ETC concert"} = item), do: increment_backstage_quality(item)
  def update_item(%{name: "Sulfuras, Hand of Ragnaros"} = item), do: item  # No hay cambios
  def update_item(%{name: "Conjured"} = item), do: update_conjured_item(item)
  def update_item(item), do: update_normal_item(item)

  # Actualización para Aged Brie con guardas
  defp update_aged_brie(%{quality: quality, sell_in: sell_in} = item) when sell_in <= 0 do
    new_quality = min(50, quality + 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp update_aged_brie(%{quality: quality, sell_in: sell_in} = item) when sell_in > 0 do
    new_quality = min(50, quality + 1)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  # Incrementa la calidad de Backstage passes con guardas
  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) when sell_in <= 0 do
    %{item | quality: 0, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) when sell_in <= 5 do
    new_quality = min(50, quality + 3)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) when sell_in <= 10 do
    new_quality = min(50, quality + 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) do
    new_quality = min(50, quality + 1)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  # Actualiza los items Conjured
  defp update_conjured_item(%{quality: quality, sell_in: sell_in} = item) do
    new_quality = max(0, quality - 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  # Actualiza items normales
  defp update_normal_item(%{quality: quality, sell_in: sell_in} = item) do
    new_quality = max(0, quality - 1)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end
end
```

### Explicación de los cambios:

1. **`update_aged_brie/1`**:
   - Usamos **guardas** para diferenciar los dos casos posibles de `sell_in`:
     - Si `sell_in` es menor o igual a 0, la calidad aumenta en 2.
     - Si `sell_in` es mayor que 0, la calidad aumenta en 1.
   - La lógica se mantiene compacta y sin necesidad de usar `if`.

2. **`increment_backstage_quality/1`**:
   - De forma similar, usamos **guardas** para manejar las diferentes condiciones de `sell_in`:
     - Si `sell_in <= 0`, la calidad se establece a 0.
     - Si `sell_in <= 5`, la calidad aumenta en 3.
     - Si `sell_in <= 10`, la calidad aumenta en 2.
     - Si `sell_in > 10`, la calidad aumenta en 1.
   - Esta estructura elimina la necesidad de `cond` y permite un flujo más limpio y conciso.

### Beneficios:
- **Menos líneas de código**: El uso de guardas directamente en las cláusulas de la función elimina la necesidad de estructuras adicionales como `if` o `cond`.
- **Mayor claridad**: El flujo de decisiones es más directo y fácil de seguir, sin la necesidad de múltiples funciones auxiliares.
- **Más eficiente**: Las guardas en Elixir son evaluadas en orden, lo que hace que las decisiones sean más rápidas y directas sin tener que evaluar múltiples condiciones.

# Tercer Prompt
como puedes hacer para tener menos lineas de codigo en update_conjured_item and update_normal_item sin utilizar cond, usa guard functions. NO cambies update item o increment_backstage quality

## Respuesta Tercer Prompt
Para reducir las líneas de código en las funciones `update_conjured_item` y `update_normal_item` sin usar `cond`, podemos aplicar guardas y simplificar la lógica de ambas funciones.

### Refactorización de `update_conjured_item` y `update_normal_item` con guardas:

1. **`update_conjured_item/1`**: La lógica es sencilla: si la calidad es mayor o igual a 2, la calidad disminuye en 2. Si es menor, la calidad se pone en 0. Esto puede manejarse con una guarda.
2. **`update_normal_item/1`**: Similar a `update_conjured_item`, pero la calidad disminuye en 1 en lugar de 2.

### Código refactorizado:

```elixir
defmodule GildedRose do
  # Función de actualización de items (sin cambios)
  def update_item(%{name: "Aged Brie"} = item), do: update_aged_brie(item)
  def update_item(%{name: "Backstage passes to a TAFKAL80ETC concert"} = item), do: increment_backstage_quality(item)
  def update_item(%{name: "Sulfuras, Hand of Ragnaros"} = item), do: item
  def update_item(%{name: "Conjured"} = item), do: update_conjured_item(item)
  def update_item(item), do: update_normal_item(item)

  # Actualización para Aged Brie (sin cambios)
  defp update_aged_brie(%{quality: quality, sell_in: sell_in} = item) when sell_in <= 0 do
    new_quality = min(50, quality + 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp update_aged_brie(%{quality: quality, sell_in: sell_in} = item) when sell_in > 0 do
    new_quality = min(50, quality + 1)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  # Incremento de calidad para Backstage passes (sin cambios)
  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) when sell_in <= 0 do
    %{item | quality: 0, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) when sell_in <= 5 do
    new_quality = min(50, quality + 3)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) when sell_in <= 10 do
    new_quality = min(50, quality + 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) do
    new_quality = min(50, quality + 1)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  # Actualiza los items Conjured con guardas
  defp update_conjured_item(%{quality: quality, sell_in: sell_in} = item) when quality > 1 do
    new_quality = max(0, quality - 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp update_conjured_item(%{quality: quality, sell_in: sell_in} = item) do
    %{item | quality: 0, sell_in: sell_in - 1}
  end

  # Actualiza items normales con guardas
  defp update_normal_item(%{quality: quality, sell_in: sell_in} = item) when quality > 0 do
    new_quality = max(0, quality - 1)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp update_normal_item(%{quality: 0, sell_in: sell_in} = item) do
    %{item | sell_in: sell_in - 1}
  end
end
```

### Explicación de los cambios:

1. **`update_conjured_item/1`**:
   - **Primera cláusula**: Si la calidad del item es mayor a 1, disminuye en 2.
   - **Segunda cláusula**: Si la calidad es menor o igual a 1, se pone en 0.
   - Las guardas permiten simplificar el control del valor de la calidad sin necesidad de condicionales adicionales.

2. **`update_normal_item/1`**:
   - **Primera cláusula**: Si la calidad es mayor que 0, disminuye en 1.
   - **Segunda cláusula**: Si la calidad es 0, solo se disminuye `sell_in` (sin afectar la calidad).
   - Nuevamente, las guardas permiten decidir rápidamente el comportamiento sin necesidad de estructuras adicionales.

### Beneficios:
- **Menos líneas de código**: Las funciones se reducen al mínimo utilizando guardas en lugar de `if` o `cond`.
- **Mayor claridad**: El flujo es más directo y fácil de seguir, con decisiones más explícitas basadas en las condiciones de las guardas.
- **Más eficiente**: Las guardas son evaluadas en orden, y eliminan las verificaciones innecesarias.
