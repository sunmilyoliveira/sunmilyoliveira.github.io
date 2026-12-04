# Rotina Lab

**MVP de organização da rotina de laboratórios de Controle de Qualidade farmacêutico.**

> Projeto desenvolvido para o desafio de produto digital da DIO. O Rotina Lab parte de uma dor observada na experiência profissional da autora em Controle de Qualidade: acompanhar materiais, análises, responsáveis e prazos distribuídos pela rotina do laboratório.

## 1. A dor escolhida

Em uma rotina de Controle de Qualidade, diferentes materiais podem estar em quarentena, estoque, estoque do laboratório ou em análise. Cada material pode exigir um conjunto próprio de análises, ter criticidade e prazo específicos, e ser dividido entre diferentes analistas.

Quando essas informações ficam dispersas em planilhas, mensagens e controles individuais, aumenta o esforço para responder perguntas simples: o que está aguardando análise? Quem é responsável? Qual prazo está próximo? O que está em investigação, com OS ou OT? Quanto tempo uma análise levou desde o início até a conclusão?

A oportunidade do Rotina Lab é reunir esse acompanhamento em um único painel operacional. A experiência da autora como farmacêutica, com atuação em Controle de Qualidade na indústria farmacêutica, ajuda a definir o problema, a linguagem e os fluxos prioritários.

## 2. Público e oportunidade de mercado

**Público inicial (hipótese):** pequenos e médios laboratórios de Controle de Qualidade da indústria farmacêutica, equipes de qualidade em fabricantes de insumos e empresas que precisam organizar o fluxo de análises físico-químicas.

**Mercado total (TAM):** organizações que operam laboratórios de Controle de Qualidade e precisam coordenar materiais, pessoas, análises e prazos.

**Mercado atendível (SAM):** laboratórios farmacêuticos brasileiros de pequeno e médio porte que ainda usam controles manuais ou ferramentas genéricas para coordenar a rotina.

**Mercado inicial alcançável (SOM):** um grupo piloto de laboratórios e profissionais com quem seja possível conversar diretamente, demonstrar o MVP e observar o uso real.

Não foram incluídos números de TAM/SAM/SOM porque ainda não foi realizada uma pesquisa de mercado com fontes e critérios verificáveis. A etapa seguinte de validação deve levantar a quantidade de estabelecimentos elegíveis, filtrar o segmento atendível e entrevistar potenciais usuários antes de estimar receita ou participação de mercado.

## 3. Business Model Canvas (hipótese inicial)

| Bloco | Hipótese |
|---|---|
| Segmentos de clientes | Laboratórios de Controle de Qualidade farmacêutico, inicialmente pequenos e médios |
| Proposta de valor | Visão centralizada de materiais, prazos, análises e responsáveis; menos retrabalho no acompanhamento diário |
| Canais | Demonstração direta, networking profissional, LinkedIn e contato com gestores de laboratório |
| Relacionamento | Onboarding assistido e suporte próximo durante o piloto |
| Fontes de receita | Assinatura mensal por laboratório ou por faixa de usuários, a validar |
| Recursos principais | Aplicação web responsiva, banco de dados, autenticação, regras de acesso e conhecimento do fluxo de QC |
| Atividades principais | Desenvolvimento, manutenção, suporte, melhoria de usabilidade e validação com laboratórios |
| Parceiros principais | Profissionais de Controle de Qualidade, gestores de laboratório e provedores de infraestrutura digital |
| Estrutura de custos | Hospedagem, banco de dados, domínio, manutenção, suporte e aquisição de clientes |

Todos os blocos são hipóteses, não resultados de validação comercial. Preço, modelo de cobrança e disposição a pagar ainda precisam ser testados.

## 4. Tese que o MVP pretende testar

**Tese:** equipes de laboratórios de Controle de Qualidade valorizam uma ferramenta simples que reúna o acompanhamento dos materiais, o andamento das análises, os responsáveis e os prazos em uma única visão operacional.

Hipóteses prioritárias:
1. O problema de dispersão das informações é frequente e relevante para gestores e analistas.
2. Um painel de materiais e análises facilita a identificação de pendências e prazos.
3. A separação de permissões entre administrador e analista corresponde à forma como a equipe trabalha.
4. O registro de início e conclusão das análises gera dados úteis para compreender o tempo de execução.
5. Um laboratório aceitaria testar a solução e, se perceber valor, considerar pagar por ela.

O MVP não prova essas hipóteses apenas por estar publicado. Elas precisam ser avaliadas com entrevistas, observação de uso e um piloto com usuários reais.

## 5. Escopo do MVP

### Fluxos representados na implementação (ainda sujeitos à homologação)
- Interface web responsiva com navegação para desktop e celular.
- Tela de autenticação integrada ao Supabase Auth.
- Perfil de acesso carregado do cadastro de perfis.
- Painel administrativo com visão geral, materiais, estoque/fluxo, equipe e estatísticas.
- Formulário de material com classificação Ativo/Excipiente, criticidade, identificação por lote ou quantidade, localização, prazo, alerta e observações.
- Cadastro das análises necessárias associadas ao material.
- Estrutura de atribuição de análises a usuários e área de rotina do analista.
- Registro de status, ocorrências e observações das análises.
- Estrutura de registro de tempo entre início e conclusão.
- PWA com manifesto e service worker.

### O que foi deliberadamente deixado fora do MVP
- Registro e aprovação de resultados analíticos.
- Substituição de LIMS/LES, caderno de laboratório ou registros oficiais da qualidade.
- Integração com ERP, instrumentos analíticos ou sistemas corporativos.
- Pagamentos, marketplace e automações comerciais complexas.
- Relatórios regulatórios ou trilha de auditoria validada para ambiente GxP.

O primeiro teste de negócio deve validar organização e acompanhamento de fluxo. Recursos regulados e integrações devem ser avaliados em fases posteriores, com requisitos próprios de qualidade, segurança e validação.

## 6. O que pode ser manual no início

- Convite e configuração inicial da equipe pelo administrador.
- Demonstração e onboarding feitos diretamente com o laboratório.
- Coleta de feedback por conversa ou formulário externo.
- Acompanhamento do piloto e registro manual de problemas.
- Conversa comercial e definição de eventual preço fora da aplicação.

Isso reduz o escopo inicial e permite aprender com os primeiros usuários antes de automatizar processos que ainda não foram validados.

## 7. Mega prompt de construção (versão consolidada)

```text
Crie uma aplicação web responsiva chamada Rotina Lab para organizar a rotina
de laboratórios de Controle de Qualidade da indústria farmacêutica.

Público: gestores de laboratório e analistas de Controle de Qualidade.
A interface deve funcionar bem em computadores e celulares, priorizando
o uso em desktop. Use linguagem profissional, clara e familiar ao ambiente
laboratorial. Identidade visual: verde escuro, verde suave, fundo claro,
cartões limpos, tabelas legíveis e alertas discretos.

Perfis:
1. Administrador: gerencia materiais, equipe, atribuições, estoque,
   movimentações, prazos e visão geral.
2. Analista: visualiza apenas as análises atribuídas a ele e atualiza
   o status e as ocorrências das próprias tarefas.

Módulos:
- Visão geral com quantidade de materiais, análises abertas/concluídas,
  materiais em fluxo e alertas de prazo.
- Cadastro de materiais com nome, classe (Ativo ou Excipiente),
  criticidade (alta, média, baixa), especificidade, observações,
  identificação por lote ou quantidade, localização, prazo e antecedência
  do alerta.
- Lista de análises por material, com nomes livres e atribuição a analistas.
- Estoque e fluxo com quarentena, estoque, estoque do laboratório,
  no laboratório e em análise.
- Área do analista com status aguardando, atribuída, em andamento,
  parcialmente concluída ou concluída.
- Ocorrências: em investigação, com OS, com OT e outra pendência,
  sempre com observação livre.
- Registro de início e conclusão para calcular duração da análise.
- Estatísticas de tempo por análise e material, sem ranking simplista
  de produtividade.
- Autenticação e permissões seguras por perfil.

Regras:
- Os dados operacionais devem persistir no backend e continuar disponíveis
  após sair e entrar novamente ou usar outro dispositivo.
- Respeite autorização no servidor/banco, não apenas esconda botões na tela.
- O administrador pode gerenciar o conjunto do laboratório.
- O analista só pode consultar materiais relacionados às tarefas atribuídas
  e atualizar as próprias análises.
- Não armazenar senhas em tabelas próprias nem expor chaves secretas no frontend.
- Exibir mensagens claras de sucesso e erro; não indicar que salvou
  quando o banco não confirmou.
- Não incluir dados fictícios na conta real.
- Não registrar resultados analíticos nem substituir sistemas oficiais
  de qualidade.
- Projetar o MVP para validar a organização da rotina antes de ampliar
  para automações, integrações ou recursos regulatórios.
```

## 8. Correções e decisões durante o desenvolvimento

O projeto foi construído de forma incremental no repositório pessoal, com apoio do ChatGPT para estruturar a ideia, elaborar fluxos e revisar o código.

Correções e decisões registradas:
- Integração do login com Supabase Auth e carregamento do perfil.
- Conexão do painel com tabelas do Supabase e políticas de acesso (RLS).
- Ajustes no salvamento de materiais e análises para aguardar a confirmação do banco.
- Ajustes nos fluxos de movimentação, ocorrências e status das análises.
- Vínculo das tarefas ao identificador autenticado do analista, em vez de depender apenas do nome.
- Remoção de registros demonstrativos do estado inicial do aplicativo.
- Atualização da versão do cache do PWA após mudanças publicadas.
- Revisão da forma de convite de analistas, passando pelo Supabase Edge Function.

As alterações no código foram feitas diretamente no GitHub. Não foi utilizado Lovable Cloud: o backend escolhido para este projeto foi Supabase, e a interface foi mantida como aplicação web/PWA. Essa é uma adaptação técnica em relação ao caminho sugerido no enunciado da DIO.

## 9. Tecnologias

- HTML, CSS e JavaScript.
- Supabase Auth para autenticação.
- Supabase Database (PostgreSQL) para dados.
- Row Level Security (RLS) para políticas de acesso.
- Supabase Edge Function para convite e gestão de equipe.
- Progressive Web App (PWA), com Web App Manifest e Service Worker.
- GitHub para versionamento e hospedagem do site via GitHub Pages.

## 10. Publicação

- **Aplicação:** https://sunmilyoliveira.github.io/rotina-lab/
- **Repositório:** https://github.com/sunmilyoliveira/sunmilyoliveira.github.io
- **Código do aplicativo:** pasta `rotina-lab/`

O repositório acima também contém o portfólio da autora; o código específico do Rotina Lab está dentro da pasta indicada. Para uma entrega futura mais organizada, pode ser criado um repositório independente chamado `rotina-lab`.

## 11. Validação e estado atual

A aplicação tem uma versão publicada. A estrutura do banco, autenticação, tabelas e políticas RLS foram inspecionadas. Foram executadas simulações controladas de inserção em transações revertidas; as simulações de material, análise e movimentação foram aceitas, mas a inserção de evento foi bloqueada pela política RLS no teste administrativo. Os registros de teste foram revertidos.

Em 4 de dezembro de 2026, a última consulta ao banco confirmou:
- Materiais: 0
- Análises: 0
- Movimentações: 0
- Eventos: 0

A autora informou ter feito testes exploratórios da interface. Ainda não há evidência documentada de um piloto com cliente real, de uma conta de analista convidada e validada em todos os fluxos, nem de homologação operacional completa. O checklist final inclui conferir convite e aceite de analista, cadastro/edição após recarregar, atribuição, início/conclusão, ocorrências, movimentações, comportamento em dispositivos diferentes, atualização/offline e teste de autorização negativo.

**Atenção:** cadastro, edição, atribuição, movimentação, status, convite e gravação em conjunto ainda não foram homologados de ponta a ponta pela interface. Não usar dados reais, sigilosos ou rastreáveis de lotes e empresas até a conclusão desses testes. O MVP é uma ferramenta de organização de fluxo e não é um sistema validado para registros regulados de Controle de Qualidade.

## 12. Próximas etapas

1. Homologar o fluxo completo com uma conta administrativa e uma conta de analista.
2. Corrigir eventuais falhas encontradas e documentar evidências com dados fictícios.
3. Entrevistar gestores e analistas de laboratórios para validar a dor e a disposição a testar/pagar.
4. Estimar TAM, SAM e SOM usando fontes públicas verificáveis e critérios explícitos.
5. Ajustar proposta de valor, modelo de cobrança e roadmap com base no feedback.

---

Projeto autoral desenvolvido a partir da experiência profissional em Controle de Qualidade farmacêutico, como exercício de validação de produto digital e construção de MVP com apoio de IA.
