# Roadmap

> Este documento é público. Ele não contém informações comerciais, como preços ou estratégias de monetização, que são tratadas fora deste repositório.

## Como usar este roadmap

- O roadmap descreve **fases e critérios**, não datas. Nenhum prazo é prometido. Estimativas só serão feitas quando houver base para elas.
- **Hipóteses não são decisões.** As hipóteses H1 a H10 da [visão do produto](produto/visao.md) continuam não validadas até que uma fase as confirme ou refute, com evidência registrada.
- **Nenhuma tecnologia está escolhida.** A escolha acontece na Fase 4 e é registrada em `decisoes/`, a começar pela decisão 0001 (plataforma e tecnologia), prevista e ainda pendente.
- Uma fase só avança quando seus critérios de conclusão e suas condições para avançar são cumpridos. As condições para avançar de uma fase são os critérios de entrada da fase seguinte. Voltar a uma fase anterior é permitido e esperado, com o motivo registrado.
- O progresso de cada fase é acompanhado pelos status descritos em [Acompanhamento do progresso](#acompanhamento-do-progresso).
- O plano considera **uma pessoa desenvolvendo de forma independente**: uma fase por vez, escopo mínimo, etapas pequenas e apoio pontual de terceiros apenas onde indicado.

## Visão geral das fases

| Fase | Nome | Pergunta que a fase responde | Status |
|---|---|---|---|
| 1 | Descoberta do problema | O problema existe, é relevante e para quem? | Não iniciada |
| 2 | Pesquisa de mercado | Que soluções existem e o que deixam de atender? | Não iniciada |
| 3 | Definição do MVP | Qual é o menor produto que comprova o valor? | Não iniciada |
| 4 | Planejamento técnico | Como construí-lo de forma simples e segura? | Não iniciada |
| 5 | Desenvolvimento | O MVP foi construído e testado, etapa por etapa? | Não iniciada |
| 6 | Testes e validação | O MVP funciona, é seguro e entrega valor a pessoas reais? | Não iniciada |
| 7 | Lançamento | Ele pode ir ao ar de forma controlada e segura? | Não iniciada |
| 8 | Evolução do produto | Como melhorar de forma contínua e sustentável? | Não iniciada |

A Fase 8 começa após o lançamento do produto (Fase 7) e passa a ser contínua enquanto ele estiver ativo.

## Acompanhamento do progresso

### Status

| Status | Significado |
|---|---|
| **Não iniciada** | Nenhuma atividade da fase começou |
| **Em andamento** | Há atividades da fase em execução, incluindo as que faltam para concluir ou publicar algo já aprovado |
| **Em revisão** | As atividades terminaram e os critérios de conclusão estão sendo verificados. Os resultados e os documentos aguardam revisão e aprovação |
| **Concluída** | Os critérios de conclusão foram cumpridos e verificados, as condições para avançar foram atendidas e a decisão do responsável foi registrada |
| **Bloqueada** | Não é possível continuar por um impedimento ou por uma dependência não resolvida. O motivo e o que é necessário para destravar são registrados |

### Regras

1. No máximo **uma fase** fica em "Em andamento" por vez.
2. Toda mudança de status é registrada no registro de progresso abaixo, com a **data real** da mudança e uma observação curta.
3. Se a revisão encontrar problemas, a fase volta de "Em revisão" para "Em andamento".
4. Uma fase só chega a "Concluída" depois que tudo o que foi produzido com auxílio de inteligência artificial foi revisado e verificado (veja [Práticas em todas as fases](#práticas-em-todas-as-fases)).
5. Quando o projeto volta a uma fase anterior, a fase reaberta passa a "Em andamento" e a fase em que o projeto estava passa a "Bloqueada", com o motivo registrado. Ao bloquear uma fase, o status que ela tinha antes do bloqueio (por exemplo, "Em andamento" ou "Em revisão") é registrado no registro de progresso, para que ela possa ser retomada corretamente. Ao destravar, ela retoma o status registrado.
6. A Fase 8 é contínua. Ela permanece "Em andamento" enquanto o produto estiver ativo e só é marcada como "Concluída" se o produto for encerrado. Os ciclos de melhoria da Fase 8 não alteram o status das fases 3 a 7.
7. O motivo de um bloqueio é registrado de forma resumida, **sem informações internas ou comerciais**.

### Registro de progresso

As datas abaixo são **datas reais**, preenchidas quando a mudança acontecer. Elas não são previsões.

| Data | Fase | Mudança de status | Observação |
|---|---|---|---|
| (sem registros) | | | Nenhuma fase foi iniciada até o momento |

## Ponto de partida

A fundação documental do projeto **ainda está em andamento**. Ela não é uma fase numerada e é a base sobre a qual as fases se apoiam.

Um documento só é marcado como **Concluída** quando está finalizado **e** publicado no repositório. A situação abaixo é a de **2026-12-15** e será atualizada conforme os documentos avançarem.

| Item | Status | Observação |
|---|---|---|
| `docs/arquitetura/visao-geral.md` | Concluída | Publicado no repositório |
| `README.md` | Em andamento | Conteúdo aprovado, aguardando publicação |
| `docs/produto/visao.md` | Em revisão | Aguardando aprovação final e publicação |
| `.gitignore` | Em revisão | Aguardando aprovação final e publicação |
| `SECURITY.md` | Em revisão | Aguardando aprovação final e publicação |
| `.github/` (modelos de issue e de pull request) | Em revisão | Aguardando aprovação final e publicação |
| `docs/seguranca.md` | Em revisão | Aguardando aprovação final e publicação |
| `docs/testes.md` | Em revisão | Aguardando aprovação final e publicação |
| `docs/arquitetura/decisoes/0001-plataforma-e-tecnologia.md` | Não iniciada | Documento previsto, ainda não criado. A decisão permanece pendente e será elaborada na Fase 4. |
| `docs/roadmap.md` | Em revisão | Este documento |
| Configurações de segurança do repositório (veja [seguranca.md](seguranca.md)) | Não iniciada | Ativação ainda não realizada |

Na data indicada acima, os links deste roadmap para documentos ainda não publicados não funcionam. Eles passarão a funcionar quando esses documentos forem publicados.

## Práticas em todas as fases

| Tema | O que vale em toda fase |
|---|---|
| Segurança | Segredos nunca no repositório; menor acesso necessário; revisão de segurança ao fim de cada fase (veja [seguranca.md](seguranca.md)) |
| Privacidade | Coletar apenas o necessário; nenhum dado pessoal de pesquisa, teste ou usuário no repositório; adequação à LGPD validada com profissional jurídico |
| Dados reais e fictícios | Dados fictícios são o padrão em desenvolvimento, testes, exemplos e documentação. Dados reais só podem ser usados em produção ou em testes fechados, autorizados e controlados, quando realmente necessários, com acesso restrito e apenas o necessário. Nunca no ambiente comum de desenvolvimento, em exemplos ou na documentação |
| Qualidade | Nada é considerado pronto sem o critério de "pronto" definido em [testes.md](testes.md); só se registra como feito o que foi verificado |
| Inteligência artificial | Código, documentação técnica e implementações produzidos com auxílio de inteligência artificial precisam ser **revisados e verificados** por uma pessoa antes de serem considerados concluídos. A verificação inclui executar os testes, conferir as afirmações e as referências em fontes confiáveis e revisar o conteúdo quanto à segurança e à privacidade. Segredos, credenciais e dados pessoais de usuários não são fornecidos a ferramentas de inteligência artificial |
| Decisões e hipóteses | Toda decisão relevante é registrada; toda hipótese mantém seu status até ser validada |
| Repositório público | Nenhuma informação comercial ou confidencial; a visibilidade é reavaliada antes do primeiro código-fonte |
| Informações internas e comerciais | Preços, estratégias, análises de concorrentes, dados de pesquisa e detalhes sensíveis de riscos ficam **fora** deste repositório. Apenas resumos, sem informações sensíveis, são públicos |
| Escopo | Mudanças vão para uma lista de pendências e só entram no escopo por decisão registrada |

---

## Fase 1. Descoberta do problema

**Status:** Não iniciada.

**Objetivo.** Verificar, com pessoas reais, se o problema descrito na hipótese de partida existe, se é relevante e para quais perfis, antes de qualquer desenvolvimento.

**Atividades principais.**

- Definir por escrito, **antes de começar**, o critério de sucesso e o mínimo de conversas necessário (quantidade: **A definir**).
- Preparar um roteiro de entrevista e um questionário curto, a partir das hipóteses H1 a H6 e H8 a H10. A H7 é tratada na Fase 2.
- Entrevistar responsáveis por animais de estimação de perfis variados e observar como organizam as informações hoje.
- Registrar os resultados de forma resumida e anônima.
- Comparar os resultados com os critérios definidos e atualizar o status das hipóteses.

**Entregáveis.**

- Documento de método da pesquisa: roteiro e critérios de sucesso, sem dados pessoais.
- Resumo anônimo dos achados.
- Atualização da [visão do produto](produto/visao.md): problema, público e hipóteses com status e evidência resumida.
- Decisão registrada: continuar, ajustar ou encerrar.

**Critérios de conclusão.**

- [ ] Critérios de sucesso definidos antes da pesquisa e aplicados depois dela
- [ ] Cada hipótese estudada tem status (confirmada, refutada ou inconclusiva) e evidência resumida
- [ ] O problema foi confirmado, reescrito ou descartado
- [ ] O público foi refinado, ou registrou-se que nenhum perfil se mostrou relevante

**Condições para avançar.**

- Decisão registrada de que o problema justifica seguir.
- Se os resultados forem inconclusivos, faz-se uma nova rodada curta ou um ajuste, em vez de avançar.
- Nenhum dado de participantes no repositório.

**Segurança, privacidade e qualidade nesta fase.** Participantes informados e com consentimento; dados anonimizados e guardados fora do repositório; apenas o necessário é coletado; os critérios são fixados antes para evitar interpretar os resultados a favor do que se deseja.

---

## Fase 2. Pesquisa de mercado

**Status:** Não iniciada.

**Objetivo.** Entender que soluções as pessoas já usam e o que deixam de atender, para decidir onde o PetLife pode se diferenciar com base em evidências, e não em suposições.

**Atividades principais.**

- Levantar as soluções em uso (aplicativos, planilhas, cadernetas, anotações), incluindo as citadas nas entrevistas.
- Avaliar o que cada uma faz bem e o que deixa de atender (hipótese H7).
- Verificar se há necessidades específicas do contexto brasileiro.
- Confrontar os possíveis diferenciais com os achados da Fase 1.
- Registrar fontes e a data de cada consulta. Informação desatualizada não é tratada como atual.
- Aspectos comerciais (como modelo de cobrança e preços) são pesquisados e decididos fora deste repositório.

**Entregáveis.**

- Resumo interno da pesquisa, mantido fora do repositório público.
- Versão pública, resumida e sem informações comerciais: atualização da seção de diferenciais e da H7 na [visão do produto](produto/visao.md).
- Lista priorizada de necessidades e possíveis diferenciais, para alimentar a Fase 3.
- Decisão registrada: seguir, reposicionar ou encerrar.

**Critérios de conclusão.**

- [ ] H7 com status e evidência resumida
- [ ] Cada diferencial listado está sustentado por evidência, ou há o registro de que nenhum diferencial foi comprovado
- [ ] Fontes registradas

**Condições para avançar.**

- Decisão registrada de que há espaço para o produto.
- Lista priorizada de necessidades e possíveis diferenciais para alimentar a definição do MVP.

**Segurança, privacidade e qualidade nesta fase.** Respeitar os termos de uso e os direitos autorais das fontes, sem copiar conteúdo; não coletar dados pessoais de terceiros; nenhuma afirmação sobre o mercado sem fonte verificável.

---

## Fase 3. Definição do MVP

**Status:** Não iniciada.

**Objetivo.** Definir o menor conjunto de funcionalidades que permita comprovar o valor do PetLife para o público identificado.

**Atividades principais.**

- Escolher, com base nos achados, quais áreas (saúde, vacinação, alimentação, cuidados e rotina) entram no primeiro lançamento. Nem todas precisam entrar.
- Decidir sobre a H9 (gastos) e a H10 (compartilhamento): só entram se tiverem sido confirmadas. Caso contrário, ficam para depois.
- Descrever cada funcionalidade em linguagem simples, com critério de aceitação testável.
- Listar explicitamente o que fica **fora** do MVP.
- Mapear os dados pessoais que o MVP coletaria, a finalidade de cada um, se são realmente necessários e como o usuário poderá exercer seus direitos sobre eles.
- Definir como o sucesso do MVP será medido (critérios: **A definir** nesta fase).
- Fazer esboços simples das telas principais.

**Entregáveis.**

- Escopo do MVP, documentado em `docs/produto/` (nome do arquivo: **A definir**): funcionalidades, critérios de aceitação e itens fora do escopo.
- Inventário de dados do MVP, com a finalidade de cada dado.
- Esboços das telas principais.
- Critérios de sucesso do MVP.
- Atualização das áreas de atuação na [visão do produto](produto/visao.md).

**Critérios de conclusão.**

- [ ] Cada funcionalidade é rastreável a uma hipótese confirmada ou a uma evidência das fases 1 e 2
- [ ] O escopo cabe no que uma pessoa consegue construir e testar; o que não cabe foi para "fora do escopo"
- [ ] Nenhum dado coletado sem finalidade definida
- [ ] Critérios de sucesso do MVP definidos, para serem usados na Fase 6

**Condições para avançar.**

- Aprovação do escopo pelo responsável, que passa a ser a base do projeto.
- Mudanças posteriores seguem o registro de decisões, sem entrar "por fora".

**Segurança, privacidade e qualidade nesta fase.** Coletar o mínimo de dados; identificar os dados mais sensíveis, especialmente os que permitem identificar ou revelar informações sobre os responsáveis; qualquer compartilhamento de informações exige consentimento claro do usuário; critérios de aceitação que possam ser testados.

---

## Fase 4. Planejamento técnico

**Status:** Não iniciada.

**Objetivo.** Escolher, com base no escopo aprovado, as tecnologias e o desenho técnico mais simples que atendam o MVP, e preparar o ambiente de trabalho.

**Atividades principais.**

- Comparar opções e registrar a decisão de plataforma e tecnologia (decisão 0001).
- Decidir, com um registro cada, a autenticação e a autorização, o modelo de dados e o armazenamento, a hospedagem e os ambientes, as cópias de segurança (com retenção e exclusão) e o uso, ou não, de serviços externos.
- Avaliar os riscos de segurança e privacidade do desenho: o que pode dar errado, que dados seriam expostos, quem poderia abusar.
- Definir as ferramentas de teste e o processo de entrega, conforme [testes.md](testes.md).
- Dividir o MVP em etapas pequenas, ordenadas e testáveis.
- Preparar ambientes separados e a gestão de segredos.
- **Reavaliar a visibilidade do repositório** e decidir onde ficará o código-fonte, antes do primeiro código.

**Entregáveis.**

- Registros de decisão em `docs/arquitetura/decisoes/`, inclusive sobre as ferramentas de teste e o processo de entrega.
- [Arquitetura](arquitetura/visao-geral.md) atualizada: os itens "A definir" substituídos pelo que foi decidido.
- Plano de desenvolvimento por etapas.
- Avaliação de riscos: resumo público, com os detalhes sensíveis mantidos fora do repositório.
- Decisão registrada sobre a visibilidade do repositório.
- Ambiente de desenvolvimento preparado.

**Critérios de conclusão.**

- [ ] Toda decisão técnica relevante registrada, com alternativas e motivo
- [ ] Nenhuma tecnologia ou serviço externo adotado sem avaliação de segurança e de privacidade, inclusive de onde os dados ficarão guardados
- [ ] Etapas pequenas definidas, com a primeira pronta para começar
- [ ] Visibilidade do repositório reavaliada e decisão registrada
- [ ] Ambientes separados e gestão de segredos preparados fora do repositório

**Condições para avançar.**

- Aprovação do plano pelo responsável.
- Visibilidade do repositório decidida **antes de qualquer código-fonte ou informação comercial** entrar nele.
- Segredos e ambientes configurados fora do repositório.

**Segurança, privacidade e qualidade nesta fase.** Simplicidade primeiro: a menor arquitetura que atenda o MVP; seguir os princípios da [arquitetura](arquitetura/visao-geral.md) e da [segurança](seguranca.md); plano de testes definido antes de começar a programar.

---

## Fase 5. Desenvolvimento

**Status:** Não iniciada.

**Objetivo.** Construir o MVP em etapas pequenas, cada uma testada, revisada e documentada.

**Atividades principais.**

- Implementar uma etapa por vez, na ordem do plano, e só seguir depois de testar e revisar a etapa atual.
- Escrever os testes junto com o código.
- Revisar a segurança a cada etapa: segredos, validação de entradas e controle de acesso.
- Revisar e verificar o código e a documentação produzidos com auxílio de inteligência artificial antes de considerá-los concluídos.
- Usar exclusivamente dados fictícios no desenvolvimento e nos testes desta fase, nos exemplos e na documentação. A exceção para dados reais fica restrita aos testes fechados da Fase 6, nas condições estabelecidas em [Práticas em todas as fases](#práticas-em-todas-as-fases).
- Manter as dependências atualizadas e monitoradas.
- Atualizar a documentação a cada mudança relevante.
- Encaminhar pedidos de mudança de escopo para a lista de pendências.
- Registrar o progresso real: o que foi feito e o que foi efetivamente testado.

**Entregáveis.**

- MVP funcional, com testes automatizados.
- Documentação técnica e registro de decisões atualizados.
- Lista de pendências e de problemas conhecidos, com a gravidade de cada um.

**Critérios de conclusão.**

- [ ] Todas as funcionalidades do MVP implementadas conforme os critérios de aceitação
- [ ] O critério de "pronto" de [testes.md](testes.md) cumprido em cada etapa
- [ ] Todo código e toda documentação produzidos com auxílio de inteligência artificial revisados e verificados
- [ ] Nenhuma credencial exposta no código, no histórico do repositório, nos arquivos de configuração, nos registros de execução nem nos ambientes de desenvolvimento (verificação feita)

**Condições para avançar.**

- MVP completo e estável em ambiente de teste.
- Problemas conhecidos listados e classificados por gravidade.

**Segurança, privacidade e qualidade nesta fase.** É a fase em que mais se aplica o plano de segurança: varredura de segredos, atualização de dependências, dados fictícios, validação de entradas e isolamento dos dados de cada usuário. A revisão própria usa o checklist do modelo de pull request.

---

## Fase 6. Testes e validação

**Status:** Não iniciada.

**Objetivo.** Verificar que o MVP funciona, é seguro e entrega o valor esperado a pessoas reais, antes do lançamento.

**Atividades principais.**

- Executar os testes completos dos fluxos principais, no celular e no computador.
- Fazer a revisão final de segurança, incluindo o teste de acesso indevido entre usuários.
- Testar a cópia de segurança e a restauração, e verificar a exclusão de dados.
- Fazer um teste fechado com um grupo pequeno de pessoas reais, com consentimento e dados mínimos (tamanho do grupo: **A definir** antes de começar).
- Medir o sucesso do MVP pelos critérios definidos na Fase 3.
- Corrigir os erros por ordem de gravidade e repetir os testes.
- Elaborar a política de privacidade e os termos de uso e submetê-los à revisão de um profissional jurídico.

**Entregáveis.**

- Registro dos testes executados e de seus resultados reais.
- Resumo anônimo da validação com usuários.
- Lista de correções feitas e de pendências restantes.
- Política de privacidade e termos de uso revisados.
- Decisão registrada: lançar, ajustar ou adiar.

**Critérios de conclusão.**

- [ ] Fluxos principais testados e funcionando nos dois tipos de dispositivo
- [ ] Nenhum erro crítico ou falha de segurança grave conhecida em aberto
- [ ] Restauração de cópia de segurança testada com sucesso e exclusão de dados verificada
- [ ] Critérios de sucesso do MVP avaliados, com o resultado registrado, seja atingido ou não
- [ ] Política de privacidade e termos de uso revisados por profissional jurídico

**Condições para avançar.**

- Decisão explícita de lançar. Se os critérios não foram atingidos, ajusta-se e repete-se, sem avançar.
- Pendências restantes aceitas por escrito pelo responsável.

**Segurança, privacidade e qualidade nesta fase.** Participantes informados e com consentimento. Dados fictícios são o padrão; dados reais só podem ser usados em testes fechados, autorizados e controlados, quando realmente necessários, com acesso restrito e apenas o necessário, e nunca no ambiente comum de desenvolvimento, em exemplos ou na documentação. Falha de segurança grave bloqueia o lançamento.

---

## Fase 7. Lançamento

**Status:** Não iniciada.

**Objetivo.** Colocar o PetLife em produção de forma controlada e segura, e dar suporte aos primeiros usuários.

**Atividades principais.**

- Preparar o ambiente de produção, separado dos de teste, com segredos próprios, comunicação cifrada, cópias de segurança ativas e registros de atividade limitados ao necessário.
- Definir o canal de suporte e a forma de relatar problemas e vulnerabilidades.
- Preparar um plano de resposta a incidentes: o que fazer se uma credencial vazar ou dados forem expostos, e como comunicar os usuários e as autoridades quando aplicável.
- Publicar a política de privacidade e os termos de uso.
- Lançar de forma controlada, começando por um grupo limitado.
- Acompanhar de perto o período inicial (duração: **A definir** antes do lançamento) e corrigir rapidamente o que surgir.
- Ações comerciais, como divulgação e modelo de cobrança, são conduzidas fora deste repositório.

**Entregáveis.**

- Sistema em produção.
- Canal de suporte funcionando.
- Plano de resposta a incidentes.
- Política de privacidade e termos de uso publicados.
- Registro do lançamento: versão e data reais.

**Critérios de conclusão.**

- [ ] Produção estável, com cópias de segurança e monitoramento funcionando
- [ ] Nenhum segredo exposto (verificação feita)
- [ ] Suporte e plano de incidentes prontos
- [ ] Documentos de privacidade publicados e mecanismos de exercício de direitos dos usuários implementados e testados antes do lançamento

**Condições para avançar.**

- Período inicial de observação concluído, sem incidentes graves em aberto.
- Aprendizados registrados e priorizados.

**Segurança, privacidade e qualidade nesta fase.** Dados fictícios são o padrão fora da produção. Dados reais são usados em produção e, antes dela, apenas nos testes fechados, autorizados e controlados, da Fase 6, quando realmente necessários; nunca no ambiente comum de desenvolvimento, em exemplos ou na documentação. O acesso à produção é restrito; os registros não guardam credenciais nem dados pessoais desnecessários; qualquer incidente é tratado conforme o plano.

---

## Fase 8. Evolução do produto

**Status:** Não iniciada.

**Objetivo.** Melhorar o PetLife de forma contínua e sustentável, com base no uso real, mantendo segurança, privacidade e qualidade.

**Atividades principais.**

- Coletar e analisar feedback e uso, com o mínimo de dados necessário e com transparência para o usuário.
- Priorizar as melhorias. Cada nova funcionalidade percorre um ciclo reduzido: problema ou hipótese, definição, desenvolvimento, teste e lançamento, com o mesmo critério de qualidade.
- Revisar periodicamente as hipóteses e a [visão do produto](produto/visao.md).
- Manter dependências e correções de segurança em dia e fazer revisões periódicas de segurança.
- Testar periodicamente a restauração das cópias de segurança.
- Rever a arquitetura apenas quando houver necessidade comprovada.
- Atualizar este roadmap quando o rumo mudar.

**Entregáveis.**

- Lista de melhorias priorizada e atualizada.
- Versões lançadas, com registro das mudanças.
- Documentação e registro de decisões atualizados.
- Revisões periódicas de segurança registradas.

**Critérios de conclusão (de cada ciclo de melhoria).**

- [ ] A melhoria passou pelos testes e pelo critério de "pronto"
- [ ] Documentação atualizada
- [ ] Nenhuma piora de segurança ou de privacidade introduzida

**Condições para avançar.** Esta é uma fase contínua e não tem fase seguinte. Cada ciclo repete, em escala menor, a lógica das fases 3 a 7. Se as evidências mostrarem que o problema mudou, o projeto volta à Fase 1.

**Segurança, privacidade e qualidade nesta fase.** Cada mudança nova é avaliada quanto ao impacto em dados pessoais antes de ser construída; dependências vulneráveis são tratadas com prioridade; o uso de novos serviços externos exige nova avaliação.

---

## Histórico deste documento

| Data | Alteração |
|---|---|
| 2026-12-15 | Roadmap em 8 fases, com acompanhamento de progresso por status, objetivos, atividades, entregáveis, critérios de conclusão e condições para avançar |
