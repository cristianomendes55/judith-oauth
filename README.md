# judith-oauth

Identidade OAuth do app **Judith** para o login da ElevenLabs (Client ID Metadata Document, CIMD).

- `judith.json` é o documento. O `client_id` do app é o próprio endereço dele:
  https://cristianomendes55.github.io/judith-oauth/judith.json
- `retorno.html` é a volta do login (`redirect_uris`): repassa o que veio no endereço (code, state, iss ou error)
  para a Judith do celular pelo link `br.devmaster.judith://oauth?…` e tira o código da barra de endereço. Não guarda
  nem envia nada; o código sozinho não serve, porque a troca por token exige o verificador do PKCE, que fica no celular.
- Não tem segredo aqui. Mudar `redirect_uris` ou `scope` muda o que a ElevenLabs aceita do app.
  A ElevenLabs só aceita retorno https ou http em loopback (127.0.0.1); esquema próprio de app (`judith://`) é recusado.
  O loopback não serve no celular: o Android congela a Judith em segundo plano e ela não atende o 127.0.0.1.
