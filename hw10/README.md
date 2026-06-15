# TODO-застосунок з патерном Команда

Консольний TODO-застосунок на TypeScript, що демонструє поведінковий патерн **Команда** з повною підтримкою `undo`/`redo`.

## Як запустити

```bash
npm install
npx ts-node ./src/main.ts
```

## Структура проєкту

```
src/
├── commands/
│   ├── Command.ts              # Інтерфейс: execute, undo, redo
│   ├── AbstractCommand.ts      # Базовий клас (redo делегує до execute)
│   ├── AddTaskCommand.ts       # Додавання задачі
│   ├── RemoveTaskCommand.ts    # Видалення задачі
│   ├── UpdateTaskCommand.ts    # Оновлення полів задачі
│   ├── CompleteTaskCommand.ts  # Зміна статусу виконання
│   └── CommandHistory.ts       # Стек команд для undo/redo
├── models/
│   ├── Task.ts                 # Інтерфейс моделі задачі
│   └── TaskList.ts             # Колекція задач (Map за id)
├── services/
│   └── TaskManager.ts          # Публічне API: addTask, removeTask, updateTask, completeTask, undo, redo
└── main.ts                     # Демонстрація всіх операцій
```

## Як реалізований патерн Команда

Кожна мутація над списком задач оформлена як окремий клас-команда, що реалізує інтерфейс `Command`:

```
Command { execute(), undo(), redo() }
    └── AbstractCommand          ← redo() = execute() за замовченням
            ├── AddTaskCommand
            ├── RemoveTaskCommand
            ├── UpdateTaskCommand
            └── CompleteTaskCommand
```

| Команда | execute | undo |
|---|---|---|
| `AddTaskCommand` | додає задачу до `TaskList` | видаляє її за id |
| `RemoveTaskCommand` | видаляє задачу, зберігає копію | відновлює збережену копію |
| `UpdateTaskCommand` | зберігає старий стан, застосовує нові поля | відновлює старий стан |
| `CompleteTaskCommand` | зберігає попередній `completed`, встановлює новий | повертає попередній `completed` |

`TaskManager` є єдиною точкою входу. Кожен його метод створює відповідну команду і передає її до `CommandHistory.executeCommand()` — задачі ніколи не мутуються напряму.

## Як працює механізм undo/redo

`CommandHistory` веде масив виконаних команд і поточний індекс `currentIndex`.

```
команди:  [ Add, Update, Complete, Remove ]
індекс:                              ^^^  currentIndex = 3
```

**undo** — викликає `command[currentIndex].undo()` і зменшує індекс на 1.  
**redo** — збільшує індекс на 1 і викликає `command[currentIndex].redo()`.  
**нова команда після undo** — зрізає «майбутнє» (`splice` від `currentIndex + 1`), тому redo більше не доступний для скасованих гілок.

Приклад з `main.ts`:

```
add → update → complete → remove   (4 команди)
undo ×4  →  порожній список
redo ×4  →  список знову порожній (задача видалена)
```
