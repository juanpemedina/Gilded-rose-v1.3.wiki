# Primer prompt
Considera el siguiente programa escrito en el lenguaje Elixir
El codigo es dificil de entender. Quiero refactorizarlo, pero lo quiero hacer paso a paso. Puedes selecionar un fragmento pequeño de codigo y sugerirme una posible transformacion . Considera como factor importante que el codigo refactorizado sea en programacion funcional. No transformes todo el codigo, lo quiero hacer paso a paso

## Resuesta primer prompt
Para comenzar a refactorizar este código paso a paso, seleccionemos un fragmento pequeño y refactoricémoslo en base a programación funcional, asegurándonos de mejorar la claridad y modularidad.

Un buen punto de inicio es abstraer la lógica que decrementa la calidad de un ítem genérico. Actualmente, está dispersa en varias partes del código. Extraeremos esta lógica en una función separada.

### Fragmento seleccionado
```elixir
if item.quality > 0 do
  if item.name != "Sulfuras, Hand of Ragnaros" do
    %{item | quality: item.quality - 1}
  else
    item
  end
else
  item
end
```

### Nueva función
```elixir
defp decrement_quality(item) do
  if item.quality > 0 and item.name != "Sulfuras, Hand of Ragnaros" do
    %{item | quality: item.quality - 1}
  else
    item
  end
end
```

### Código refactorizado
Reemplazamos el fragmento original con una llamada a la nueva función `decrement_quality/1`:

```elixir
def update_item(item) do
  item = cond do
    item.name != "Aged Brie" && item.name != "Backstage passes to a TAFKAL80ETC concert" ->
      decrement_quality(item)
    true ->
      cond do
        item.quality < 50 ->
          item = %{item | quality: item.quality + 1}
          cond do
            item.name == "Backstage passes to a TAFKAL80ETC concert" ->
              item = cond do
                item.sell_in < 11 ->
                  cond do
                    item.quality < 50 ->
                      %{item | quality: item.quality + 1}
                    true -> item
                  end
                true -> item
              end
              cond do
                item.sell_in < 6 ->
                  cond do
                    item.quality < 50 ->
                      %{item | quality: item.quality + 1}
                    true -> item
                  end
                true -> item
              end
            true -> item
          end
        true -> item
      end
  end
  ...
end
```

### Código eliminado
```elixir
if item.quality > 0 do
  if item.name != "Sulfuras, Hand of Ragnaros" do
    %{item | quality: item.quality - 1}
  else
    item
  end
else
  item
end
```

### Siguiente paso
Podemos continuar con otras refactorizaciones pequeñas, como abstraer la lógica de incremento de calidad o el manejo de `Backstage passes`. Esto nos permitirá reorganizar y simplificar gradualmente el código.

# Segundo prompt
No estas usando programacion funcional

## Respuesta segundo prompt

Tienes toda la razón, y vamos a corregirlo utilizando un enfoque verdaderamente funcional. En lugar de usar condicionales anidados o mutaciones aparentes, abstraeremos una lógica más clara basada en funciones puras, aprovechando **pattern matching** y el pipeline de Elixir para mantener la funcionalidad completamente funcional.

### Fragmento seleccionado
Vamos a transformar este fragmento de código para que sea más funcional y elimine el uso de condicionales imperativos como `if` y `cond`.  

Fragmento actual:  
```elixir
if item.quality > 0 do
  if item.name != "Sulfuras, Hand of Ragnaros" do
    %{item | quality: item.quality - 1}
  else
    item
  end
else
  item
end
```

### Nueva solución funcional
Creamos una función privada pura que usa **pattern matching** para manejar la lógica de decremento de calidad:

```elixir
defp decrement_quality(%{name: "Sulfuras, Hand of Ragnaros"} = item), do: item
defp decrement_quality(%{quality: 0} = item), do: item
defp decrement_quality(item), do: %{item | quality: item.quality - 1}
```

### Código refactorizado
Reemplazamos la lógica original con una llamada a esta función:

```elixir
def update_item(item) do
  item = cond do
    item.name != "Aged Brie" && item.name != "Backstage passes to a TAFKAL80ETC concert" ->
      decrement_quality(item)
    true ->
      cond do
        item.quality < 50 ->
          item = %{item | quality: item.quality + 1}
          cond do
            item.name == "Backstage passes to a TAFKAL80ETC concert" ->
              item = cond do
                item.sell_in < 11 ->
                  cond do
                    item.quality < 50 ->
                      %{item | quality: item.quality + 1}
                    true -> item
                  end
                true -> item
              end
              cond do
                item.sell_in < 6 ->
                  cond do
                    item.quality < 50 ->
                      %{item | quality: item.quality + 1}
                    true -> item
                  end
                true -> item
              end
            true -> item
          end
        true -> item
      end
  end
  ...
end
```

### Código eliminado
```elixir
if item.quality > 0 do
  if item.name != "Sulfuras, Hand of Ragnaros" do
    %{item | quality: item.quality - 1}
  else
    item
  end
else
  item
end
```

### Siguientes pasos
1. Abstraer la lógica de incremento de calidad en una función funcional.
2. Manejar casos especiales como `Backstage passes` con funciones pequeñas, evitando el uso de `cond`. 
3. Refactorizar progresivamente hasta que cada parte del código sea legible y modular. 

¿Te gustaría que avancemos con otro fragmento?