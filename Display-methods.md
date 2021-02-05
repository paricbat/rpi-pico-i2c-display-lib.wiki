# Display methods
* `void lcd_setAddr(uint8_t addr)` - Sets the I2C address
* `void lcd_clear()` - Clears the display
* `void lcd_setCursor(uint8_t line, uint8_t position)` - Sets the cursor position. (Both start from 0)
* `void lcd_write(char val)` - Prints out a char.
* `void lcd_print(const char* s)` - Prints out a string.
* `void lcd_createChar(uint8_t location, uint8_t charmap[])` - Saves a custom character into a location (0-7). You can generate one here (Use Hex and replace byte with uint8_t): https://maxpromer.github.io/LCD-Character-Creator/
* `void lcd_home()` - Sets the cursor position to 0,0.
* `void lcd_init(uint8_t sda, uint8_t scl)` - Initializes the display.