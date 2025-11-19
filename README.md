# Pygame
Pygame project for university tasks
import pygame
from time import sleep

# === Налаштування вікна ===
WIDTH, HEIGHT = 800, 600
win = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Arkanoid — Your score!")

# Кольори
black = (0, 0, 0)
white = (255, 255, 255)

# М'яч
x = WIDTH // 2
y = HEIGHT // 2
radius = 12
vx = 5
vy = 5

# Майданчик (платформа)
plat_width = 120
plat_height = 15
xp = (WIDTH - plat_width) // 2
yp = HEIGHT - 50
vp = 12  # швидкість платформи

# Рахунок
score = 0

# Шрифт
pygame.font.init()
font_small = pygame.font.SysFont("Arial", 30)
font_big = pygame.font.SysFont("Arial", 60)

clock = pygame.time.Clock()
running = True

while running:
    clock.tick(60)

    # Обробка подій
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # Керування платформою
    keys = pygame.key.get_pressed()
    if keys[pygame.K_LEFT] and xp > 0:
        xp -= vp
    if keys[pygame.K_RIGHT] and xp < WIDTH - plat_width:
        xp += vp

    # Рух м'яча
    x += vx
    y += vy

    # Відбиття від стін
    if x <= radius or x >= WIDTH - radius:
        vx = -vx
    if y <= radius:
        vy = -vy

    # Відбиття від платформи
    if (yp <= y + radius <= yp + plat_height + 5 and 
        yp - 20 <= y + radius and 
        xp <= x <= xp + plat_width):

        vy = -vy
        vx *= 1.5   # +50% швидкості
        vy *= 1.5
        score += 1

    # Програш — м'яч пролетів повз
    if y - radius > HEIGHT:
        win.fill(black)
        text = font_big.render(f"Your score: {score}", True, white)
        win.blit(text, (WIDTH // 2 - text.get_width() // 2, HEIGHT // 3))
        pygame.display.update()
        sleep(3)
        running = False

    # Малювання
    win.fill(black)
    pygame.draw.circle(win, white, (int(x), int(y)), radius)
    pygame.draw.rect(win, white, (xp, yp, plat_width, plat_height))
    
    # Поточний рахунок
    score_text = font_small.render(f"Score: {score}", True, white)
    win.blit(score_text, (10, 10))

    pygame.display.update()

pygame.quit()
