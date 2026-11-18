# Modelo conceitual de dados

O modelo inicial cobre tarefas, matérias e sessões de estudo para apoiar a organização da rotina e o cálculo do progresso.

```mermaid
erDiagram
    ESTUDANTE ||--o{ TAREFA : organiza
    MATERIA ||--o{ TAREFA : classifica
    ESTUDANTE ||--o{ SESSAO_ESTUDO : registra
    MATERIA ||--o{ SESSAO_ESTUDO : aborda

    ESTUDANTE {
        int id
        string nome
    }
    MATERIA {
        int id
        string nome
        string cor
    }
    TAREFA {
        int id
        string titulo
        date prazo
        string prioridade
        string status
        datetime criada_em
        datetime concluida_em
    }
    SESSAO_ESTUDO {
        int id
        datetime iniciada_em
        int duracao_minutos
        string anotacao
    }
```

## Relações e restrições

- Cada tarefa pertence a um estudante e a uma matéria.
- Cada sessão de estudo pertence a um estudante e aborda uma matéria.
- A matéria deve ter um nome não vazio.
- O status da tarefa aceita `pendente` ou `concluida`.
- `concluida_em` fica vazio enquanto a tarefa estiver pendente e recebe a data de conclusão ao mudar de status.
- O progresso pode ser calculado por período usando tarefas concluídas e sessões de estudo registradas.

## Chaves e integridade dos dados

- `id` é a chave primária de estudante, matéria, tarefa e sessão de estudo.
- Cada tarefa deve guardar `estudante_id` e `materia_id` para identificar seu responsável e sua matéria.
- Cada sessão deve guardar `estudante_id` e `materia_id` para identificar quem estudou e qual matéria foi estudada.
- O sistema deve impedir que uma tarefa ou sessão faça referência a um estudante ou matéria inexistente.
