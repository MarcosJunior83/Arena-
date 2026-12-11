# Arena+
Sistema web de gerenciamento de campeonatos amadores, desenvolvido como projeto acadêmico na Univille. Minha atuação foi focada em modelagem e desenvolvimento de banco de dados MySQL, implementação de regras de negócio em SQL e liderança de equipe.

# Arena+ | Sistema de Gestão de Campeonatos

## Sobre o projeto

O Arena+ é um sistema web de gerenciamento de competições e campeonatos amadores, desenvolvido como projeto acadêmico da disciplina de Fábrica de Software, na Universidade da Região de Joinville (Univille), em 2026.

O projeto surgiu da necessidade de substituir processos manuais de organização de campeonatos, frequentemente realizados por meio de planilhas, por uma solução centralizada, automatizada e confiável.

A plataforma permite gerenciar equipes, atletas, inscrições, partidas, resultados e classificações em campeonatos no formato de pontos corridos, com foco inicial nas modalidades de xadrez e robótica.

## Minha participação

**Área principal:** Desenvolvimento de Banco de Dados

**Atuação complementar:** Liderança de equipe e apoio às decisões do projeto.

Minha principal responsabilidade no Arena+ foi a modelagem e o desenvolvimento do banco de dados relacional, utilizando MySQL 8.0 e SQL.

Atuei na estruturação da camada de persistência, na implementação de mecanismos de integridade dos dados e na aplicação de regras de negócio diretamente no banco de dados.

Também desempenhei um papel de liderança junto à equipe, auxiliando no alinhamento entre os integrantes, nas discussões técnicas e na tomada de decisões durante o desenvolvimento.

Minha participação direta no desenvolvimento do front-end e do back-end foi pontual, concentrando-se no apoio à equipe e nas necessidades relacionadas ao banco de dados.

## Minhas contribuições técnicas

- Elaboração do Diagrama Entidade-Relacionamento (DER).
- Modelagem do banco de dados relacional.
- Desenvolvimento do dicionário de dados.
- Criação dos scripts SQL para estruturação do banco.
- Definição de entidades, atributos e relacionamentos.
- Implementação de chaves primárias e estrangeiras.
- Implementação de restrições de unicidade e integridade referencial.
- Desenvolvimento de triggers para validação de regras de negócio.
- Desenvolvimento da view `vw_classificacao`.
- Estruturação das tabelas destinadas ao histórico de alterações.
- Testes e validação do banco durante a integração com a aplicação.
- Apoio às decisões técnicas e liderança da equipe.

## Estrutura do banco de dados

O banco de dados do Arena+ é composto por 11 tabelas relacionais, oito triggers de validação e uma view de classificação.

| Tabela | Finalidade |
|---|---|
| `usuario` | Armazenamento dos usuários do sistema |
| `endereco` | Estrutura para informações de endereço |
| `equipe` | Cadastro das equipes |
| `integrante` | Cadastro dos atletas |
| `local_partida` | Locais de realização das partidas |
| `campeonato` | Informações e configurações das competições |
| `inscricao` | Relacionamento entre equipes e campeonatos |
| `partida` | Gerenciamento dos confrontos |
| `resultado` | Armazenamento dos resultados |
| `historico_resultado` | Histórico de alterações dos resultados |
| `historico_campeonato` | Histórico de alterações dos campeonatos |

### Integridade e regras de negócio

A estrutura do banco foi desenvolvida para reforçar regras importantes do sistema, como:

- Impedir inscrições duplicadas.
- Respeitar os limites de equipes dos campeonatos.
- Impedir confrontos de uma equipe contra ela mesma.
- Garantir que as equipes de uma partida estejam inscritas no mesmo campeonato.
- Impedir confrontos duplicados.
- Restringir o registro de resultados em partidas canceladas.
- Restringir operações em campeonatos encerrados.

Essas validações complementam as regras implementadas na camada de back-end da aplicação.

### View de classificação

A view `vw_classificacao` foi desenvolvida para consultar e consolidar o desempenho das equipes com base nos resultados das partidas.

Entre as informações calculadas estão:

- Jogos disputados.
- Vitórias, empates e derrotas.
- Pontuação acumulada.
- Pontos marcados e sofridos.
- Saldo de pontos.
- Classificação das equipes.

A pontuação padrão segue as seguintes regras:

| Resultado | Pontuação |
|---|---:|
| Vitória | 3 |
| Empate | 1 |
| Derrota | 0 |

Os critérios de desempate consideram, respectivamente, pontuação, saldo de pontos, pontos marcados, número de vitórias e ordem de inscrição.

Na arquitetura final, o cálculo utilizado pela aplicação é realizado no back-end, enquanto a view SQL funciona como um recurso complementar de consulta e conferência dos resultados.

## Funcionalidades gerais do sistema

- Cadastro e autenticação de usuários.
- Gerenciamento de campeonatos.
- Cadastro de equipes e atletas.
- Inscrição de equipes em competições.
- Geração automática e manual de confrontos.
- Agendamento de partidas.
- Registro, alteração e anulação de resultados.
- Histórico de alterações.
- Classificação automática.
- Consulta pública de competições.
- Painel administrativo.
- Calendário de partidas.

## Tecnologias utilizadas

### Banco de dados — minha principal área de atuação

- MySQL 8.0
- SQL
- MySQL Workbench
- Triggers
- Views
- Modelagem relacional
- Draw.io
- Excel

### Back-end — tecnologias utilizadas pela equipe

- Java 21
- Spring Boot 3.5
- Spring Data JPA
- Hibernate
- Spring Security
- Maven

### Front-end — tecnologias utilizadas pela equipe

- HTML5
- CSS3
- JavaScript
- FullCalendar

### Ferramentas de desenvolvimento e testes

- Git e GitHub
- Swagger
- JUnit 5
- Mockito

## Arquitetura do sistema

O Arena+ utiliza uma arquitetura monolítica em camadas, separando a interface, as regras de negócio e a persistência dos dados.

    Front-end (HTML, CSS e JavaScript)
                  |
               API REST
                  |
             Controllers
                  |
               Services
                  |
             Repositories
                  |
               MySQL

Minha atuação técnica esteve concentrada na camada de banco de dados, responsável pela persistência, organização e integridade das informações.

## Como executar o projeto

### Pré-requisitos

- Java JDK 21
- MySQL 8.0
- Maven
- Git

### 1. Configurar o banco de dados

Execute o script `database/arena_plus.sql` utilizando o MySQL Workbench.

### 2. Configurar as credenciais

No PowerShell:

```powershell
$env:DB_USER="root"
$env:DB_PASSWORD="sua_senha"
```

### 3. Executar a aplicação

```bash
cd backend
mvn spring-boot:run
```

### 4. Acessar o sistema

- Aplicação: http://localhost:8080/index.html
- Documentação da API: http://localhost:8080/swagger-ui.html

## Resultados do projeto

Segundo o relatório final da equipe, o projeto apresentou os seguintes resultados:

- 11 tabelas relacionais.
- 8 triggers de validação.
- 1 view de classificação.
- 13 telas implementadas.
- 42 testes unitários.
- 12 testes de integração.
- 34 verificações do fluxo completo pelas interfaces.

## Conhecimentos desenvolvidos

Durante o desenvolvimento do projeto, pude aplicar e aprimorar conhecimentos relacionados a:

- Desenvolvimento de bancos de dados relacionais.
- Modelagem conceitual e lógica.
- Programação SQL.
- Consultas complexas e agregação de dados.
- Common Table Expressions (CTEs).
- Integridade e consistência de dados.
- Implementação de regras de negócio.
- Integração entre banco de dados e aplicações.
- Documentação técnica.
- Liderança e trabalho em equipe.
- Resolução de problemas.

## Equipe de desenvolvimento

- Erick Lino Coquero
- Luiz Felipe da Silva
- Marcos Fábio
- Emily Siqueira
- Júlia Rocha

## Contexto acadêmico

- **Instituição:** Universidade da Região de Joinville — Univille
- **Curso:** Engenharia de Software
- **Disciplina:** Fábrica de Software
- **Projeto:** P06 — Arena+
- **Ano:** 2026

## Repositório original

https://github.com/hndrix7/arenA-

---

Projeto desenvolvido coletivamente para fins acadêmicos. Este repositório apresenta o projeto e destaca minhas contribuições individuais na área de banco de dados e liderança de equipe.
