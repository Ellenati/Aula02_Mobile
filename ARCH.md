# ARCH — Preencha após refatoração

lib/
│
├── core/
│   ├── app/
│   │   └── app_root.dart
│   │
│   └── errors/
│       └── app_errors.dart
│
├── features/
│   └── todos/
│       │
│       ├── domain/
│       │   ├── entities/
│       │   │   └── todo.dart
│       │   │
│       │   └── repositories/
│       │       └── todo_repository.dart
│       │
│       ├── data/
│       │   ├── models/
│       │   │   └── todo_model.dart
│       │   │
│       │   ├── datasources/
│       │   │   ├── todo_remote_datasource.dart
│       │   │   └── todo_local_datasource.dart
│       │   │
│       │   └── repositories/
│       │       └── todo_repository_impl.dart
│       │
│       └── presentation/
│           ├── pages/
│           │   └── todos_page.dart
│           │
│           ├── viewmodels/
│           │   └── todo_viewmodel.dart
│           │
│           └── widgets/
│               ├── todo_tile.dart
│               └── add_todo_dialog.dart
│               
├── main.dart

## Estrutura final (cole a árvore de pastas)

## Fluxo de dependências
UI -> ViewModel -> Repository -> (RemoteDataSource, LocalDataSource)

## Decisões
- Onde ficou a validação?
No ViewModel

- Onde ficou o parsing JSON?
Em data/models/todo_model.dart

- Como você tratou erros?
Erros lançados na camada data, capturados no ViewModel e expostos via estado para a UI.
