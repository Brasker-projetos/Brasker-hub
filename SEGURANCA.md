# Segurança do Hub de Soluções

O site é estático e público: **o que protege os dados são as regras do Firebase**, não o código da página.
Esconder o botão "Painel" no navegador não impede ninguém de gravar direto no banco pelo SDK.

## Regras do Realtime Database (`database.rules.json`)

| Caminho | Leitura | Gravação |
|---|---|---|
| `brasker/agents` (soluções) | qualquer colaborador logado | só `tecnologia@brasker.com.br` |
| `brasker/initialized` | qualquer colaborador logado | só o administrador |
| `brasker/requests` (solicitações) | qualquer colaborador logado | **criar** nova: qualquer logado · editar, mudar status, excluir: só o administrador |
| qualquer outro caminho | ninguém | ninguém |

### Como publicar as regras (obrigatório: elas não se aplicam sozinhas)
- **Pelo console:** console.firebase.google.com → projeto `hub-de-agentes-cdc06` → Realtime Database → aba **Regras** → cole o conteúdo de `database.rules.json` → **Publicar**.
- **Pela CLI:** `firebase deploy --only database --project hub-de-agentes-cdc06`

### Teste depois de publicar
1. Entre como `tecnologia@brasker.com.br`: cadastrar, editar e excluir solução deve funcionar.
2. Entre com outro colaborador: abrir o hub e enviar solicitação funciona; no console do navegador,
   `firebase.database().ref('brasker/agents').set({})` deve responder **PERMISSION_DENIED**.

## Autenticação (Firebase Console → Authentication)
- **Settings → User actions:** desmarque **Enable create (sign-up)**. Com a apiKey pública, qualquer pessoa
  poderia criar conta pela API e passar a "estar logada". Contas novas passam a ser criadas só pelo administrador
  (Authentication → Users → Add user).
- **Sign-in method:** manter apenas **E-mail/senha** (sem Anônimo, sem Google).
- **Settings → Password policy:** exigir no mínimo 12 caracteres.

## Chave de API
Google Cloud Console → APIs e serviços → Credenciais → a chave do projeto → **Restrições de aplicativo: Referenciadores HTTP**,
liberando só o domínio onde o hub está publicado.

## Nunca coloque senha, token ou chave secreta neste repositório
O repositório é público e o histórico do Git é permanente. Uma senha do painel já vazou aqui antes
e precisou ser removida do histórico (26/11/2026).
