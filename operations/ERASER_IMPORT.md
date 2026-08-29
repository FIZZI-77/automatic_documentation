# Импорт в Eraser и Git Sync

Документация предназначена для хранения в GitHub и чтения/редактирования через Eraser Git Sync.

## 1. Размещение документации в репозитории

Распакуйте ZIP так, чтобы в repository root появилась:

```text
docs/
```

Commit/push эти файлы в branch, из которой Eraser выполняет Pull.

## 2. Markdown-страницы

Главная точка входа:

```text
docs/README.md
```

Detailed service pages:

```text
docs/services/*.md
```

## 3. Встроенные диаграммы

Service pages содержат Eraser diagram-as-code fenced blocks:

```text
entity-relationship-diagram
sequence-diagram
cloud-architecture-diagram
flowchart-diagram
```

Они являются исходным DSL диаграмм.

Eraser поддерживает diagram code blocks в Document model. При сохранении уже отрисованной диаграммы обратно в GitHub через Git Sync Eraser обычно экспортирует render как PNG в root folder `/.eraser`, а исходный DSL embedded diagram не сохраняет как отдельный editable diagram.

Поэтому этот package дополнительно хранит исходники в:

```text
docs/diagrams/*.eraserdiagram
```

## 4. Если после Git Pull диаграмма отображается как код

Это не потеря данных. Есть два варианта:

1. Создать diagram в Eraser и вставить содержимое соответствующего block.
2. Открыть `.eraserdiagram` source через Eraser VS Code extension и редактировать diagram-as-code там.

`.eraserdiagram` содержит тип diagram в первой строке.

## 5. Рекомендуемая организация страниц в Eraser

Используйте режим `Both`:

```text
Document | Both | Canvas
```

На Document держите:
- purpose;
- methods;
- schema descriptions;
- constraints;
- workflows.

На Canvas держите:
- main architecture;
- крупные sequence/ER diagrams.

## 6. Рекомендуемый порядок работы

При изменении architecture:

```text
1. models / service code
2. repository + SQL migrations
3. cmd/server dependency wiring
4. Kafka wiring
5. Kubernetes manifests
6. documentation
7. diagrams
```

Не восстанавливайте связи только по старым README, если current code говорит другое.
