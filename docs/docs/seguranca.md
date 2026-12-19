# Segurança e privacidade

> Este documento é público. Ele descreve requisitos e princípios de segurança e privacidade. Não contém informações comerciais, credenciais nem detalhes internos que possam facilitar ataques.

**Status:** primeira versão (proposta), em revisão.

O projeto está em planejamento. **Ainda não existe aplicação, infraestrutura nem dados de usuários.** Este documento define o que será exigido e **não escolhe** ferramentas, serviços ou tecnologias.

## 1. Propósito, escopo e como ler

Este documento reúne os requisitos de segurança e privacidade do PetLife, para orientar as decisões das fases do [roadmap](roadmap.md) e a [arquitetura](arquitetura/visao-geral.md).

Ele cobre:

- este repositório público e seus documentos, desde já;
- os dados de pesquisas com pessoas (Fase 1 do roadmap);
- o futuro produto, a partir das decisões técnicas da Fase 4.

Ele **não** é aconselhamento jurídico. A adequação à LGPD e os textos de privacidade devem ser validados com um profissional jurídico.

### Como ler

| Marcação | Significado |
|---|---|
| **Definido** | Requisito já estabelecido em documento aprovado do projeto. A origem é indicada |
| **Proposto** | Requisito planejado para implementação futura, sugerido nesta versão. **Ainda não é uma decisão aprovada** |
| **A definir** | Decisão técnica ainda pendente, sem tecnologia escolhida |

## 2. Quando cada requisito passa a valer

| Momento | O que se aplica |
|---|---|
| Agora (fundação documental) | Seção 4: proteção do repositório público |
| Fase 1 | Seção 5: dados de pesquisa com pessoas |
| Fase 3 | Seção 5: inventário de dados do MVP e como o usuário exerce seus direitos (seção 8) |
| Fase 4 | Decisões técnicas das seções 6 a 10, avaliação de riscos e reavaliação da visibilidade do repositório |
| Fase 5 | Implementação, com verificação de segredos e revisão de segurança a cada etapa |
| Fase 6 | Testes de segurança, de acesso indevido, de backup e restauração, e revisão jurídica |
| Fase 7 | Requisitos mínimos antes do lançamento (seção 12) e operação em produção |
| Fase 8 | Revisões periódicas e atualização contínua |

## 3. Princípios

| Princípio | Situação |
|---|---|
| Segredos ficam fora do código e do repositório | **Definido** (arquitetura, seção 3) |
| Dados de cada usuário isolados dos demais | **Definido** (arquitetura, seção 3) |
| Segurança em camadas: nenhum mecanismo único protege tudo | **Definido** (arquitetura, seção 3) |
| Simplicidade primeiro: a menor arquitetura que atenda o MVP | **Definido** (arquitetura, seção 3) |
| Menor acesso necessário | **Definido** (roadmap, práticas em todas as fases) |
| Coletar apenas o necessário | **Definido** (arquitetura, seção 6, e roadmap) |
| Dados fictícios como padrão | **Definido** (roadmap, práticas em todas as fases) |
| Nada é considerado pronto ou seguro sem verificação | **Definido** (roadmap, qualidade e inteligência artificial) |
| Proporcionalidade: exigir o que cabe ao estágio do projeto, sem criar complexidade antecipada | **Proposto** |

## 4. Proteção do repositório público (desde já)

| Requisito | Situação |
|---|---|
| Nenhum segredo, credencial, chave ou certificado no repositório, nem no histórico | **Definido** (roadmap) |
| Nenhum dado pessoal ou real de pesquisa, teste ou usuário no repositório | **Definido** (roadmap) |
| Nenhuma informação comercial ou confidencial. Informações internas e comerciais ficam fora | **Definido** (roadmap) |
| Visibilidade reavaliada antes do primeiro código-fonte ou informação comercial | **Definido** (roadmap, Fase 4) |
| Código e documentação feitos com auxílio de inteligência artificial são revisados e verificados por uma pessoa. Segredos, credenciais e dados pessoais não são fornecidos a essas ferramentas | **Definido** (roadmap) |
| Arquivo `.gitignore` que bloqueie segredos, bancos locais, dumps e backups | **Proposto** (arquivo previsto, ainda não publicado) |
| Configurações de proteção do repositório (lista abaixo) | **Proposto** |

Lista de configurações propostas, a ativar no GitHub pelo responsável (a disponibilidade de cada item deve ser confirmada nas configurações):

- [ ] Verificação em duas etapas na conta
- [ ] Varredura de segredos e bloqueio do envio de segredos detectados
- [ ] Alertas e atualizações de segurança de dependências
- [ ] Relato privado de vulnerabilidades
- [ ] Proteção da branch `main` contra push forçado e exclusão
- [ ] Tokens de acesso com validade curta e permissões mínimas

## 5. Proteção de dados pessoais e informações dos pets

### Categorias de dados

Os campos de cada categoria ainda não foram definidos (**A definir**, Fase 3).

| Categoria | Observação |
|---|---|
| Dados da conta do usuário | Dados pessoais |
| Dados do pet | Podem estar associados a pessoas identificáveis |
| Registros por área (saúde, vacinação, alimentação, cuidados e rotina) | Ligados a um pet e, portanto, a um responsável |
| Registros técnicos (logs) | Limitados ao necessário para segurança e investigação |
| Dados de pesquisa com pessoas (Fase 1) | Mantidos fora do repositório |

### Requisitos

| Requisito | Situação |
|---|---|
| Os dados dos pets podem estar associados a pessoas identificáveis e devem receber medidas de proteção adequadas, especialmente quando permitem identificar ou revelar informações sobre os responsáveis | **Definido** (arquitetura, seção 6) |
| Coletar apenas os dados necessários, cada um com finalidade definida | **Definido** (roadmap, Fase 3) |
| Inventário de dados do MVP, com a finalidade de cada dado, antes de qualquer desenvolvimento | **Definido** (roadmap, Fase 3) |
| Identificar os dados mais sensíveis, especialmente os que revelam informações sobre os responsáveis | **Definido** (roadmap, Fase 3) |
| Dados fictícios são o padrão em desenvolvimento, testes, exemplos e documentação. Dados reais nunca no ambiente comum de desenvolvimento, em exemplos ou na documentação | **Definido** (roadmap, práticas em todas as fases; coerente com a arquitetura, seções 4.10 e 6) |
| Uso de dados reais em testes fechados, autorizados e controlados, além da produção | **A definir**: divergência entre o roadmap, que prevê essa exceção, e a arquitetura, que fala em dados reais somente em produção (veja a seção 13) |
| Registros técnicos sem credenciais e sem dados pessoais desnecessários | **Definido** (arquitetura, seção 4.10) |
| Pesquisa com pessoas: participantes informados e com consentimento, dados anonimizados e guardados fora do repositório | **Definido** (roadmap, Fase 1) |
| Qualquer compartilhamento de informações exige consentimento claro do usuário | **Definido** (roadmap, Fase 3) |
| Avaliar a segurança e a privacidade de qualquer serviço externo antes de adotá-lo, inclusive de onde os dados ficarão guardados | **Definido** (roadmap, Fase 4) |
| Dados mínimos nas respostas do sistema: cada pedido devolve só o que o usuário tem direito de ver | **Definido** (arquitetura, seção 5) |

### Decisões pendentes (A definir)

- Quais dados serão coletados em cada categoria (Fase 3).
- Por quanto tempo cada tipo de dado é guardado e quando é eliminado.
- Onde os dados ficam guardados e se há transferência para fora do Brasil.
- Se o público incluirá menores de idade e, nesse caso, o tratamento adequado, com validação jurídica.

## 6. Autenticação e armazenamento seguro de senhas

| Requisito | Situação |
|---|---|
| Proteger as credenciais dos usuários | **Definido** (arquitetura, seção 4.4) |
| Senhas nunca em texto puro | **Definido** (arquitetura, seção 4.4) |
| Permitir encerrar sessões | **Definido** (arquitetura, seção 4.4) |
| Permitir recuperar o acesso de forma segura | **Definido** (arquitetura, seção 4.4) |
| Senhas armazenadas somente como resultado de uma função de proteção própria para senhas, lenta e com valor aleatório único por senha. Nunca criptografia reversível, e nunca registradas em logs | **Proposto** |
| Exigir senhas de comprimento adequado e recusar senhas comuns ou já vazadas, sem regras de composição arbitrárias nem troca periódica obrigatória, conforme recomendações atuais | **Proposto** |
| Limitar tentativas de acesso e responder com mensagens genéricas, sem revelar se uma conta existe | **Proposto** |
| Recuperação de acesso com código de uso único e validade curta | **Proposto** |
| Sessões com prazo de validade, encerradas ao sair e ao trocar a senha | **Proposto** |

### Decisões pendentes (A definir)

- Métodos de entrada (por exemplo, e-mail e senha, outros).
- Verificação em duas etapas.
- Uso de serviço externo de identidade.
- Função de proteção de senhas, seguindo recomendações atuais de fontes reconhecidas (por exemplo, o OWASP) na data da decisão, e seus parâmetros.
- Comprimento mínimo, duração das sessões e limites de tentativas.

## 7. Controle de acesso e permissões

| Requisito | Situação |
|---|---|
| Cada usuário acessa apenas os seus dados | **Definido** (arquitetura, seção 4.5) |
| Regras de acesso conferidas do lado que o usuário não controla, e não apenas na interface | **Definido** (arquitetura, seção 4.1) |
| Verificar a autorização em cada pedido ao sistema | **Definido** (arquitetura, seção 5, fluxos conceituais: a cada pedido a autorização confere o que a pessoa pode acessar) |
| O acesso à produção é restrito | **Definido** (roadmap, Fase 7) |
| Testar o acesso indevido entre usuários antes do lançamento | **Definido** (roadmap, Fase 6) |
| Negar por padrão: o que não foi expressamente permitido é recusado | **Proposto** |
| Acesso da equipe a dados de usuários somente quando necessário, restrito e registrado | **Proposto** |
| Contas técnicas e chaves de serviço com o mínimo de permissões | **Proposto** |
| Se houver compartilhamento (hipóteses H6 e H10): somente com consentimento do usuário, com alcance limitado e podendo ser revogado | **Proposto**, condicionado a H6 e H10 |

### Decisões pendentes (A definir)

- Modelo de permissões e papéis (arquitetura, seção 4.5).
- Se haverá acesso compartilhado a um pet, o que depende da confirmação de H6 e H10 e da definição do MVP.

## 8. Princípios da LGPD (diretrizes preliminares)

> **Diretrizes preliminares.** Esta seção apresenta diretrizes preliminares de privacidade, em linguagem simplificada. Ela **não constitui parecer jurídico** e **não comprova conformidade** com a LGPD. A validação por profissional jurídico é obrigatória antes do lançamento (roadmap, Fase 6).

Resumo dos princípios da Lei 13.709/2018 (LGPD) e do que significam para o projeto:

| Princípio | O que significa para o PetLife | Situação |
|---|---|---|
| Finalidade | Cada dado é coletado para um propósito definido e informado | **Definido** (roadmap, Fase 3: finalidade de cada dado) |
| Adequação | O uso do dado é compatível com a finalidade informada | **Proposto** |
| Necessidade | Coletar apenas o mínimo necessário | **Definido** (arquitetura, seção 6, e roadmap) |
| Livre acesso | O usuário pode consultar seus dados de forma simples | **Definido** (arquitetura, seção 6: mecanismos de exercício de direitos) |
| Qualidade dos dados | O usuário pode corrigir dados incorretos | **Definido** (arquitetura, seção 6) |
| Transparência | Informações claras sobre o tratamento, inclusive sobre as cópias de segurança | **Definido** (arquitetura, seção 6, e roadmap, Fase 8) |
| Segurança | Medidas técnicas e administrativas de proteção | **Definido** (arquitetura, seção 3, segurança em camadas; roadmap, práticas em todas as fases, segurança) |
| Prevenção | Evitar danos antes que ocorram: avaliação de riscos e testes | **Definido** (roadmap, Fases 4 e 6) |
| Não discriminação | Os dados não são usados para fins discriminatórios ilícitos ou abusivos | **Proposto** |
| Responsabilização e prestação de contas | Registrar decisões e poder demonstrar as medidas adotadas | **Definido** (roadmap, práticas em todas as fases, decisões e hipóteses) |

### Direitos dos usuários

O sistema deverá oferecer mecanismos para o exercício dos direitos aplicáveis aos usuários, como consultar, corrigir, exportar e excluir os seus dados, observadas as condições e os limites previstos na legislação (**Definido**: arquitetura, seção 6).

Os direitos citados são **exemplos**, não uma lista exaustiva. Na LGPD eles incluem, entre outros e conforme aplicável, a confirmação do tratamento, o acesso, a correção, a eliminação, a portabilidade e a revogação do consentimento. A lista completa dos direitos aplicáveis, suas condições e seus limites **deve ser confirmada por profissional jurídico**.

### Decisões pendentes (A definir, com validação jurídica)

- Base legal de cada tratamento.
- Indicação de encarregado e canal de contato com os titulares, conforme a legislação e a regulamentação da autoridade (ANPD).
- Conteúdo da política de privacidade e dos termos de uso (elaboração e revisão na Fase 6).
- Registro das operações de tratamento.
- Tratamento de dados de menores de idade, se o público os incluir (veja a seção 5).

## 9. Criptografia e proteção dos dados

| Requisito | Situação |
|---|---|
| Comunicação sempre cifrada | **Definido** (arquitetura, seção 4.2) |
| Proteção dos dados armazenados, incluindo cifragem em repouso e controle de acesso ao armazenamento | **Definido** (arquitetura, seção 4.9) |
| Comunicação cifrada, segredos próprios e acesso restrito no ambiente de produção | **Definido** (roadmap, Fase 7) |
| Validar todos os dados recebidos antes de qualquer uso | **Definido** (arquitetura, seção 4.2) |
| Usar algoritmos e bibliotecas consolidados e mantidos. **Nunca criar criptografia própria** | **Proposto** |
| Gerir chaves fora do código, com acesso restrito e possibilidade de troca | **Proposto** |
| Cópias de segurança também cifradas | **Proposto** |

### Decisões pendentes (A definir)

- Quais algoritmos, versões e bibliotecas, na data da decisão e seguindo recomendações atuais.
- O que será cifrado e em que nível (por exemplo, volume inteiro ou campos específicos).
- Como as chaves serão geradas, guardadas e trocadas.

## 10. Cópias de segurança e recuperação

| Requisito | Situação |
|---|---|
| Cópias de segurança e plano de recuperação | **Definido** (arquitetura, seção 4.9) |
| Cópias de segurança ativas na produção | **Definido** (roadmap, Fase 7) |
| Testar a cópia de segurança e a restauração antes do lançamento, e depois periodicamente | **Definido** (roadmap, Fases 6 e 8) |
| A remoção de dados nas cópias de segurança segue uma política de retenção e exclusão, sem promessa de exclusão imediata de todas as cópias | **Definido** (arquitetura, seções 5 e 6) |
| A política deve prever por quanto tempo as cópias são mantidas e como as exclusões já solicitadas são tratadas se uma cópia for restaurada | **Definido** (arquitetura, seção 6) |
| Cópias guardadas separadas do ambiente principal, com acesso restrito | **Proposto** |
| Definir, antes do lançamento, quanto tempo de dados se aceita perder e em quanto tempo o serviço deve voltar | **Proposto** |

### Decisões pendentes (A definir)

- Frequência, local e retenção das cópias.
- Metas de perda máxima aceitável e de tempo de recuperação.
- Política de retenção e exclusão (arquitetura, seção 8, item 5).

## 11. Prevenção e resposta a incidentes

### Prevenção

- Varredura de segredos e atualização de dependências (roadmap, Fase 5): **Definido**.
- Revisão de segurança a cada etapa de desenvolvimento e ao fim de cada fase: **Definido** (roadmap).
- Avaliação de riscos de segurança e privacidade do desenho, com resumo público e detalhes sensíveis fora do repositório: **Definido** (roadmap, Fase 4).
- Registros técnicos para investigação, sem credenciais nem dados pessoais desnecessários: **Definido** (arquitetura, seção 4.10).

### Resposta

O plano de resposta a incidentes é um entregável da Fase 7 (**Definido**). Ele deverá prever o que fazer se uma credencial vazar ou se dados forem expostos, e como comunicar os usuários e as autoridades quando aplicável. As etapas abaixo são uma **proposta** de estrutura para esse plano:

| Etapa | O que fazer |
|---|---|
| 1. Detectar e registrar | Identificar o incidente e anotar o que se sabe, sem expor dados sensíveis |
| 2. Conter | Interromper o acesso indevido, por exemplo bloqueando contas ou chaves afetadas |
| 3. Avaliar | Definir quais dados e quais pessoas foram afetados e a gravidade |
| 4. Corrigir e recuperar | Eliminar a causa, restaurar o serviço e confirmar que o problema não voltou |
| 5. Comunicar | Avisar os usuários afetados e, quando a legislação exigir, a autoridade, com apoio jurídico |
| 6. Aprender | Registrar a causa e o que mudou, sem detalhes que facilitem novos ataques |

### Se uma credencial vazar (**Proposto**)

1. Considerar a credencial comprometida imediatamente.
2. **Revogar e trocar** a credencial no serviço de origem. Essa é a ação mais importante.
3. Verificar se houve uso indevido.
4. Só depois remover o segredo do histórico do repositório. Apagar o arquivo não basta, porque o histórico guarda a versão antiga.
5. Registrar o ocorrido e o que mudou para evitar repetição.

### Relato de vulnerabilidades

Quem encontrar uma falha não deve divulgá-la publicamente nem abrir uma issue pública com detalhes. O canal de relato privado está **previsto** (arquivo `SECURITY.md`, ainda não publicado). O contato alternativo é **A definir**.

### Decisões pendentes (A definir)

- Ferramentas de monitoramento e de alerta.
- Classificação de gravidade, papéis e prazos internos de resposta.
- Modelo de comunicação aos usuários e às autoridades (com validação jurídica).

## 12. Requisitos mínimos antes do lançamento

Nenhum destes itens está cumprido hoje, porque ainda não existe produto. Eles reúnem os critérios do roadmap e os requisitos deste documento e funcionam como condição para a decisão de lançar (Fase 6 para Fase 7).

| Requisito mínimo | Situação |
|---|---|
| [ ] Nenhuma credencial exposta no código, no histórico, nos arquivos de configuração, nos registros de execução nem nos ambientes de desenvolvimento | **Definido** (roadmap, Fase 5) |
| [ ] Visibilidade do repositório reavaliada e decisão registrada | **Definido** (roadmap, Fase 4) |
| [ ] Ambientes separados, com segredos próprios de produção, fora do repositório | **Definido** (roadmap, Fases 4 e 7) |
| [ ] Comunicação cifrada e dados armazenados protegidos | **Definido** (arquitetura, seções 4.2 e 4.9) |
| [ ] Autenticação conforme a seção 6, com senhas nunca em texto puro | **Definido** (arquitetura, seção 4.4) e **Proposto** (detalhes da seção 6) |
| [ ] Controle de acesso testado, inclusive o acesso indevido entre usuários | **Definido** (roadmap, Fase 6) |
| [ ] Revisão final de segurança concluída | **Definido** (roadmap, Fase 6) |
| [ ] Nenhuma falha de segurança grave conhecida em aberto no produto e no código | **Definido** (roadmap, Fase 6: nenhum erro crítico ou falha de segurança grave conhecida em aberto) |
| [ ] Nenhuma vulnerabilidade grave conhecida em aberto nas dependências | **Proposto** |
| [ ] Cópia de segurança e restauração testadas com sucesso, e exclusão de dados verificada | **Definido** (roadmap, Fase 6) |
| [ ] Política de privacidade e termos de uso revisados por profissional jurídico e publicados | **Definido** (roadmap, Fases 6 e 7) |
| [ ] Mecanismos de exercício dos direitos dos usuários implementados e testados | **Definido** (roadmap, Fase 7) |
| [ ] Registros técnicos limitados ao necessário, sem credenciais nem dados pessoais desnecessários | **Definido** (roadmap, Fase 7) |
| [ ] Dados reais usados somente nos ambientes e nas condições permitidos após o alinhamento documental: produção e, se confirmado, testes fechados autorizados e controlados | **A definir** (divergência entre roadmap e arquitetura; veja a seção 13) |
| [ ] Plano de resposta a incidentes e canal de suporte e relato prontos | **Definido** (roadmap, Fase 7) |
| [ ] Código e documentação feitos com auxílio de inteligência artificial revisados e verificados | **Definido** (roadmap, Fase 5) |
| [ ] Decisão de lançar registrada pelo responsável | **Definido** (roadmap, Fase 6) |

## 13. Decisões técnicas pendentes (resumo)

| Tema | Decisão pendente | Quando |
|---|---|---|
| Dados | Campos coletados, retenção, local de guarda, menores de idade, uso de dados reais em testes fechados (pendência P1) | Fases 3 e 4 |
| Autenticação | Métodos, verificação em duas etapas, serviço externo, função de proteção de senhas | Fase 4 |
| Acesso | Modelo de permissões e papéis, compartilhamento (H6 e H10) | Fases 3 e 4 |
| LGPD | Bases legais, encarregado e canal de contato, textos de privacidade | Fases 3 a 6, com validação jurídica |
| Criptografia | Algoritmos, nível de cifragem, gestão de chaves | Fase 4 |
| Cópias de segurança | Frequência, local, retenção, metas de recuperação, política de exclusão | Fase 4 |
| Incidentes | Monitoramento, gravidade, papéis, comunicação | Fases 4 e 7 |
| Repositório | Visibilidade e local do código-fonte | Fase 4 |

### Pendências de alinhamento documental

Divergências entre documentos já aprovados. **Nenhum documento foi alterado.** A resolução depende de decisão do responsável e exigirá atualizar um dos documentos.

| ID | Pendência | Documentos envolvidos | Situação |
|---|---|---|---|
| P1 | **Uso de dados reais.** A arquitetura diz "dados reais somente em produção" (seção 4.10) e "dados de teste nunca são dados reais" (seção 6). O roadmap (práticas em todas as fases e Fases 6 e 7) prevê dados reais em produção e também em testes fechados, autorizados e controlados | `arquitetura/visao-geral.md` e `roadmap.md`, ambos aprovados e publicados | Em aberto. Enquanto não for resolvida, o uso de dados reais em testes fechados é tratado neste documento como **A definir** |

O rascunho do plano de testes (`docs/testes.md`, em revisão e não publicado) contém uma regra semelhante e deve acompanhar a resolução da P1.

## 14. Revisão deste documento

Este documento é revisado ao fim de cada fase do roadmap, antes do lançamento, depois de qualquer incidente e sempre que mudar uma tecnologia ou o tipo de dado tratado.

### Documentos relacionados

Situação conferida no repositório em 2026-12-16.

| Documento | Situação |
|---|---|
| [README](../README.md) | Publicado |
| [Roadmap](roadmap.md) | Publicado |
| [Arquitetura: visão geral](arquitetura/visao-geral.md) | Publicado |
| `docs/produto/visao.md` (visão do produto) | Aprovado, aguardando publicação |
| `docs/testes.md` (plano de testes) | Previsto, ainda não publicado |
| `SECURITY.md` (relato de vulnerabilidades) | Previsto, ainda não publicado |

### Histórico

| Data | Alteração |
|---|---|
| 2026-12-16 | Primeira versão (proposta): requisitos definidos, requisitos propostos e decisões pendentes, com pendência de alinhamento documental registrada |
