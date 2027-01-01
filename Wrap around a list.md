Wrap around the list. It can behave differently in different languages. Depending if the language uses floor division or truncation. Python uses floor so it will wrap around downwards nicely. GD script for example uses truncation and it will give negative index when below 0. This isn't a problem as it supports negative index in list but not every language does.
```python
index = (index + 1) % len(items)
index = (index - 1) % len(items)
```

```python
items = ['a', 'b', 'c', 'd']
index = 0
  
for i in range(len(items) * 3):
    index = (index + 1) % len(items)
    print(f'Item in the list: {items[index]}')
    print(f'{index=}')

"""
Use
index = (index + 1) % len(items)
index = (index - 1) % len(items)
to rap around the list up or down
"""
```

Alternatively you can use **`if`** statement.
```python
if index > len(items):
	index = 0
```
This might be better if you want to know when the list have finished. For example if you cycled through inventory and want to identify it by playing a sound