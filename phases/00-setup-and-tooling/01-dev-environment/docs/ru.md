# Среда разработки

> Инструменты формируют мышление. Настройте их один раз — и настройте правильно.

**Тип:** Практический
**Языки:** Python, Node.js, Rust
**Требования:** Нет
**Время:** ~45 минут

## Цели обучения

- Установить цепочки инструментов Python 3.11+, Node.js 20+ и Rust с нуля
- Настроить виртуальные окружения и менеджеры пакетов для воспроизводимых сборок
- Проверить доступ к GPU через CUDA/MPS и выполнить тестовую операцию с тензором
- Понять четырёхуровневый стек: система, пакеты, среды выполнения, AI-библиотеки

## Проблема

Вам предстоит изучить AI-инжиниринг на протяжении 200+ уроков, используя Python, TypeScript, Rust и Julia. Если ваша среда сломана — каждый урок превращается в борьбу с инструментами вместо обучения.

Большинство людей пропускают настройку среды. А потом тратят часы на отладку ошибок импорта, конфликтов версий и отсутствующих драйверов CUDA. Мы сделаем это один раз, правильно.

## Концепция

Среда AI-инжинира состоит из четырёх уровней:

```mermaid
graph TD
    A["4. AI/ML-библиотеки\nPyTorch, JAX, transformers и др."] --> B["3. Среды выполнения языков\nPython 3.11+, Node 20+, Rust, Julia"]
    B --> C["2. Менеджеры пакетов\nuv, pnpm, cargo, juliaup"]
    C --> D["1. Системная основа\nОС, shell, git, редактор, драйверы GPU"]
```

Устанавливаем снизу вверх. Каждый уровень зависит от нижележащего.

## Сборка

### Шаг 1: Системная основа

Проверьте систему и установите базовые компоненты.

```bash
# macOS
xcode-select --install
brew install git curl wget

# Ubuntu/Debian
sudo apt update && sudo apt install -y build-essential git curl wget

# Windows (используйте WSL2)
wsl --install -d Ubuntu-24.04
```

### Шаг 2: Python с uv

Мы используем `uv` — он в 10–100 раз быстрее pip и автоматически управляет виртуальными окружениями.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh

uv python install 3.12

uv venv
source .venv/bin/activate  # или .venv\Scripts\activate на Windows

uv pip install numpy matplotlib jupyter
```

Проверка:

```python
import sys
print(f"Python {sys.version}")

import numpy as np
print(f"NumPy {np.__version__}")
a = np.array([1, 2, 3])
print(f"Вектор: {a}, скалярное произведение на себя: {np.dot(a, a)}")
```

### Шаг 3: Node.js с pnpm

Для уроков на TypeScript (агенты, MCP-серверы, веб-приложения).

```bash
curl -fsSL https://fnm.vercel.app/install | bash
fnm install 22
fnm use 22

npm install -g pnpm

node -e "console.log('Node', process.version)"
```

### Шаг 4: Rust

Для уроков, критичных к производительности (инференс, системное программирование).

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

rustc --version
cargo --version
```

### Шаг 5: Julia (Опционально)

Для уроков с интенсивной математикой, где Julia раскрывается лучше всего.

```bash
curl -fsSL https://install.julialang.org | sh

julia -e 'println("Julia ", VERSION)'
```

### Шаг 6: Настройка GPU (если есть)

```bash
# NVIDIA
nvidia-smi

# Установка PyTorch с CUDA
uv pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124
```

```python
import torch
print(f"CUDA доступна: {torch.cuda.is_available()}")
if torch.cuda.is_available():
    print(f"GPU: {torch.cuda.get_device_name(0)}")
```

Нет GPU? Не проблема. Большинство уроков работают на CPU. Для уроков с тяжёлым обучением используйте Google Colab или облачные GPU.

### Шаг 7: Проверка всего

Запустите скрипт проверки:

```bash
python phases/00-setup-and-tooling/01-dev-environment/code/verify.py
```

## Применение

Ваша среда теперь готова для каждого урока этого курса. Вот что и где используется:

| Язык       | Используется в                                          | Менеджер пакетов |
|------------|--------------------------------------------------------|------------------|
| Python     | Фазы 1–12 (ML, DL, NLP, зрение, аудио, LLM)           | uv               |
| TypeScript | Фазы 13–17 (инструменты, агенты, рои, инфраструктура)  | pnpm             |
| Rust       | Фазы 12, 15–17 (системы с критичной производительностью) | cargo            |
| Julia      | Фаза 1 (математические основы)                          | Pkg              |

## Результат

Этот урок создаёт скрипт проверки, который любой может запустить для проверки своей настройки.

Смотрите `outputs/prompt-env-check.md` — там находится промпт, помогающий AI-ассистентам диагностировать проблемы с окружением.

## Упражнения

1. Запустите скрипт проверки и устраните все ошибки
2. Создайте виртуальное окружение Python для этого курса и установите PyTorch
3. Напишите «Hello world» на всех четырёх языках и запустите каждый
