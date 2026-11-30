# Gerenciador de Tarefas e Prioridades

Aplicação de gerenciamento de tarefas desenvolvida em Python para a disciplina de **Estrutura de Dados** do IFPE. O projeto utiliza **lista encadeada**, **heap mínimo** e **dicionários** para organizar tarefas conforme seus níveis de prioridade, além de arquivos JSON para persistir os dados entre execuções.

## Objetivo

O sistema permite organizar tarefas com diferentes níveis de urgência. As tarefas pendentes são mantidas na ordem em que foram cadastradas, mas podem ser exibidas da maior para a menor prioridade. As tarefas concluídas são armazenadas separadamente, formando um histórico.

A prioridade **1 representa a mais alta** e a prioridade **5 representa a mais baixa**. Em caso de empate, a ordem de cadastro é utilizada como critério de desempate.

## Funcionalidades

- Cadastrar tarefas com nome, descrição e prioridade.
- Listar tarefas pendentes ordenadas por prioridade.
- Editar tarefas cadastradas.
- Excluir tarefas pendentes.
- Concluir tarefas e movê-las para o histórico.
- Consultar tarefas concluídas.
- Salvar e carregar os dados automaticamente em arquivos JSON.
- Validar os campos para evitar registros vazios ou prioridades inválidas.

## Estruturas de dados utilizadas

| Estrutura | Aplicação no projeto |
|---|---|
| **Lista encadeada** | Armazena as tarefas pendentes e, em uma lista separada, as tarefas concluídas. Permite inserir, atualizar, remover e percorrer os elementos. |
| **Heap mínimo** | É utilizado como estrutura auxiliar para ordenar as tarefas por prioridade durante a listagem e as operações que usam essa ordem. |
| **Dicionário** | Representa cada tarefa por meio dos campos `nome`, `descricao` e `prioridade`. |
| **Fila** | Está definida no código, mas não participa do funcionamento atual do gerenciador. |

### Ordenação por prioridade

O heap mínimo é montado com os dados das tarefas pendentes para produzir uma sequência ordenada. Como a prioridade 1 é a mais alta, ela deve aparecer primeiro na listagem.

Quando duas tarefas possuem a mesma prioridade, a posição de chegada é utilizada como segundo critério, preservando a ordem de cadastro. O heap funciona como uma estrutura auxiliar: os registros originais permanecem na lista encadeada.

## Funcionamento

1. **Criar:** o sistema solicita nome, descrição e prioridade, valida os dados e insere a tarefa no fim da lista de pendentes.
2. **Listar:** o heap é utilizado para apresentar as tarefas em ordem de prioridade.
3. **Editar ou excluir:** o usuário seleciona o índice exibido na listagem priorizada, e a tarefa correspondente é localizada na lista encadeada.
4. **Concluir:** a tarefa é removida da lista de pendentes e adicionada ao histórico de concluídas.
5. **Persistir dados:** as tarefas pendentes e concluídas são salvas em arquivos JSON separados e carregadas no início da execução.

## Organização do código

A organização do projeto separa a interação com o usuário, o gerenciamento das tarefas e as implementações das estruturas de dados:

- **`main.py`:** ponto de entrada do programa. Apresenta o menu e coordena a interação com o usuário.
- **Módulo gerenciador:** concentra a validação, a leitura e gravação dos dados, a listagem por prioridade e as operações sobre as tarefas.
- **Pasta de estruturas:** reúne as implementações da lista encadeada e do heap mínimo.
- **Módulo de interface:** contém os textos do menu e a funcionalidade de limpeza do terminal.

> Os nomes e caminhos exatos dos módulos podem variar conforme a organização atual dos arquivos no repositório.

## Tecnologias e requisitos

- **Python 3.10 ou superior**
- **JSON** para persistência dos dados
- Bibliotecas padrão do Python

O projeto não exige a instalação de dependências externas para a execução descrita.

## Como executar

1. Instale o [Python 3.10 ou superior](https://www.python.org/downloads/).
2. Clone o repositório:

   ```bash
   git clone https://github.com/laerty505/Gerenciador-de-tarefas-prioridades-python.git
   ```

3. Entre na pasta do projeto:

   ```bash
   cd Gerenciador-de-tarefas-prioridades-python
   ```

4. Execute o programa:

   ```bash
   python main.py
   ```

   Em alguns ambientes, pode ser necessário utilizar:

   ```bash
   python3 main.py
   ```

5. Utilize as opções apresentadas no menu do terminal.

Os arquivos `tarefas.json` e `tarefas_concluidas.json` são criados ou atualizados pelo programa na pasta do projeto.

## Complexidade

- **Listagem por prioridade:** a construção e a extração dos elementos do heap produzem custo de **O(n log n)** para listar `n` tarefas.
- **Busca e remoção na lista encadeada:** podem exigir o percurso dos elementos, com custo de **O(n)**.

## Desafios técnicos

- **Ordenar sem perder a ordem de cadastro:** a lista encadeada preserva a ordem de chegada, enquanto o heap é utilizado temporariamente para ordenar a exibição.
- **Resolver empates de prioridade:** cada item do heap utiliza a prioridade e a posição de chegada como critérios de ordenação.
- **Preservar os dados:** os registros são serializados em JSON. A gravação utiliza um arquivo temporário antes de substituir o arquivo principal.
- **Evitar dados inválidos:** nome e descrição vazios são rejeitados, e a prioridade deve ser um número inteiro entre 1 e 5.

## Possíveis melhorias

Uma evolução possível é incorporar a fila já definida no código a uma funcionalidade explícita de atendimento por ordem de chegada, caso esse comportamento seja desejado para o sistema.

## Sobre o projeto

**Disciplina:** Estrutura de Dados  
**Instituição:** Instituto Federal de Pernambuco (IFPE)  
**Aluno:** Laerty Batista  
**Docente:** Viviane Aureliano  

