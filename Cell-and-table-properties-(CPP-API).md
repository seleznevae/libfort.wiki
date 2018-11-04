
## Cell properties
By default all cells created in **libfort** tables will have the same properties. So for example if you want your first row to be a header for your table you should explicitly specify corresponding options.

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