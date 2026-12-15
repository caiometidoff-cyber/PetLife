# Arquitetura: visão geral

> Este documento é público. Ele não contém informações comerciais nem confidenciais.

**Status:** visão conceitual. Nenhuma tecnologia foi escolhida. A escolha da plataforma e da tecnologia será registrada na [decisão 0001](decisoes/0001-plataforma-e-tecnologia.md), prevista na estrutura do projeto e ainda pendente.

## 1. Propósito e limites deste documento

Este documento descreve **o que uma plataforma como o PetLife poderá precisar** e **como as partes se relacionariam**, em nível conceitual. Ele serve de base para as decisões técnicas futuras.

Ele **não** escolhe linguagem de programação, framework, banco de dados, hospedagem nem serviços externos. Tudo isso permanece **A definir**.

Ele também **não define funcionalidades**. As funcionalidades de cada área serão definidas na fase de definição do MVP (veja o [roadmap](../roadmap.md) e a [visão do produto](../produto/visao.md)).

### Como ler

| Marcação | Significado |
|---|---|
| **Necessidade arquitetural** | Algo que o sistema precisa ter, porque decorre dos princípios e dos objetivos já definidos para o projeto |
| **Condicionada** | Só será necessária se uma hipótese for confirmada ou se uma funcionalidade for definida no MVP. **Não é uma decisão tomada** |
| **A definir** | Decisão técnica ainda pendente |

## 2. Requisitos que orientam a arquitetura

Estes requisitos vêm dos princípios definidos para o projeto:

| Requisito | Origem |
|---|---|
| Boa experiência no celular e no computador, com interface responsiva e intuitiva | Princípios do produto |
| Segurança e privacidade dos dados dos usuários | Princípios do produto e [seguranca.md](../seguranca.md) |
| Funcionalidades testadas antes de serem entregues | Princípios do produto e [testes.md](../testes.md) |
| Código organizado, de fácil manutenção e atualização | Padrão de desenvolvimento do projeto |
| Bom desempenho e velocidade | Padrão de desenvolvimento do projeto |
| Dados de cada usuário isolados dos demais | Princípio de arquitetura (seção 3) |

## 3. Princípios de arquitetura

1. **Segredos fora do código.** Chaves e senhas ficam em variáveis de ambiente ou em um serviço de segredos, nunca no repositório.
2. **Dados de cada usuário isolados.** Cada usuário acessa apenas os dados que são seus, a menos que ele mesmo autorize algo diferente.
3. **Simplicidade primeiro.** Começar com a menor arquitetura que atenda o MVP e evoluir com base em necessidade comprovada.
4. **Decisões registradas.** Cada escolha técnica relevante gera um registro em `decisoes/`.
5. **Testável desde o início.** A estrutura deve permitir testes automatizados.
6. **Segurança em camadas.** A proteção não depende de um único mecanismo. Cada componente valida o que recebe e concede apenas o acesso necessário.

## 4. Componentes necessários

### 4.1 Interface do usuário

**Necessidade arquitetural.** É a parte que a pessoa vê e usa, no celular ou no computador.

- Deve se adaptar a diferentes tamanhos de tela.
- Não deve guardar segredos nem tomar decisões de segurança. Toda regra de acesso é conferida do lado que o usuário não controla.
- Forma de construção (site responsivo, aplicativo instalável, aplicativo nativo): **A definir**, conforme a decisão 0001, ainda pendente.
- Nível de acessibilidade a atender: **A definir**.

### 4.2 Comunicação entre a interface e a lógica

**Necessidade arquitetural.** A interface precisa trocar informações com a lógica da aplicação de forma segura.

- A comunicação deve ser sempre cifrada.
- Os dados recebidos devem ser validados antes de qualquer uso.
- Forma, formato e protocolo: **A definir**.
- Se a interface e a lógica serão partes separadas ou integradas: **A definir**.

### 4.3 Lógica da aplicação

**Necessidade arquitetural.** É onde ficam as regras do sistema. Ela recebe os pedidos, confere quem está pedindo, aplica as regras e consulta ou grava os dados.

- Organização interna (por exemplo, divisão por áreas): **A definir**.
- Onde e como executa: **A definir**.

### 4.4 Autenticação

**Necessidade arquitetural.** Confirma quem é a pessoa que está usando o sistema.

- Deve proteger as credenciais (senhas nunca em texto puro).
- Deve permitir encerrar sessões e recuperar o acesso de forma segura.
- Métodos de entrada (e-mail e senha, outros), verificação em duas etapas, uso de serviço externo de identidade: **A definir**.

### 4.5 Autorização e controle de acesso

**Necessidade arquitetural.** Define o que cada pessoa autenticada pode ver e fazer.

- Regra mínima definida: cada usuário acessa apenas os seus dados.
- Se haverá outros papéis (por exemplo, acesso compartilhado a um pet): **Condicionada** às hipóteses H6 e H10. Ainda não é uma funcionalidade.
- Modelo de permissões: **A definir**.

### 4.6 Contas e usuários

**Necessidade arquitetural.** O sistema precisa representar a pessoa que o utiliza e manter os dados da conta.

- Deve coletar apenas os dados necessários.
- Deve permitir ao usuário consultar, corrigir e excluir os seus dados (veja a seção 6).
- Quais dados da conta serão coletados: **A definir**.

### 4.7 Cadastro de pets

**Necessidade arquitetural.** O sistema precisa representar cada animal e vinculá-lo a quem é responsável por ele.

- Os campos do cadastro: **A definir**.
- Quantos pets por usuário e quantos usuários por pet: **A definir**. A segunda parte depende das hipóteses H6 e H10.

### 4.8 Registros por área de atuação

**Necessidade arquitetural.** O projeto definiu cinco áreas: saúde, vacinação, alimentação, cuidados e rotina. O sistema precisará guardar e consultar as informações de cada uma, ligadas a um pet.

- **O conteúdo, os campos e as funcionalidades de cada área são A definir.** Este documento não os antecipa.
- Se todas as áreas existirão desde o primeiro lançamento: **A definir**.

### 4.9 Armazenamento de dados

**Necessidade arquitetural.** As informações precisam ser guardadas de forma durável, íntegra e protegida.

- Proteção dos dados armazenados (cifragem em repouso, controle de acesso ao armazenamento).
- Cópias de segurança e plano de recuperação.
- Capacidade de excluir dados quando solicitado. Nas cópias de segurança, a remoção seguirá uma **política de retenção e exclusão, A definir** (veja a seção 6).
- Tipo de armazenamento, modelo de dados e onde fica guardado: **A definir**.

### 4.10 Segurança transversal

**Necessidade arquitetural.** Atravessa todos os componentes. Os requisitos estão detalhados em [seguranca.md](../seguranca.md). Em termos de arquitetura, o sistema precisa de:

- gestão de segredos fora do código;
- validação dos dados em todas as entradas;
- registros de atividade (logs) limitados ao necessário para segurança e investigação. **Credenciais (senhas, tokens, chaves) nunca devem ser registradas, e dados pessoais desnecessários também não.** O que será registrado, por quanto tempo é guardado e quem pode acessar: **A definir**;
- atualização e monitoramento das dependências;
- separação entre os ambientes de desenvolvimento, teste e produção, com dados reais **somente** em produção.

Ferramentas e serviços: **A definir**.

### 4.11 Ambientes, testes e entrega

**Necessidade arquitetural.** O sistema precisa poder ser testado e atualizado com segurança.

- Execução de testes automatizados (veja [testes.md](../testes.md)).
- Processo de atualização que permita reverter uma versão com problema.
- Automação e ferramentas: **A definir**.

### 4.12 Componentes condicionais

Estes componentes **não são necessidades confirmadas**. Só passam a ser necessários se uma hipótese for validada ou se a funcionalidade for definida no MVP.

| Componente | Depende de | Observação |
|---|---|---|
| Compartilhamento de informações com outras pessoas | H6 e H10 | Exigiria regras claras de autorização e consentimento do usuário |
| Acompanhamento de gastos | H9 | Seria um tema fora das cinco áreas já definidas |
| Armazenamento de arquivos | Definição do MVP | Só se a funcionalidade exigir |
| Envio de avisos ou lembretes | Definição do MVP | Só se a funcionalidade exigir |
| Integração com serviços externos | Definição do MVP | Qualquer integração exige avaliação de segurança e de privacidade |

## 5. Como os componentes se relacionam

O diagrama é **conceitual**. Ele mostra funções e relações, não programas, servidores ou serviços reais. As cinco áreas de atuação estão descritas na seção 4.8.

```mermaid
flowchart TB
U["Usuário no celular ou no computador"] --> UI["Interface do usuário"]
UI --> COM["Comunicação segura"]
COM --> AUTH["Autenticação"]
COM --> LOG["Lógica da aplicação"]
AUTH --> CONTAS["Contas e usuários"]
AUTH -->|"identidade confirmada"| AUTZ["Autorização e controle de acesso"]
LOG --> AUTZ
AUTZ --> CONTAS
AUTZ --> PETS["Cadastro de pets"]
AUTZ --> AREAS["Registros por área de atuação"]
CONTAS --> DADOS["Armazenamento de dados"]
PETS --> DADOS
AREAS --> DADOS
DADOS --> BKP["Cópias de segurança"]
SEG["Segurança transversal"] -.-> COM
SEG -.-> LOG
SEG -.-> DADOS
COND["Componentes condicionais, ver seção 4.12"] -.-> LOG
```

**Leitura do diagrama:** a lógica da aplicação só chega aos dados de contas, pets e registros por área por meio da autorização, que depende da identidade confirmada pela autenticação. O acesso ao armazenamento depende, portanto, da autorização.

### Fluxos conceituais

**Acesso de um usuário**

1. A pessoa abre a interface no celular ou no computador.
2. A interface envia as credenciais pela comunicação segura.
3. A autenticação confere a identidade e cria uma sessão.
4. A cada pedido seguinte, a autorização confere o que essa pessoa pode acessar.

**Cadastro e consulta de informações de um pet**

1. O usuário autenticado envia os dados pela interface.
2. A lógica valida os dados e confere, junto à autorização, se o usuário pode agir sobre aquele pet.
3. A informação é gravada ou lida no armazenamento.
4. A resposta volta à interface contendo apenas o que o usuário tem direito de ver.

**Exclusão ou exportação de dados pelo usuário**

1. O usuário faz o pedido, após confirmar sua identidade.
2. A lógica localiza todos os dados associados àquele usuário.
3. Os dados são exportados ou removidos do armazenamento principal.
4. A remoção nas cópias de segurança segue a política de retenção e exclusão, **A definir**. Não se promete exclusão imediata de todas as cópias.

## 6. Dados e privacidade

### Conceitos de dados

| Conceito | Descrição | Detalhamento |
|---|---|---|
| Usuário | A pessoa que usa o sistema | Dados da conta: **A definir** |
| Pet | O animal cadastrado | Campos: **A definir** |
| Registros por área | Informações de saúde, vacinação, alimentação, cuidados e rotina ligadas a um pet | Conteúdo: **A definir** |

A relação entre esses conceitos (quantos de cada tipo se ligam entre si) é **A definir**.

### Necessidades de privacidade

- Os dados dos pets podem estar associados a pessoas identificáveis. Por isso, devem receber medidas de proteção adequadas, especialmente quando permitem identificar ou revelar informações sobre seus responsáveis.
- Coletar apenas o necessário.
- O sistema deverá oferecer mecanismos para o exercício dos direitos aplicáveis aos usuários, como consultar, corrigir, exportar e excluir os seus dados, observadas as condições e os limites previstos na legislação, em especial na LGPD (Lei 13.709/2018). A adequação final deve ser validada com um profissional jurídico.
- A exclusão nas cópias de segurança seguirá uma política de retenção e exclusão a definir. A política deverá estabelecer por quanto tempo as cópias são mantidas e como as exclusões já solicitadas serão tratadas caso uma cópia seja restaurada. O usuário será informado sobre essa política com clareza.
- Dados de teste nunca são dados reais.

## 7. Necessidades arquiteturais e decisões pendentes

| Tema | Necessidade arquitetural | Decisão pendente |
|---|---|---|
| Interface | Funcionar bem no celular e no computador, de forma responsiva | Forma de construção, nível de acessibilidade: **A definir** |
| Comunicação | Segura, cifrada e com validação | Formato e protocolo: **A definir** |
| Lógica da aplicação | Concentrar as regras e conferir o acesso | Organização interna e ambiente de execução: **A definir** |
| Autenticação | Confirmar a identidade com proteção das credenciais | Métodos, verificação em duas etapas, serviço externo: **A definir** |
| Autorização | Cada usuário acessa só os seus dados | Modelo de permissões e papéis: **A definir** |
| Usuários e pets | Representar pessoas e animais e vinculá-los | Campos e relações: **A definir** |
| Armazenamento | Durável, protegido, com cópias de segurança e exclusão possível | Tipo, modelo de dados e localização: **A definir**. Política de retenção e exclusão das cópias: **A definir** |
| Segurança | Segredos fora do código, validação, logs limitados ao necessário e sem credenciais | O que registrar, por quanto tempo e ferramentas: **A definir** |
| Ambientes e entrega | Testes automatizados, ambientes separados, atualização reversível | Automação e ferramentas: **A definir** |
| Linguagem, framework, banco de dados | Não aplicável como necessidade | **A definir** |
| Hospedagem e serviços externos | Não aplicável como necessidade | **A definir** |

## 8. Decisões que gerarão registros

Cada item abaixo será decidido e registrado em `decisoes/`, depois da definição do MVP:

1. Plataforma e tecnologia (registro 0001, previsto na estrutura do projeto e ainda pendente).
2. Estratégia de autenticação e de autorização.
3. Modelo de dados e armazenamento.
4. Hospedagem e ambientes.
5. Estratégia de cópias de segurança, recuperação, retenção e exclusão.
6. Uso, ou não, de serviços externos, com avaliação de segurança e privacidade de cada um.

## 9. Como registrar decisões

Cada decisão fica em `decisoes/NNNN-titulo.md`, com: contexto, opções consideradas, decisão e consequências. Decisões antigas não são apagadas. Quando mudam, ganham um novo registro que substitui o anterior.

## 10. Histórico deste documento

| Data | Alteração |
|---|---|
| 2026-12-15 | Visão geral conceitual: componentes, relações, dados e privacidade, necessidades e decisões pendentes |
