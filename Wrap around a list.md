Wrap around the list. It can behave diferently in diferent languages. Depending if the lang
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