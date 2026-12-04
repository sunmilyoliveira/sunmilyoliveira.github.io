# Rotina Lab — protótipo

Protótipo web responsivo para organização operacional da rotina de laboratórios de Controle de Qualidade.

## Recursos demonstrativos
- Painel administrativo, materiais e alertas de prazo.
- Cadastro de materiais, classificação, criticidade, especificidade e observações livres.
- Identificação por lote ou quantidade agregada.
- Distribuição de análises, área demonstrativa do analista e atualização de status.
- Movimentação de materiais entre localizações físicas.
- Histórico local e estatísticas iniciais.
- Manifesto PWA e service worker para cache offline.

## Limitações
Esta é uma demonstração front-end. Os dados ficam no `localStorage` do navegador e não sincronizam entre pessoas ou dispositivos. A seleção de perfil é apenas demonstrativa; não há autenticação real nem controle de acesso seguro. Não inserir dados reais, confidenciais, de lotes ou de empresa.

Para produção, integrar backend com banco de dados, autenticação e autorização por função, armazenamento seguro de senhas, trilha de auditoria, backups, testes e avaliação regulatória aplicável. Não substitui LIMS/LES ou registros oficiais da qualidade.
