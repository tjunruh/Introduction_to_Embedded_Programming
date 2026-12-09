# Speedster Game

```
const int lcd_enable_pin = A0;
const int lcd_rs_pin = A1;

const int lcd_d4_pin = 10;
const int lcd_d5_pin = 11;
const int lcd_d6_pin = 12;
const int lcd_d7_pin = 13;

int obstacles[2][16] = {0};
int player_line = 0;
const int minimum_gap = 4;

const int joystick_half_level = 511;
const int joystick_deadzone = 30;

bool generate_obstacle(int updated_obstacles[][16])
{
  bool generate = random(0, 2);
  if (generate)
  {
    int line = random(0, 2);
    updated_obstacles[line][15] = 1;
  }

  return generate;
}

void move_obstacles(int moved_obstacles[][16])
{
  for (int i = 0; i < 2; i++)
  {
    for (int j = 0; j < 15; j++)
    {
      moved_obstacles[i][j] = moved_obstacles[i][j + 1];
    }
  }

  moved_obstacles[0][15] = 0;
  moved_obstacles[1][15] = 0;
}

void clear_obstacles(int cleared_obstacles[][16])
{
  for (int i = 0; i < 2; i++)
  {
    for (int j = 0; j < 16; j++)
    {
      cleared_obstacles[i][j] = 0;
    }
  }
}

void set_player_line(int line)
{
  if (line >= 0 && line < 2)
  {
    player_line = line;
  }
}

char get_joystick_direction()
{
  int direction = ' ';
  int level = analogRead(A2);
  
  if (level > (joystick_half_level + joystick_deadzone))
  {
    direction = 'l';
  }
  else if (level < (joystick_half_level - joystick_deadzone))
  {
    direction = 'r';
  }

  return direction;
}

void refresh_display(int obstacles[][16], int player_line)
{
  clear_display();
  for (int i = 0; i < 2; i++)
  {
    for (int j = 0; j < 16; j++)
    {
      if (obstacles[i][j] == 1)
      {
        move_cursor_to_position(i, j);
        print_char('#');
      }
    }
  }

  move_cursor_to_position(player_line, 0);
  if (obstacles[player_line][0] == 1)
  {
    print_char('@');
  }
  else
  {
    print_char('*');
  }
}

bool collision(int obstacles[][16], int player_line)
{
  if (obstacles[player_line][0] == 1)
  {
    return true;
  }
  else
  {
    return false;
  }
}

void wait_for_joystick_press()
{
  int previous_state = 0;
  int state = 1;

  while (true)
  {
    previous_state = state;
    state = digitalRead(8);

    if (state == 0 && previous_state == 1)
    {
      break;
    }
    else
    {
      delay(100);
    }
  }
}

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

long start_time;
long level_start_time;

void setup()
{
  initialize_lcd();
  pinMode(8, INPUT_PULLUP);
  randomSeed(analogRead(0));
  start_time = millis();
  level_start_time = millis();
}

int refresh_rate = 3;
int loop_count = 0;
int gap = minimum_gap;
int delay_time = 100;
long level_length = 2000;

void loop()
{
  if (millis() - level_start_time > level_length)
  {
    if (delay_time > 10)
    {
      delay_time--;
    }

    level_start_time = millis();
  }

  char direction = get_joystick_direction();
  if (direction == 'r')
  {
    player_line = 1;
  }
  else if (direction == 'l')
  {
    player_line = 0;
  }

  if (loop_count == refresh_rate)
  {
    loop_count = 0;
    gap--;
    move_obstacles(obstacles);
    if (gap <= 0)
    {
      bool obstacle = generate_obstacle(obstacles);
      if (obstacle)
      {
        gap = minimum_gap;
      }
    }
  }

  refresh_display(obstacles, player_line);
  if (collision(obstacles, player_line))
  {
    long survival_time = (millis() - start_time) / 1000;
    char survival_time_string[6];
    ltoa(survival_time, survival_time_string, 10);
    char game_over_message[18] = "Game Over: ";
    strcat(game_over_message, survival_time_string);
    clear_obstacles(obstacles);
    clear_display();
    print_string(game_over_message);
    wait_for_joystick_press();
    start_time = millis();
    level_start_time = millis();
    delay_time = 100;
  }

  loop_count++;

  delay(delay_time);
}
```