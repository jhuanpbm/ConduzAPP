# ConduzAPP

**Agendamento de aulas práticas de direção · TCC de Sistemas de Informação · UniFOA, 2026**

O aluno compara preços e horários, escolhe um instrutor e solicita uma ou duas aulas. O instrutor organiza a agenda, aceita os pedidos e confirma o início de cada aula. Os pagamentos são simulados.

## Minha participação

Sou [Jhuan Pablo](https://github.com/jhuanpbm) e desenvolvi o ConduzAPP com dois colegas. Participei da definição dos requisitos, do desenho das telas, da programação e dos testes. Este é o meu fork do [repositório original da equipe](https://github.com/Samuellima1704/ConduzAPP).

Uma reserva aceita ainda não indica que a aula começou. Por isso, propus a **confirmação por código de seis dígitos**. Quando os dois se encontram, o aluno informa o código e o instrutor o valida no aplicativo. Para uma aula marcada às 14h, o sistema aceita a confirmação das 14h às 14h10.

## Do agendamento ao início da aula

| Busca de instrutores | Escolha do horário | Confirmação pelo instrutor |
| :---: | :---: | :---: |
| <img src="docs/visual/revisao-final/02-home.jpg" height="320" alt="Aluno compara instrutores por região, veículo e preço"> | <img src="docs/visual/revisao-final/04-agendamento.jpg" height="320" alt="Seleção de dia e horário na agenda do instrutor"> | <img src="docs/visual/perfis-codigos/09-confirmacao-aberta-instrutor.png" height="320" alt="Instrutor informa o código de início dentro do prazo de dez minutos"> |

*Telas de demonstração com dados fictícios.*

## Arquitetura e testes

Usamos **React Native, Expo e TypeScript** no aplicativo. O Firebase Authentication identifica os usuários. As Cloud Functions em Node.js verificam as permissões e as regras de agendamento antes de gravar as reservas no Cloud Firestore.

- **[Reservas simultâneas](tests/emulators.test.cjs#L570-L587)** — O teste de integração simula dois alunos disputando o mesmo horário e verifica se apenas uma reserva fica registrada.
- **[Confirmação da aula](tests/features.test.cjs#L282-L337)** — O teste verifica se apenas o instrutor da aula pode validar o código e se a [regra de horário](functions/start-code.js#L97-L127) aceita a confirmação no décimo minuto.

[Minha participação e decisões do projeto](https://github.com/jhuanpbm/jhuanpbm/blob/main/projetos/conduz-app.md) · [Guia técnico de instalação, execução e testes](docs/GUIA_TECNICO.md)
