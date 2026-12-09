# Calculator

```
const int total_key_pad_rows = 4;
const int total_key_pad_columns = 4;

const char key_pad_grid[4][4] = {
  {'1', '2', '3', 'A'},
  {'4', '5', '6', 'B'},
  {'7', '8', '9', 'C'},
  {'*', '0', '#', 'D'}
};

const int key_pad_row_pins[] = {9, 8, 7, 6};
const int key_pad_column_pins[] = {5, 4, 3, 2};

const int lcd_enable_pin = A0;
const int lcd_rs_pin = A1;

const int lcd_d4_pin = 10;
const int lcd_d5_pin = 11;
const int lcd_d6_pin = 12;
const int lcd_d7_pin = 13;


struct lcd_data
{
  bool display_on;
  bool show_cursor;
  bool blink_cursor;
  bool cursor_autoscroll;
  bool screen_shift;
};

struct lcd_data lcd_data_state =
{
  false,
  false,
  false,
  false,
  false
};

char get_key_press()
{
  char key_pressed = ' ';
  for (int row = 0; row < total_key_pad_rows; row++)
  {
    digitalWrite(key_pad_row_pins[row], LOW);
    for (int column = 0; column < total_key_pad_columns; column++)
    {
      if (digitalRead(key_pad_column_pins[column]) == LOW)
      {
        key_pressed = key_pad_grid[row][column];
      }
    }
    digitalWrite(key_pad_row_pins[row], HIGH);
  }

  return key_pressed;
}

void write_command(uint8_t command)
{
  uint8_t masked_command = command & 0b00001111;
  digitalWrite(lcd_d4_pin, masked_command & 0b00000001);
  digitalWrite(lcd_d5_pin, masked_command & 0b00000010);
  digitalWrite(lcd_d6_pin, masked_command & 0b00000100);
  digitalWrite(lcd_d7_pin, masked_command & 0b00001000);

  digitalWrite(lcd_enable_pin, HIGH);

  delayMicroseconds(1);

  digitalWrite(lcd_enable_pin, LOW);

  delayMicroseconds(100);
}

void clear_display()
{
  write_command(0b0000);
  write_command(0b0001);
  delay(2);
}

void turn_display_on(bool on)
{
  lcd_data_state.display_on = on;
  uint8_t command = 0b00001000;
  command |= (lcd_data_state.display_on << 2);
  command |= (lcd_data_state.show_cursor << 1);
  command |= (lcd_data_state.blink_cursor);

  write_command(command >> 4);
  write_command(command);
}

void enable_cursor_autoscroll(bool enable)
{
  lcd_data_state.cursor_autoscroll = enable;
  uint8_t command = 0b00000100;
  command |= (lcd_data_state.cursor_autoscroll << 1);
  command |= (lcd_data_state.screen_shift);

  write_command(command >> 4);
  write_command(command);
}

void initialize_lcd()
{
  pinMode(lcd_d4_pin, OUTPUT);
  pinMode(lcd_d5_pin, OUTPUT);
  pinMode(lcd_d6_pin, OUTPUT);
  pinMode(lcd_d7_pin, OUTPUT);
  pinMode(lcd_enable_pin, OUTPUT);
  pinMode(lcd_rs_pin, OUTPUT);

  digitalWrite(lcd_rs_pin, LOW);

  delay(15);
  write_command(0b0011);
  delay(5);
  write_command(0b0011);
  delay(1);
  write_command(0b0011);

  write_command(0b0010);

  write_command(0b0010);
  write_command(0b1000);
  
  turn_display_on(true);
  clear_display();
  enable_cursor_autoscroll(true);
  
  delay(100);
}

void print_char(char character)
{
  digitalWrite(lcd_rs_pin, HIGH);
  uint8_t command = (uint8_t)character;
  write_command(command >> 4);
  write_command(command);
  digitalWrite(lcd_rs_pin, LOW);
}

void print_string(char word[])
{
  for (int i = 0; i < strlen(word); i++)
  {
    print_char(word[i]);
  }
}

void move_cursor_to_position(int row, int column)
{
  if (row > 1)
  {
    row = 1;
  }
  else if (row < 0)
  {
    row = 0;
  }

  if (column > 15)
  {
    column = 15;
  }
  else if (column < 0)
  {
    column = 0;
  }

  uint8_t command = 0b10000000 | ((row << 6) + column);
  write_command(command >> 4);
  write_command(command);
}

void show_cursor(bool show)
{
  lcd_data_state.show_cursor = show;
  uint8_t command = 0b00001000;
  command |= (lcd_data_state.display_on << 2);
  command |= (lcd_data_state.show_cursor << 1);
  command |= (lcd_data_state.blink_cursor);

  write_command(command >> 4);
  write_command(command);
}

void blink_cursor(bool blink)
{
  lcd_data_state.blink_cursor = blink;
  uint8_t command = 0b00001000;
  command |= (lcd_data_state.display_on << 2);
  command |= (lcd_data_state.show_cursor << 1);
  command |= (lcd_data_state.blink_cursor);

  write_command(command >> 4);
  write_command(command);
}

void enable_screen_shift(bool enable)
{
  lcd_data_state.screen_shift = enable;
  uint8_t command = 0b00000100;
  command |= (lcd_data_state.cursor_autoscroll << 1);
  command |= (lcd_data_state.screen_shift);

  write_command(command >> 4);
  write_command(command);
}

void shift_cursor_left()
{
  uint8_t command = 0b00010000;
  write_command(command >> 4);
  write_command(command);
}

void shift_cursor_right()
{
  uint8_t command = 0b00010100;
  write_command(command >> 4);
  write_command(command);
}

void shift_display_left()
{
  uint8_t command = 0b00011000;
  write_command(command >> 4);
  write_command(command);
}

void shift_display_right()
{
  uint8_t command = 0b00011100;
  write_command(command >> 4);
  write_command(command);
}

void setup()
{
  initialize_lcd();
  pinMode(key_pad_column_pins[0], INPUT_PULLUP);
  pinMode(key_pad_column_pins[1], INPUT_PULLUP);
  pinMode(key_pad_column_pins[2], INPUT_PULLUP);
  pinMode(key_pad_column_pins[3], INPUT_PULLUP);
  pinMode(key_pad_row_pins[0], OUTPUT);
  pinMode(key_pad_row_pins[1], OUTPUT);
  pinMode(key_pad_row_pins[2], OUTPUT);
  pinMode(key_pad_row_pins[3], OUTPUT);

  digitalWrite(key_pad_row_pins[0], HIGH);
  digitalWrite(key_pad_row_pins[1], HIGH);
  digitalWrite(key_pad_row_pins[2], HIGH);
  digitalWrite(key_pad_row_pins[3], HIGH);
  Serial.begin(9600);
}

char operation = ' ';
char input_1[16];
char input_2[16];
int input_position = 0;
bool one_number_entered = false;

void loop()
{
  char key_press = get_key_press();

  if (key_press == 'A')
  {
    if (operation == '=')
    {
      operation = '+';
      input_1[input_position] = '\0';
      input_position = 0;
      one_number_entered = true;
      clear_display();
    }
  }
  else if (key_press == 'B')
  {
    if (operation == '=')
    {
      operation = '-';
      input_1[input_position] = '\0';
      input_position = 0;
      one_number_entered = true;
      clear_display();
    }
  }
  else if (key_press == 'C')
  {
    clear_display();
    operation = '=';
    input_position = 0;
    one_number_entered = false;
  }
  else if (key_press == 'D')
  {
    if (operation == '=')
    {
      operation = '/';
      input_1[input_position] = '\0';
      input_position = 0;
      one_number_entered = true;
      clear_display();
    }
  }
  else if (key_press == '*')
  {
    if (operation == '=')
    {
      operation = '*';
      input_1[input_position] = '\0';
      input_position = 0;
      one_number_entered = true;
      clear_display();
    }
  }
  else if (key_press == '#')
  {
    if (operation != '=')
    {
      input_2[input_position] = '\0';
      int number_1 = strtol(input_1, NULL, 10);
      int number_2 = strtol(input_2, NULL, 10);
      Serial.println(number_1);
      Serial.println(number_2);
      float result = 0;
      if (operation == '+')
      {
        result = number_1 + number_2;
      }
      else if (operation == '-')
      {
        result = number_1 - number_2;
      }
      else if (operation == '*')
      {
        result = (float)number_1 * (float)number_2;
      }
      else if (operation == '/' && number_2 != 0)
      {
        result = (float)number_1 / (float)number_2;
      }

      operation = '=';
      char result_string[16];
      dtostrf(result, 16, 2, result_string);
      move_cursor_to_position(1, 0);
      print_string(result_string);
      move_cursor_to_position(0, 0);
      input_position = 0;
      one_number_entered = false;
    }
  }
  else if (key_press != ' ')
  {
    if (!one_number_entered)
    {
      input_1[input_position] = key_press;
    }
    else
    {
      input_2[input_position] = key_press;
    }

    input_position++;
    print_char(key_press);
    delay(300);
  }
  else
  {
    delay(1);
  }
}
```