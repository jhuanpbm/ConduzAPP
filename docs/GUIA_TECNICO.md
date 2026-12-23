# Guia técnico do ConduzAPP

[Voltar à apresentação](../README.md) · [Testes](#testes) · [Arquitetura](#arquitetura) · [Relatórios](#relatórios)

A demonstração local usa o Expo e os emuladores do Firebase. O aplicativo tem perfis de aluno, instrutor e administrador. Para acompanhar uma aula do cadastro à avaliação, consulte o [roteiro de demonstração](DEMONSTRACAO.md).

## Execução local no Windows

Use o PowerShell em um computador Windows x64. Abra a pasta raiz do repositório, onde fica o arquivo [Iniciar-ConduzAPP.ps1](../Iniciar-ConduzAPP.ps1). Execute todos os comandos deste guia a partir dessa pasta.

### 1. Preparar o ambiente

Na primeira execução, conecte o computador à internet. O [script de preparação](../scripts/Preparar-Ambiente.ps1) baixa as versões portáteis do Node.js 22 e do Java 21 em `.tools` e instala as dependências do aplicativo e das funções de servidor.

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Preparar-Ambiente.ps1
```

### 2. Iniciar o aplicativo

```powershell
powershell -ExecutionPolicy Bypass -File .\Iniciar-ConduzAPP.ps1
```

Aguarde a inicialização dos emuladores. Abra o [aplicativo no navegador](http://localhost:8081) ou o [painel do Firebase local](http://127.0.0.1:4000). Se os emuladores não iniciarem, consulte `.tools\emulators.err.log`.

Uma instalação nova começa sem contas cadastradas. Use **Criar conta** para registrar alunos e instrutores com dados fictícios.

### 3. Encerrar e salvar os dados

```powershell
powershell -ExecutionPolicy Bypass -File .\Parar-ConduzAPP.ps1
```

O [script de encerramento](../Parar-ConduzAPP.ps1) salva o estado dos emuladores antes de parar os processos. Ele também pode encerrar emuladores Java de outros projetos abertos no computador.

O [salvamento automático](../scripts/autosalvar.ps1) ocorre a cada dois minutos. Se o computador desligar de repente, as alterações desde o último salvamento podem se perder. A próxima execução restaura a base de `.emulator-data` e, se essa cópia estiver incompleta, procura a anterior em `.emulator-data.prev`.

As cópias locais podem conter contas, fotos, documentos, reservas, avaliações e mensagens. O [.gitignore](../.gitignore) exclui essas pastas e `.tools` do versionamento.

## Administração local

Crie uma conta exclusiva para a administração. Com os emuladores ativos, abra outra janela do PowerShell na raiz do projeto. A primeira linha carrega o Node.js portátil na sessão. Na segunda, substitua o endereço de exemplo pelo e-mail da conta cadastrada.

```powershell
. .\scripts\ambiente.ps1
node scripts/tornar-admin.cjs email-da-conta@exemplo.com
```

O [script de administração](../scripts/tornar-admin.cjs) usa o Firebase Admin SDK nos emuladores locais. Saia da conta e entre novamente para atualizar a permissão. O administrador pode aprovar identidades e credenciais e usar o relógio de ensaio para demonstrar o início e o término das aulas.

## Testes

### Verificação do projeto

Com os emuladores ativos, execute o [script de verificação](../scripts/Verificar.ps1). Ele roda os testes unitários, verifica os tipos do TypeScript, executa os testes de integração e de permissões e gera a versão web. Se uma etapa falhar, o script interrompe a verificação.

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Verificar.ps1
```

Para executar uma etapa por vez, use o Node.js 22 e o npm no terminal. Se estiver usando as ferramentas portáteis, carregue-as com `. .\scripts\ambiente.ps1` na mesma janela.

| Comando | O que verifica |
| --- | --- |
| `npm test` | Regras de negócio, cenários de demonstração e configuração do ambiente |
| `npm run typecheck` | Tipos do TypeScript |
| `npm run test:emulators` | Integração com os emuladores e permissões de acesso |
| `npm run build:web` | Geração da versão web pelo Expo |

Os [testes de integração](../tests/emulators.test.cjs) usam contas temporárias e documentos separados por execução. Os [testes das regras de armazenamento](../tests/cloud-rules.test.cjs) usam um projeto de demonstração isolado.

### Teste de ponta a ponta

Com o aplicativo em execução, rode o [teste de ponta a ponta](../scripts/Testar-Tudo.ps1). Ele percorre cadastro, verificação, reserva, pagamento simulado, confirmação por código, conclusão e avaliação. Também cobre remarcações, cancelamentos, disputas, suspensão e suporte.

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Testar-Tudo.ps1
```

O relatório fica em `.tools\teste-e2e.txt`. Para **apagar as contas e os dados do último teste**, use a opção de limpeza separadamente.

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Testar-Tudo.ps1 -Limpar
```

## Arquitetura

| Componente | Responsabilidade |
| --- | --- |
| [Painel](../src/app/painel.tsx) e [componentes](../src/components) | Telas dos três perfis, formulários, cartões e avaliações |
| [Configuração do Firebase](../src/services/firebase.ts) e [sessão](../src/services/session.tsx) | Seleção do ambiente, autenticação, chamadas ao servidor e atualização das telas |
| [Regras de negócio](../functions/domain.js) e [código de início](../functions/start-code.js) | Horários, preços, reservas, remarcações e confirmação de cada aula |
| [Cloud Function](../functions/index.js) e [seleção do cenário](../functions/state-scope.js) | Autorização de operações, separação dos dados por ambiente e controle de gravações simultâneas |
| [Regras do Firestore](../firestore.rules) e [do Storage](../storage.rules) | Acesso aos avisos de atualização, fotos de perfil, documentos privados e evidências de disputas |

### Reservas e atualizações

- **Horários e preços** — Cada nova aula começa em hora cheia, dura 50 minutos e deixa 10 minutos de intervalo. O sistema usa o horário de Brasília, registra os valores em centavos e calcula a taxa de 12% no servidor. Reservas anteriores conservam o preço e a duração originais.
- **Remarcações** — A reserva original permanece válida até o aceite da mudança. Nesse momento, o servidor verifica de novo se o horário está livre.
- **Pedidos simultâneos** — Antes de gravar uma reserva, o servidor confere se a versão do documento ainda é a mesma que leu. Se outra operação modificou o documento, o servidor lê os dados atualizados e reavalia o pedido.
- **Sincronização** — O aplicativo recebe um aviso de mudança do Firestore e solicita à função autenticada os dados que o usuário pode ver. Como apoio, também verifica atualizações a cada 30 segundos e ao voltar ao primeiro plano. O chat usa uma chave de reenvio para evitar mensagens duplicadas.

### Limites da demonstração

O servidor reúne os dados de negócio em um documento privado por cenário. Esse desenho facilita os ensaios locais, mas limita o volume de dados e de gravações simultâneas. Para atender a uma operação maior, seria necessário distribuir os dados entre documentos e coleções.

Os pagamentos são simulados. O credenciamento dos instrutores é manual, com controle de validade e suspensão. O projeto não faz cobranças, transferências financeiras ou consultas automáticas ao Detran.

## Publicação e dispositivos móveis

O modo padrão usa emuladores locais. O modo de demonstração online exige configuração própria do Firebase e contas habilitadas. Consulte o [guia de publicação para web, celular e servidor](DEPLOY.md) e o [histórico do ambiente online](AMBIENTE_ONLINE.md) antes de uma apresentação. A documentação da equipe registra a validação nativa em Android e iOS como pendente.

## Relatórios

Os registros abaixo documentam etapas diferentes do TCC. Para verificar a versão atual, execute os [testes](#testes).

- [Auditoria final e correções](AUDITORIA_FINAL_TCC.md)
- [Regras de cancelamento](AUDITORIA_CANCELAMENTOS_TCC.md)
- [Resultados e limites dos ensaios](IMPLEMENTACOES_URGENTES_TCC.md)
- [Validação do aplicativo](VALIDACAO.md) e [desempenho](DESEMPENHO.md)
- [Persistência de fotos de perfil](CORRECAO_FOTOS_PERFIL.md)
- [Histórico de recuperação do projeto](../RECUPERACAO.md)

[Voltar à apresentação do ConduzAPP](../README.md)
