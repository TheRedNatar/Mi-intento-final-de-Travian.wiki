table_name: snapshot.c6bert

format: compresed bert 

description: The map.sql file processed with extra fields

table:
```elixir
  @type enriched_row :: %{
          grid_position: grid_position(),
          x: x(),
          y: y(),
          tribe: tribe_integer(),
          village_id: village_server_id(),
          village_name: village_name(),
          player_id: player_server_id(),
          player_name: player_name(),
          alliance_id: alliance_server_id(),
          alliance_name: alliance_name(),
          population: population(),
          region: region(),
          is_capital: is_capital(),
          is_city: is_city(),
          victory_points: victory_points()
        }
```

example:
```elixir

```