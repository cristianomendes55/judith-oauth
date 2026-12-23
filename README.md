# judith-oauth

Identidade OAuth do app **Judith** para o login da ElevenLabs (Client ID Metadata Document, CIMD).

- `judith.json` é o documento. O `client_id` do app é o próprio endereço dele:
  https://cristianomendes55.github.io/judith-oauth/judith.json
- Não tem segredo nem código aqui. Mudar `redirect_uris` ou `scope` muda o que a ElevenLabs aceita do app.
  A ElevenLabs só aceita retorno https ou http em loopback (127.0.0.1); esquema próprio de app (`judith://`) é recusado.
