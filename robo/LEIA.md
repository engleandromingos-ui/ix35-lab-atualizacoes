# Lista de leilões do app Minha casa container

O app lê `leiloes.json` ao abrir. `robo/base.json` traz os lotes que já vêm dentro do app.

`leiloes.json`: `{f:"casa-leiloes", em:"AAAA-MM-DDThh:mm:00-03:00", txt:"resumo de até 600 letras", d:{id:{campos}}}`

- `d` é acumulado: guarda todo lote novo ainda aberto e toda correção de lote da base.
- Corrigir um lote da base: usar o mesmo id e só os campos que mudaram. Tirar da lista: `{"fora":true}`.
- Lote novo: id `rAAAAMMDD-1`. Obrigatórios: t, e, cidade, r, tipo, mod, p, u, visto.
- Não mandar `pos` nem `prec`: o app acha o ponto pelo endereço (`Rua Nome, 123, Bairro, Cidade`).
- Conferir com `node robo/confere.js`.

| campo | o que é |
|---|---|
| t | título curto, ex. "Casa em lote de 250 m² no Aquiles" |
| tipo | terreno, casa, madeira, apto |
| mod | judicial, extrajudicial, licitacao, venda-direta, venda-online |
| r | sol, leonor, colinas, bandeirantes, tokio, shangrila, columbia, versalhes, olimpico, outros-oeste, norte, sul, leste, centro, cambe, ibipora. Em qualquer outra cidade use `outra` e escreva o nome certo em `cidade` (Maringá, Arapongas, Apucarana, Rolândia, Sarandi). O app separa a lista pela `cidade` |
| p | menor lance que ainda vale (número) |
| p1, d1, p2, d2 | lance e data de cada praça (data `AAAA-MM-DDThh:mm`, hora de Brasília) |
| fim | última data |
| aval, m, c, f | avaliação, m² do lote, m² da casa, metros de frente |
| com | comissão do leiloeiro em % |
| lances, lanceAtual | quantidade e valor do lance atual |
| ocup | ocupado, desocupado, não informado |
| fin, fgts, caixa | aceita financiamento, aceita FGTS, é da Caixa (true, false ou null) |
| condMes | condomínio por mês |
| pag, parc, dividas, cond | pagamento, parcelamento, quem paga dívidas, condição especial |
| org, leiloeiro, proc | quem vende, leiloeiro, processo e matrícula |
| u, ed | página do lote e edital |
| bom, ver, onus | listas de frases curtas: pontos bons, o que conferir, ônus |
| v | opinião em uma ou duas frases |
| visto | dia da consulta |
