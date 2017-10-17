## Worksheets

### Get a range of cells
```
cells = worksheet.range('A1:C7')
cells = worksheet.range('R1C1:R1C7')
```

### Modifying then saving
```
for cell in cells:
    cell.value = 'O_o'

worksheet.update_cells(cells)
```

### Adding a row to the end of the worksheet (after blank rows)
```
worksheet.append_row(['Dude', 'x', '8/', '9/', '8-', 'x', 'x', '9/', '9/', 'x', 'x9/', '202'])
```