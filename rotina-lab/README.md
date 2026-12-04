# Rotina Lab — protótipo

Aplicação web responsiva para organizar a rotina operacional de laboratórios de Controle de Qualidade.

## Recursos demonstrativos atuais
- Painel administrativo, materiais e alertas de prazo.
- Cadastro de materiais, classificação, criticidade, especificidade e observações livres.
- Identificação por lote ou quantidade agregada.
- Distribuição de análises, área demonstrativa do analista e atualização de status.
- Movimentação de materiais entre localizações físicas.
- Histórico local e estatísticas iniciais.
- Manifesto PWA e service worker para cache offline.

## Infraestrutura Supabase preparada
O projeto Supabase **Rotina Lab** está ativo na região de São Paulo. O banco contém as tabelas `profiles`, `material_templates`, `materials`, `analyses`, `material_movements` e `activity_events`, todas com RLS habilitado.

Migrações aplicadas:
- `secure_auth_bootstrap_and_anon_access`: remove privilégios de tabela do papel anônimo e cria perfil automaticamente após cadastro no Auth. O e-mail administrador inicial definido pela proprietária recebe o papel `admin`; novos usuários recebem `analyst`.
- `tighten_rpc_and_analyst_visibility`: restringe leitura de materiais e movimentações aos administradores e analistas atribuídos.
- `move_admin_check_out_of_exposed_schema`: move a verificação privilegiada de administrador para schema privado.

A verificação de segurança do Supabase não reportou alertas pendentes no momento da última conferência.

## O que ainda falta
- Criar a primeira conta em Supabase Authentication para o e-mail administrador.
- Implementar a autenticação real no frontend.
- Substituir o armazenamento local por operações no banco, mantendo o escopo de acesso de cada perfil.
- Testar fluxos de administrador e analista, persistência, recuperação de senha e PWA.
- Validar hospedagem e publicação final.

## Limitações e segurança
O frontend atual ainda é um protótipo demonstrativo: os dados ficam no `localStorage`, a seleção de perfil é apenas ilustrativa e o aplicativo ainda não consome as tabelas do Supabase. **Não inserir dados reais, confidenciais, de lotes ou de empresa.**

A chave publishable/anon pode ser usada no navegador; nunca colocar chaves `service_role`, secret keys, senhas ou tokens privados no repositório. O sistema só deve ser considerado operacional após autenticação, integração de dados, testes de autorização, auditoria e backups. Não substitui LIMS/LES nem registros oficiais da qualidade.
