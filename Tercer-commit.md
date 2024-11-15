# Primer Prompt
Ahora de este codigo quiero seguir refactorizando y si podemos transformar el update_aged_brie en diferentes  guard functions en vez de usar if or cond

## Respuesta Primer Prompt
Para refactorizar el código y evitar el uso de `if` o `cond` en la función `update_aged_brie`, podemos usar "guard clauses" en lugar de estas estructuras de control. En Elixir, las guardas se usan para hacer coincidir patrones basados en condiciones adicionales, lo que permite un código más limpio y expresivo.

Vamos a modificar la función `update_aged_brie` para usar guard clauses. También podemos refactorizar la función `update_item` de forma similar para hacerla más modular y clara.

### Refactorización:

1. **`update_item`**: Transformaremos `update_item` para llamar a diferentes funciones para cada tipo de item basado en su nombre.
   
2. **`update_aged_brie`**: Utilizaremos guardas para diferenciar cuándo el `sell_in` es menor o igual a 0 y cuándo es mayor a 0.

### Código refactorizado:

```elixir
defmodule GildedRose do
  # Función que actualiza la calidad de los items
  def update_item(item) do
    cond do
      item.name == "Aged Brie" -> update_aged_brie(item)
      item.name == "Backstage passes to a TAFKAL80ETC concert" -> increment_backstage_quality(item)
      item.name == "Sulfuras, Hand of Ragnaros" -> item
      item.name == "Conjured" -> update_conjured_item(item)
      true -> update_normal_item(item)
    end
  end

  # Actualización para Aged Brie con guardas
  defp update_aged_brie(%{quality: quality, sell_in: sell_in} = item) when sell_in <= 0 do
    new_quality = min(50, quality + 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp update_aged_brie(%{quality: quality, sell_in: sell_in} = item) when sell_in > 0 do
    new_quality = min(50, quality + 1)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  # Incrementa la calidad de Backstage passes
  defp increment_backstage_quality(%{name: "Backstage passes to a TAFKAL80ETC concert", sell_in: sell_in, quality: quality} = item) do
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

### Explicación de cambios:

1. **Guard clauses en `update_aged_brie`**: En lugar de usar un `if`, ahora tenemos dos cláusulas de función (`defp`) con guardas. Una para cuando el `sell_in` es menor o igual a 0 y otra para cuando es mayor a 0. Cada una incrementa la calidad de manera diferente.
   - `defp update_aged_brie(..., sell_in: sell_in) when sell_in <= 0`: Esta función maneja el caso cuando `sell_in` es menor o igual a 0.
   - `defp update_aged_brie(..., sell_in: sell_in) when sell_in > 0`: Esta función maneja el caso cuando `sell_in` es mayor a 0.

2. **Modularización**: La función `update_item` mantiene su lógica clara, llamando a diferentes funciones privadas según el nombre del item.

### Beneficios:
- **Claridad**: Ahora la función `update_aged_brie` está dividida en dos partes, lo que hace más clara la intención de cada caso.
- **Eliminación de cond y if**: Usamos el poder de las guardas para manejar las condiciones de manera más limpia.
  
Este enfoque sigue respetando la programación funcional y mejora la legibilidad del código. Puedes aplicar este tipo de refactorización a otras partes del código si es necesario.

# Segundo Prompt
Ahora de este codigo quiero seguir refactorizando y si podemos transformar el increment_backstage_quality en diferentes  guard functions en vez de usar if or cond

## Respuesta Segundo Prompt
Claro, podemos refactorizar la función `increment_backstage_quality` utilizando guard clauses en lugar de un `cond`. De esta manera, separaremos cada caso de forma más modular y clara.

### Refactorización con guardas para `increment_backstage_quality`:

Vamos a dividir las condiciones de `backstage_passes` en diferentes funciones, cada una con un guarda para gestionar las diferentes situaciones (`sell_in <= 0`, `sell_in <= 5`, `sell_in <= 10`, etc.). De esta manera, podemos evitar el uso de `cond`.

### Código refactorizado:

```elixir
defmodule GildedRose do
  # Función que actualiza la calidad de los items
  def update_item(item) do
    cond do
      item.name == "Aged Brie" -> update_aged_brie(item)
      item.name == "Backstage passes to a TAFKAL80ETC concert" -> increment_backstage_quality(item)
      item.name == "Sulfuras, Hand of Ragnaros" -> item
      item.name == "Conjured" -> update_conjured_item(item)
      true -> update_normal_item(item)
    end
  end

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
  defp increment_backstage_quality(%{name: "Backstage passes to a TAFKAL80ETC concert", sell_in: sell_in, quality: quality} = item)
       when sell_in <= 0 do
    %{item | quality: 0, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{name: "Backstage passes to a TAFKAL80ETC concert", sell_in: sell_in, quality: quality} = item)
       when sell_in <= 5 do
    new_quality = min(50, quality + 3)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{name: "Backstage passes to a TAFKAL80ETC concert", sell_in: sell_in, quality: quality} = item)
       when sell_in <= 10 do
    new_quality = min(50, quality + 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{name: "Backstage passes to a TAFKAL80ETC concert", sell_in: sell_in, quality: quality} = item) do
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

### Explicación de cambios:

1. **`increment_backstage_quality` con guardas**: 
   - Hemos creado cuatro funciones privadas (`defp`) para manejar los diferentes casos de `Backstage passes`. 
   - Cada una de estas funciones tiene un guarda que filtra según el valor de `sell_in`, y dentro de cada guarda se actualiza la calidad del item y se decrementa el `sell_in` de forma adecuada:
     - **Cuando `sell_in <= 0`**: La calidad se establece en 0.
     - **Cuando `sell_in <= 5`**: La calidad se incrementa en 3 (hasta un máximo de 50).
     - **Cuando `sell_in <= 10`**: La calidad se incrementa en 2 (hasta un máximo de 50).
     - **Cuando `sell_in > 10`**: La calidad se incrementa en 1 (hasta un máximo de 50).

2. **Modularización**: Ahora cada condición de `Backstage passes` está claramente separada, y se gestionan de manera más estructurada y modular mediante el uso de las guardas.

3. **Eliminación del `cond`**: El uso de guardas hace que el código sea más directo y expresivo, sin necesidad de utilizar un `cond` para evaluar las distintas condiciones.

### Beneficios:
- **Claridad**: La refactorización hace más claro el flujo de lógica de la función `increment_backstage_quality`.
- **Modularidad**: Cada condición de `Backstage passes` está separada, lo que facilita su comprensión y mantenimiento.
- **Legibilidad**: El código es más fácil de leer, ya que cada situación está encapsulada de forma clara mediante guardas.

Este enfoque continúa con la programación funcional y mejora la legibilidad al manejar de manera explícita las condiciones para actualizar los elementos de `Backstage passes`.

# Tercer Prompt
Ahora de este codigo quiero seguir refactorizando y si podemos transformar el update_item en diferentes  guard functions en vez de usar if or cond

## Respuesta Tercer Prompt
Claro, para refactorizar la función `update_item` y evitar el uso de `cond`, podemos aplicar guard clauses, dividiendo la lógica en funciones separadas para cada tipo de artículo. Cada función se encargará de manejar el caso específico basado en el nombre del ítem. 

De esta forma, se mantendrá el principio de responsabilidad única, y el código será más limpio y modular.

### Código refactorizado:

```elixir
defmodule GildedRose do
  # Función que actualiza la calidad de los items
  def update_item(item) do
    update_item_by_name(item)
  end

  # Guard para manejar Aged Brie
  defp update_item_by_name(%{name: "Aged Brie"} = item) do
    update_aged_brie(item)
  end

  # Guard para manejar Backstage passes
  defp update_item_by_name(%{name: "Backstage passes to a TAFKAL80ETC concert"} = item) do
    increment_backstage_quality(item)
  end

  # Guard para manejar Sulfuras
  defp update_item_by_name(%{name: "Sulfuras, Hand of Ragnaros"} = item) do
    item
  end

  # Guard para manejar Conjured
  defp update_item_by_name(%{name: "Conjured"} = item) do
    update_conjured_item(item)
  end

  # Guard para manejar items normales
  defp update_item_by_name(item) do
    update_normal_item(item)
  end

  # Actualización para Aged Brie
  defp update_aged_brie(%{quality: quality, sell_in: sell_in} = item) when sell_in <= 0 do
    new_quality = min(50, quality + 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp update_aged_brie(%{quality: quality, sell_in: sell_in} = item) when sell_in > 0 do
    new_quality = min(50, quality + 1)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  # Incrementa la calidad de Backstage passes con guardas
  defp increment_backstage_quality(%{name: "Backstage passes to a TAFKAL80ETC concert", sell_in: sell_in, quality: quality} = item)
       when sell_in <= 0 do
    %{item | quality: 0, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{name: "Backstage passes to a TAFKAL80ETC concert", sell_in: sell_in, quality: quality} = item)
       when sell_in <= 5 do
    new_quality = min(50, quality + 3)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{name: "Backstage passes to a TAFKAL80ETC concert", sell_in: sell_in, quality: quality} = item)
       when sell_in <= 10 do
    new_quality = min(50, quality + 2)
    %{item | quality: new_quality, sell_in: sell_in - 1}
  end

  defp increment_backstage_quality(%{name: "Backstage passes to a TAFKAL80ETC concert", sell_in: sell_in, quality: quality} = item) do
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

1. **Refactorización de `update_item`**:
   - La lógica de actualización de ítems se ha delegado a la nueva función `update_item_by_name/1`, la cual usa **guard clauses** para manejar los diferentes casos. Dependiendo del nombre del ítem (`item.name`), se llama a la función correspondiente.
   - Cada caso (como "Aged Brie", "Backstage passes", etc.) se maneja con una guard clause separada, mejorando la claridad del código.

2. **Uso de guardas para cada tipo de ítem**:
   - **`update_item_by_name/1`** tiene una guarda para cada tipo de ítem:
     - **Aged Brie**: Llama a `update_aged_brie`.
     - **Backstage passes**: Llama a `increment_backstage_quality`.
     - **Sulfuras**: No hace ningún cambio en el ítem.
     - **Conjured**: Llama a `update_conjured_item`.
     - **Items normales**: Llama a `update_normal_item`.

3. **Modularización y claridad**:
   - Ahora, el código es más fácil de seguir, porque cada tipo de ítem tiene su propia función que maneja solo ese caso específico.
   - Esto evita el uso de `cond`, haciendo que el código sea más legible y fácil de mantener.

4. **Optimización**:
   - Cada función que actualiza el ítem ahora está completamente separada y utiliza las guard clauses para manejar las condiciones, lo que mejora la organización y la extensibilidad del código.

### Beneficios:

- **Claridad**: Cada caso está explícitamente manejado por su propia función, lo que facilita la comprensión del código.
- **Modularidad**: El código es más fácil de extender, agregar nuevos tipos de ítems o cambiar la lógica de cada tipo de ítem sin afectar a los demás.
- **Mantenibilidad**: El uso de guardas y funciones separadas mejora la mantenibilidad, ya que cada parte del código tiene una responsabilidad claramente definida.

Este enfoque hace que el código sea más alineado con la programación funcional, respetando el principio de que una función debe hacer una cosa y hacerla bien.