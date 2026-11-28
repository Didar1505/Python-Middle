# Практическая работа: Ping Pong на Pygame с использованием ООП

**Цель:** создать игру для двух игроков и закрепить работу с классами, объектами, атрибутами и методами Python.

## Шаг 1. Подготовка проекта

Установите библиотеку:

```bash
pip install pygame
```

Создайте файл `main.py`. Добавьте импорты и настройки:

```python
import pygame
import random

pygame.init()

WIDTH, HEIGHT = 800, 500
BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
```

## Шаг 2. Создание класса ракетки `Paddle`

Ракетка хранит положение, скорость и клавиши управления. Методы `move()` и `draw()` отвечают за движение и отображение.

```python
class Paddle:
    def __init__(self, x, y, up_key, down_key):
        self.rect = pygame.Rect(x, y, 15, 100)
        self.speed = 6
        self.up_key = up_key
        self.down_key = down_key

    def move(self):
        keys = pygame.key.get_pressed()
        if keys[self.up_key] and self.rect.top > 0:
            self.rect.y -= self.speed
        if keys[self.down_key] and self.rect.bottom < HEIGHT:
            self.rect.y += self.speed

    def draw(self, screen):
        pygame.draw.rect(screen, WHITE, self.rect)
```

**Проверьте понимание:** почему для двух игроков достаточно одного класса `Paddle`?

## Шаг 3. Создание класса мяча `Ball`

Мяч перемещается, отражается от верхней и нижней границ и от ракеток.

```python
class Ball:
    def __init__(self):
        self.rect = pygame.Rect(390, 240, 20, 20)
        self.speed_x = 5
        self.speed_y = 5

    def move(self):
        self.rect.x += self.speed_x
        self.rect.y += self.speed_y
        if self.rect.top <= 0 or self.rect.bottom >= HEIGHT:
            self.speed_y *= -1

    def check_collision(self, paddle1, paddle2):
        if self.rect.colliderect(paddle1.rect) and self.speed_x < 0:
            self.rect.left = paddle1.rect.right
            self.speed_x *= -1
        if self.rect.colliderect(paddle2.rect) and self.speed_x > 0:
            self.rect.right = paddle2.rect.left
            self.speed_x *= -1

    def reset(self, direction):
        self.rect.center = (WIDTH // 2, HEIGHT // 2)
        self.speed_x = 5 * direction
        self.speed_y = random.choice([-5, 5])

    def draw(self, screen):
        pygame.draw.ellipse(screen, WHITE, self.rect)
```

**Проверьте понимание:** зачем метод `reset()` принимает параметр `direction`?

## Шаг 4. Создание класса игры `Game`

Класс создаёт окно, два объекта ракеток и объект мяча, а также хранит счёт.

```python
class Game:
    def __init__(self):
        self.screen = pygame.display.set_mode((WIDTH, HEIGHT))
        pygame.display.set_caption("Ping Pong OOP")
        self.clock = pygame.time.Clock()
        self.font = pygame.font.SysFont("Arial", 40)
        self.player1 = Paddle(30, 200, pygame.K_w, pygame.K_s)
        self.player2 = Paddle(755, 200, pygame.K_UP, pygame.K_DOWN)
        self.ball = Ball()
        self.score1 = 0
        self.score2 = 0
        self.running = True
```

## Шаг 5. Обработка событий и обновление игры

Добавьте **внутрь класса `Game`** методы `handle_events()` и `update()`:

```python
    def handle_events(self):
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                self.running = False

    def update(self):
        self.player1.move()
        self.player2.move()
        self.ball.move()
        self.ball.check_collision(self.player1, self.player2)

        if self.ball.rect.left >= WIDTH:
            self.score1 += 1
            self.ball.reset(-1)

        if self.ball.rect.right <= 0:
            self.score2 += 1
            self.ball.reset(1)
```

## Шаг 6. Отрисовка игрового поля

Добавьте **внутрь `Game`** метод `draw()`:

```python
    def draw(self):
        self.screen.fill(BLACK)
        self.player1.draw(self.screen)
        self.player2.draw(self.screen)
        self.ball.draw(self.screen)

        pygame.draw.line(
            self.screen, WHITE,
            (WIDTH // 2, 0), (WIDTH // 2, HEIGHT), 2
        )

        text = self.font.render(
            f"{self.score1}     {self.score2}", True, WHITE
        )
        self.screen.blit(
            text, (WIDTH // 2 - text.get_width() // 2, 20)
        )
        pygame.display.update()
```

## Шаг 7. Игровой цикл и запуск

Добавьте **внутрь `Game`** метод `run()`:

```python
    def run(self):
        while self.running:
            self.handle_events()
            if not self.running:
                break
            self.update()
            self.draw()
            self.clock.tick(60)
        pygame.quit()
```

В самом конце файла, **без отступа**, добавьте:

```python
if __name__ == "__main__":
    game = Game()
    game.run()
```

Запустите программу:

```bash
python main.py
```

**Управление:** игрок 1 — `W` и `S`; игрок 2 — стрелки `↑` и `↓`.

## Шаг 8. Проверка и самостоятельная доработка

1. Проверьте движение обеих ракеток и отскок мяча от стен.
2. Проверьте начисление очков и возврат мяча в центр после гола.
3. Добавьте параметр `color` в конструктор `Paddle`, чтобы игроки имели разные цвета.
4. Добавьте условие победы при достижении 5 очков.
5. Дополнительно: создайте `ComputerPaddle(Paddle)` и переопределите метод движения для игры против компьютера.

**Результат:** работающая игра Ping Pong, в которой `Paddle` отвечает за ракетки, `Ball` — за мяч, а `Game` — за управление всей игрой.
