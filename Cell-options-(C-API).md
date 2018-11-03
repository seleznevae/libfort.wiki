To change cell options one should use functions **ft_set_cell_option** and **ft_set_default_cell_option**:
```C
/* Change cell options for all new tables */
int ft_set_default_cell_option(uint32_t option, int value);
/* Change cell options for the particular table */
int ft_set_cell_option(ft_table_t *table, size_t row, size_t col, uint32_t option, int value);
```

Here is a simple example:
```C
ft_table_t *table = ft_create_table();                                       
ft_set_cell_option(table, 0, FT_ANY_COLUMN, FT_COPT_ROW_TYPE, FT_ROW_HEADER);
ft_write_ln(table, "N", "Driver", "Time", "Avg Speed");                      
                                                                             
ft_write_ln(table, "1", "Ricciardo", "1:25.945", "222.128");                 
ft_write_ln(table, "2", "Hamilton", "1:26.373", "221.027");                  
ft_write_ln(table, "3", "Verstappen", "1:26.469", "220.782");   
/* Set right text alignment for cell(0, 1) */             
ft_set_cell_option(table, 0, 1, FT_COPT_TEXT_ALIGN, FT_ALIGNED_RIGHT);       
/* Set minimum cell width to 30 for cell(0, 1) */
ft_set_cell_option(table, 0, 1, FT_COPT_MIN_WIDTH, 30);                      
                                                                             
printf("%s\n", ft_to_string(table));                                         
ft_destroy_table(table);                                                     
```

```
+---+------------------------------+----------+-----------+
| N |                       Driver | Time     | Avg Speed |
+---+------------------------------+----------+-----------+
| 1 | Ricciardo                    | 1:25.945 | 222.128   |
| 2 | Hamilton                     | 1:26.373 | 221.027   |
| 3 | Verstappen                   | 1:26.469 | 220.782   |
+---+------------------------------+----------+-----------+
```