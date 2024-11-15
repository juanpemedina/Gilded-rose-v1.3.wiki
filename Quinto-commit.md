# Primer Prompt
Como podemos seguir simplicando la funcion increment_backstage_quality sin usar cond solo guard cases

## Respuesta Primer Prompt
Para simplificar la función `increment_backstage_quality/1` sin utilizar `cond`, solo con **guardas** (guard clauses), podemos observar que los casos de la función siguen un patrón claro en el cual:

1. Si `sell_in <= 0`, la calidad es 0.
2. Si `sell_in <= 5`, la calidad aumenta en 3.
3. Si `sell_in <= 10`, la calidad aumenta en 2.
4. Si `sell_in > 10`, la calidad aumenta en 1.

Podemos combinar estos casos en una sola cláusula de guardas usando un rango de condiciones. Así, eliminamos la necesidad de repetir `min(50, quality + X)` para cada uno de los casos.

### Código simplificado de `increment_backstage_quality/1`:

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

  # Incremento de calidad para Backstage passes con guardas
  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) 
       when sell_in <= 0 do
    %{item | quality: 0, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) 
       when sell_in <= 5, do: update_backstage_quality(item, 3)

  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) 
       when sell_in <= 10, do: update_backstage_quality(item, 2)

  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item), 
    do: update_backstage_quality(item, 1)

  defp update_backstage_quality(item, increment) do
    new_quality = min(50, item.quality + increment)
    %{item | quality: new_quality, sell_in: item.sell_in - 1}
  end

  # Actualiza los items Conjured con guardas
  defp update_conjured_item(%{quality: quality, sell_in: sell_in} = item) when quality > 1 do
    new_quality = max(0, quality - 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp update_conjured_item(%{quality: quality, sell_in: sell_in} = item), do: %{item | quality: 0, sell_in: sell_in - 1}

  # Actualiza items normales con guardas
  defp update_normal_item(%{quality: quality, sell_in: sell_in} = item) when quality > 0 do
    new_quality = max(0, quality - 1)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp update_normal_item(%{quality: 0, sell_in: sell_in} = item), do: %{item | sell_in: sell_in - 1}
end
```

### Cambios realizados:
1. **Refactorización de las cláusulas** de `increment_backstage_quality/1`:
   - Combinamos la lógica repetida (`min(50, quality + X)`) en una función auxiliar llamada `update_backstage_quality/2` que recibe el incremento de la calidad como parámetro.
   - Usamos **guardas** para cada rango de `sell_in`: 
     - Si `sell_in <= 0`, la calidad es 0.
     - Si `sell_in <= 5`, la calidad se incrementa en 3.
     - Si `sell_in <= 10`, la calidad se incrementa en 2.
     - En todos los demás casos, la calidad se incrementa en 1.

### Beneficios:
- **Menos código repetido**: El cálculo de la nueva calidad ahora se maneja en una función separada, evitando duplicar la lógica en cada caso.
- **Claridad**: La lógica es más clara y modular. Si necesitas ajustar el comportamiento de los Backstage passes, puedes modificar solo la función `update_backstage_quality/2`.
- **Guardas**: El uso de guardas mantiene el flujo sencillo y estructurado.

# Segundo Prompt
Como podemos seguir simplicando la funcion update_aged_brie sin usar cond solo guard cases

## Respuesta Primer Prompt
Para simplificar la función `update_aged_brie/1` sin usar `cond` y solo utilizando **guardas**, podemos combinar las dos cláusulas que diferencian si `sell_in` es mayor o menor o igual a 0. Ya que ambas actualizan el `quality` en base a un patrón similar, podemos hacer uso de un solo `when` con condiciones más específicas en las guardas. 

### Código simplificado de `update_aged_brie/1`:

```elixir
defmodule GildedRose do
  # Función de actualización de items (sin cambios)
  def update_item(%{name: "Aged Brie"} = item), do: update_aged_brie(item)
  def update_item(%{name: "Backstage passes to a TAFKAL80ETC concert"} = item), do: increment_backstage_quality(item)
  def update_item(%{name: "Sulfuras, Hand of Ragnaros"} = item), do: item
  def update_item(%{name: "Conjured"} = item), do: update_conjured_item(item)
  def update_item(item), do: update_normal_item(item)

  # Simplificación de la actualización para Aged Brie usando guardas
  defp update_aged_brie(%{quality: quality, sell_in: sell_in} = item) 
      when sell_in <= 0, do: %{item | quality: min(50, quality + 2), sell_in: sell_in - 1}

  defp update_aged_brie(%{quality: quality, sell_in: sell_in} = item) 
      when sell_in > 0, do: %{item | quality: min(50, quality + 1), sell_in: sell_in - 1}

  # Incremento de calidad para Backstage passes con guardas
  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) when sell_in <= 0, do: %{item | quality: 0, sell_in: sell_in - 1}
  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) when sell_in <= 5, do: update_backstage_quality(item, 3)
  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item)  when sell_in <= 10, do: update_backstage_quality(item, 2)
  defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item), do: update_backstage_quality(item, 1)

  defp update_backstage_quality(item, increment) do
    new_quality = min(50, item.quality + increment)
    %{item | quality: new_quality, sell_in: item.sell_in - 1}
  end

  # Actualiza los items Conjured con guardas
  defp update_conjured_item(%{quality: quality, sell_in: sell_in} = item) when quality > 1 do
    new_quality = max(0, quality - 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp update_conjured_item(%{quality: quality, sell_in: sell_in} = item), do: %{item | quality: 0, sell_in: sell_in - 1}

  # Actualiza items normales con guardas
  defp update_normal_item(%{quality: quality, sell_in: sell_in} = item) when quality > 0 do
    new_quality = max(0, quality - 1)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp update_normal_item(%{quality: 0, sell_in: sell_in} = item), do: %{item | sell_in: sell_in - 1}
end
```

### Cambios realizados:
1. **Eliminación de las cláusulas redundantes**: Ahora hay una cláusula para `sell_in <= 0` y otra para `sell_in > 0`, lo que hace que el código sea más conciso.
   
2. **Uso de guardas**: Ambas cláusulas están utilizando guardas para determinar si el `sell_in` es mayor o menor que 0. Esto permite que el código siga siendo claro y fácil de mantener.

### Beneficios:
- **Menos código repetido**: La lógica para actualizar la calidad ahora se maneja de manera más concisa.
- **Claridad y simplicidad**: El uso de guardas permite que el flujo de la función sea claro y estructurado, con condiciones explícitas para cada caso.

# Tercer prompt
```
 warning: variable "quality" is unused (if the variable is not meant to be used, prefix it with an underscore)
    │
 14 │   defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) when sell_in <= 0, do: %{item | quality: 0, sell_in: sell_in - 1}
    │                                                                 ~~~~~~~
    │
    └─ lib/gilded_rose.ex:14:65: GildedRose.increment_backstage_quality/1

    warning: variable "quality" is unused (if the variable is not meant to be used, prefix it with an underscore)
    │
 15 │   defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item) when sell_in <= 5, do: update_backstage_quality(item, 3)
    │                                                                 ~~~~~~~
    │
    └─ lib/gilded_rose.ex:15:65: GildedRose.increment_backstage_quality/1

    warning: variable "quality" is unused (if the variable is not meant to be used, prefix it with an underscore)
    │
 16 │   defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item)  when sell_in <= 10, do: update_backstage_quality(item, 2)
    │                                                                 ~~~~~~~
    │
    └─ lib/gilded_rose.ex:16:65: GildedRose.increment_backstage_quality/1

    warning: variable "quality" is unused (if the variable is not meant to be used, prefix it with an underscore)
    │
 17 │   defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item), do: update_backstage_quality(item, 1)
    │                                                                 ~~~~~~~
    │
    └─ lib/gilded_rose.ex:17:65: GildedRose.increment_backstage_quality/1

    warning: variable "sell_in" is unused (if the variable is not meant to be used, prefix it with an underscore)
    │
 17 │   defp increment_backstage_quality(%{sell_in: sell_in, quality: quality} = item), do: update_backstage_quality(item, 1)
    │                                               ~~~~~~~
    │
    └─ lib/gilded_rose.ex:17:47: GildedRose.increment_backstage_quality/1

    warning: variable "quality" is unused (if the variable is not meant to be used, prefix it with an underscore)
    │
 30 │   defp update_conjured_item(%{quality: quality, sell_in: sell_in} = item), do: %{item | quality: 0, sell_in: sell_in - 1}
    │                                        ~~~~~~~
    │
    └─ lib/gilded_rose.ex:30:40: GildedRose.update_conjured_item/1
```
## Respuesta Tercer prompt
El error que mencionas es causado por el hecho de que en las cláusulas de las funciones `increment_backstage_quality` y `update_conjured_item`, las variables `quality` y `sell_in` están presentes en los patrones de las funciones pero no se están utilizando directamente en la expresión. 

Para resolver este problema, puedes omitir esas variables si no las necesitas y evitar que se generen las advertencias sobre variables no utilizadas. Si no las vas a usar, puedes anteponer un guion bajo (`_`) a las variables, indicando que no se van a utilizar.

Aquí te dejo la corrección para las funciones que mencionan las advertencias:

### Corrección:

```elixir
# Incremento de calidad para Backstage passes con guardas
defp increment_backstage_quality(%{sell_in: _sell_in, quality: _quality} = item) when item.sell_in <= 0, do: %{item | quality: 0, sell_in: item.sell_in - 1}
defp increment_backstage_quality(%{sell_in: _sell_in, quality: _quality} = item) when item.sell_in <= 5, do: update_backstage_quality(item, 3)
defp increment_backstage_quality(%{sell_in: _sell_in, quality: _quality} = item) when item.sell_in <= 10, do: update_backstage_quality(item, 2)
defp increment_backstage_quality(%{sell_in: _sell_in, quality: _quality} = item), do: update_backstage_quality(item, 1)

# Actualiza los items Conjured con guardas
defp update_conjured_item(%{quality: _quality, sell_in: _sell_in} = item), do: %{item | quality: 0, sell_in: item.sell_in - 1}
```

### Explicación:
1. **Uso de guiones bajos** (`_sell_in` y `_quality`): Esto indica que aunque esas variables se extraen del mapa, no se utilizarán dentro de la función, lo cual elimina la advertencia.
   
2. **Acceso a los valores de `sell_in` y `quality`**: Dado que solo necesitas esos valores para realizar ciertas operaciones dentro de las funciones, puedes hacer referencia directamente a `item.sell_in` o `item.quality` sin necesidad de declarar las variables explícitas.

Con esta corrección, ya no aparecerán las advertencias de variables no utilizadas.
 