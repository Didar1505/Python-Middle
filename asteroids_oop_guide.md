# Практическая работа: игра Asteroids на Pygame с использованием ООП

**Цель:** поэтапно создать простую игру, в которой космический корабль перемещается, стреляет и уничтожает астероиды. Закрепить классы, объекты, конструктор `__init__()`, атрибуты и методы.

**Управление:** `←` и `→` — движение; `Пробел` — выстрел. При столкновении с астероидом игра завершается.

## Шаг 1. Подготовка проекта

Установите библиотеку:

```bash
pip install pygame
```

Создайте файл `main.py`. В начале файла напишите:

```python
import pygame
import random

pygame.init()

WIDTH, HEIGHT = 800, 600
BLACK = (10, 10, 25)
WHITE = (255, 255, 255)
BLUE = (80, 180, 255)
GRAY = (160, 160, 160)
```

## Шаг 2. Создание корабля — класс `Player`

Добавьте класс после констант:

```python
class Player:
    def __init__(self):
        self.rect = pygame.Rect(WIDTH // 2 - 20, HEIGHT - 70, 40, 30)
        self.speed = 6

    def move(self):
        keys = pygame.key.get_pressed()
        if keys[pygame.K_LEFT]:
            self.rect.x -= self.speed
        if keys[pygame.K_RIGHT]:
            self.rect.x += self.speed
        self.rect.clamp_ip(pygame.Rect(0, 0, WIDTH, HEIGHT))

    def draw(self, screen):
        pygame.draw.polygon(screen, BLUE, [
            (self.rect.centerx, self.rect.top),
            (self.rect.left, self.rect.bottom),
            (self.rect.right, self.rect.bottom)
        ])
```

**Проверьте понимание:** какие атрибуты принадлежат каждому объекту `Player`? Что делает метод `clamp_ip()`?

## Шаг 3. Создание пули — класс `Bullet`

```python
class Bullet:
    def __init__(self, x, y):
        self.rect = pygame.Rect(x - 3, y, 6, 14)
        self.speed = 9

    def move(self):
        self.rect.y -= self.speed

    def draw(self, screen):
        pygame.draw.rect(screen, WHITE, self.rect)
```

Пуля появляется у носа корабля и движется вверх. В игре будет список пуль: `self.bullets`.

## Шаг 4. Создание астероида — класс `Asteroid`

```python
class Asteroid:
    def __init__(self):
        size = random.randint(25, 55)
        x = random.randint(0, WIDTH - size)
        self.rect = pygame.Rect(x, -size, size, size)
        self.speed = random.randint(2, 5)

    def move(self):
        self.rect.y += self.speed

    def draw(self, screen):
        pygame.draw.ellipse(screen, GRAY, self.rect)
```

Астероиды создаются над экраном и падают вниз. Размер, положение и скорость выбираются случайно.

## Шаг 5. Создание игры — класс `Game`

Добавьте класс, который объединяет все объекты:

```python
class Game:
    def __init__(self):
        self.screen = pygame.display.set_mode((WIDTH, HEIGHT))
        pygame.display.set_caption("Asteroids OOP")
        self.clock = pygame.time.Clock()
        self.font = pygame.font.SysFont("Arial", 30)
        self.player = Player()
        self.bullets = []
        self.asteroids = []
        self.score = 0
        self.spawn_timer = 0
        self.running = True
        self.game_over = False
```

**Обратите внимание:** `Game` содержит один объект `Player`, а пули и астероиды хранит в списках.

## Шаг 6. Обработка событий и выстрелов

Внутрь класса `Game` добавьте метод:

```python
    def handle_events(self):
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                self.running = False
            if event.type == pygame.KEYDOWN and not self.game_over:
                if event.key == pygame.K_SPACE:
                    self.bullets.append(Bullet(
                        self.player.rect.centerx,
                        self.player.rect.top
                    ))
```

Каждое нажатие пробела создаёт **новый объект** `Bullet`.

## Шаг 7. Движение, столкновения и счёт

Внутрь класса `Game` добавьте:

```python
    def update(self):
        if self.game_over:
            return

        self.player.move()

        self.spawn_timer += 1
        if self.spawn_timer >= 40:
            self.asteroids.append(Asteroid())
            self.spawn_timer = 0

        for bullet in self.bullets[:]:
            bullet.move()
            if bullet.rect.bottom < 0:
                self.bullets.remove(bullet)

        for asteroid in self.asteroids[:]:
            asteroid.move()
            if asteroid.rect.top > HEIGHT:
                self.asteroids.remove(asteroid)
                continue

            if asteroid.rect.colliderect(self.player.rect):
                self.game_over = True

            for bullet in self.bullets[:]:
                if asteroid.rect.colliderect(bullet.rect):
                    self.bullets.remove(bullet)
                    self.asteroids.remove(asteroid)
                    self.score += 1
                    break
```

`colliderect()` проверяет столкновения. Копии списков (`[:]`) позволяют безопасно удалять объекты во время обхода. За уничтоженный астероид начисляется одно очко.

## Шаг 8. Отрисовка и игровой цикл

Добавьте в класс `Game` ещё два метода:

```python
    def draw(self):
        self.screen.fill(BLACK)
        self.player.draw(self.screen)

        for bullet in self.bullets:
            bullet.draw(self.screen)
        for asteroid in self.asteroids:
            asteroid.draw(self.screen)

        score_text = self.font.render(f"Score: {self.score}", True, WHITE)
        self.screen.blit(score_text, (15, 15))

        if self.game_over:
            text = self.font.render("GAME OVER", True, WHITE)
            self.screen.blit(text, text.get_rect(center=(WIDTH // 2, HEIGHT // 2)))

        pygame.display.flip()

    def run(self):
        while self.running:
            self.handle_events()
            self.update()
            self.draw()
            self.clock.tick(60)
        pygame.quit()
```

В самом конце файла, **без отступа**, напишите:

```python
if __name__ == "__main__":
    game = Game()
    game.run()
```

Запустите игру:

```bash
python main.py
```

## Задания для самостоятельной работы

1. Измените цвет и скорость корабля через атрибуты класса `Player`.
2. Добавьте в класс `Bullet` атрибут `color` и сделайте пули жёлтыми.
3. Уменьшите интервал появления астероидов с 40 до 25 кадров.
4. Начисляйте 10 очков за уничтожение одного астероида.
5. **Дополнительно:** создайте метод `restart()` класса `Game` для перезапуска игры клавишей `R`.

**Итог:** игра использует четыре класса: `Player`, `Bullet`, `Asteroid`, `Game`. Классы описывают поведение объектов, а `Game` управляет их взаимодействием.
