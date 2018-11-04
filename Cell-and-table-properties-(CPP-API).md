
## Cell properties
By default all cells created in **libfort** tables will have the same properties. 

To change cell properties one should use functions `set_cell_{property_name}`:
```C++
bool set_cell_min_width(size_t row, size_t col, unsigned value);
bool set_cell_text_align(size_t row, size_t col, enum TextAlign value);
bool set_cell_top_padding(size_t row, size_t col, unsigned value);
bool set_cell_bottom_padding(size_t row, size_t col, unsigned value);
bool set_cell_left_padding(size_t row, size_t col, unsigned value);
bool set_cell_right_padding(size_t row, size_t col, unsigned value);
bool set_cell_empty_str_height(size_t row, size_t col, unsigned value);
bool set_cell_row_type(size_t row, size_t col, enum RowType value);
```

To change cell properties for all cells in the row, in the column or for the entire table use macros `FT_ANY_COLUMN` and `FT_ANY_ROW`:

| Example                                                               | Use case                                 |
| --------------------------------------------------------------------- |:-----------------------------------------|
| `ft_set_cell_prop(table, row, FT_ANY_COLUMN, property, value)`        | Set property for all cells in the row    |
| `ft_set_cell_prop(table, FT_ANY_ROW, col, property, value)`           | Set property for all cells in the column |
| `ft_set_cell_prop(table, FT_ANY_ROW, FT_ANY_COLUMN, property, value)` | Set property for all cells in the table  |


Example:
```C++
fort::Table table;                                                        
// Fill table with data                                                   
table << fort::header                                                     
    << "Rank" << "Title" << "Year" << "Rating" << fort::endr              
    << "1" << "The Shawshank Redemption" << "1994" << "9.5" << fort::endr 
    << "2" << "12 Angry Men" << "1957" << "8.8" << fort::endr             
    << "3" << "It's a Wonderful Life" << "1946" << "8.6" << fort::endr    
    << fort::endr;                                                        
                                                                          
table.set_cell_min_width(0, 0, 20);                                       
table.set_cell_text_align(FT_ANY_ROW, 1, fort::TextAlign::Center);        
table.set_cell_left_padding(3, 3, 15);                                    
                                                                          
std::cout << table.to_string() << std::endl;                              
```

Output:
```
+--------------------+--------------------------+------+-------------------+
| Rank               |          Title           | Year | Rating            |
+--------------------+--------------------------+------+-------------------+
| 1                  | The Shawshank Redemption | 1994 | 9.5               |
| 2                  |       12 Angry Men       | 1957 | 8.8               |
| 3                  |  It's a Wonderful Life   | 1946 |               8.6 |
+--------------------+--------------------------+------+-------------------+
```