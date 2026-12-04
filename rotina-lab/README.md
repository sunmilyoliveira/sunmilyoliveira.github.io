# Rotina Lab

Aplicação web responsiva para organizar a rotina operacional de laboratórios de Controle de Qualidade.

## Estado atual

- Conta administrativa criada e validada no Supabase Auth.
- Tela de login/logout integrada ao Supabase Auth.
- Perfil e permissões carregados da tabela `profiles`.
- Painel carrega materiais, análises, movimentações e eventos diretamente do Supabase, respeitando as políticas RLS.
- Cadastro e edição de materiais e análises pelo perfil administrador.
- Atualização de status e ocorrências de análises pelo analista atribuído.
- Movimentações físicas registradas em `material_movements`.
- Convites de analistas por e-mail por meio da Edge Function `rotina-lab-team`, protegida por JWT e verificação de perfil administrador.
- PWA com manifesto e service worker; cache versionado após a integração.

## Banco e segurança

O projeto Supabase **Rotina Lab** está ativo na região de São Paulo. O banco contém `profiles`, `material_templates`, `materials`, `analyses`, `material_movements` e `activity_events`, todas com RLS habilitado.

Migrações aplicadas:
- `secure_auth_bootstrap_and_anon_access`
- `tighten_rpc_and_analyst_visibility`
- `move_admin_check_out_of_exposed_schema`

A chave publishable é utilizada no navegador. A chave de serviço permanece exclusivamente no ambiente da Edge Function; nunca deve ser adicionada ao frontend ou ao GitHub.

## Validação ainda necessária

A integração foi implementada no código, mas ainda precisa ser exercitada no navegador com a conta administrativa e, depois, com uma conta de analista. Também falta validar envio/aceite de convite, permissões reais em cada fluxo, recuperação de senha, sincronização em dispositivos diferentes e publicação/atualização do PWA.

A última verificação do Supabase identificou um aviso: a proteção contra senhas comprometidas está desativada. Recomenda-se ativá-la nas configurações de Authentication.

## Limitações

Não utilizar dados reais, confidenciais, de lotes ou de empresa até concluir os testes de autorização e validação operacional. O aplicativo não substitui LIMS/LES nem registros oficiais da qualidade.
