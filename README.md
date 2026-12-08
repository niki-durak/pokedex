# Pokedex CLI

Интерактивный REPL на Go.

## Запуск

```bash
go run .
```

## Команды

- `help` - показать справку
- `exit` - выйти из программы

## Структура

- `main.go` - точка входа
- `repl.go` - цикл REPL и реестр команд
- `command_help.go` - команда `help`
- `command_exit.go` - команда `exit`

## Тесты

```bash
go test ./...
```