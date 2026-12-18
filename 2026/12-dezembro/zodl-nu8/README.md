# NU8 na Zodl: onde guardar o seu ZEC na transição pós-quântica

![Capa do guia da Zodl: celular com a versão 3.23 do aplicativo, entre bonsais desenhados em pontilhismo](imagens/01-capa.jpg)

*Zcash Brasil. Informações conferidas em 18 de dezembro de 2026.*

[Ler também no HackMD](https://hackmd.io/UfVRva4NR8-1suiKr5VjKw)

O NU8 chegou à rede da Zcash nesta semana e trouxe um novo tipo de endereço: o **transparente pós-quântico (PQ)**, protegido pela assinatura **Bonsai**. Com a versão 3.23 da Zodl, já dá para mover o seu ZEC para um deles dentro do próprio aplicativo.

Mas nem todo mundo precisa mover. A escolha depende de onde o seu ZEC está hoje e do que você quer proteger primeiro: a privacidade ou os fundos contra um futuro computador quântico.

**O essencial:**

- **Está em um endereço transparente antigo?** A Zodl recomenda mover para um endereço PQ.
- **Está em Sapling ou Orchard?** A recomendação é sair desses pools antigos.
- **Está no Ironwood?** Pode ficar onde está. Mover é opcional.
- **Endereço PQ é público.** Ele protege os fundos, não a sua privacidade.

![Duas telas da Zodl: o aviso dos novos endereços pós-quânticos na tela inicial e a apresentação do recurso](imagens/02-enderecos-pq-no-app.jpg)

## Primeiro, descubra onde está o seu ZEC

Na tela inicial da Zodl, **toque no seu saldo**. O aplicativo mostra quanto você tem em cada lugar: Ironwood, Orchard, Sapling, transparente e transparente PQ.

![Tela da Zodl com o saldo total dividido entre Ironwood, Orchard, Sapling, transparente e transparente PQ](imagens/03-saldo-por-pool.jpg)

| Onde está | O que fazer | O que muda na privacidade |
|---|---|---|
| **Transparente antigo** | Mover para um endereço PQ | Nada: já era público |
| **Sapling** | Mover para um endereço PQ ou esperar a ferramenta que leva direto ao Ironwood, em desenvolvimento | No endereço PQ, o valor fica público |
| **Orchard** | Migrar para o Ironwood ou mover para um endereço PQ | No Ironwood, continua blindado. No endereço PQ, fica público |
| **Ironwood** | Ficar ou mover uma parte, ou tudo, para um endereço PQ | Só muda se você mover |

### Por que sair de Sapling e Orchard

Os dois pools estão se fechando aos poucos. O Orchard já não recebia novos depósitos, e o NU8 trouxe restrições parecidas para o Sapling. Sacar continua possível, mas eles terão cada vez menos utilidade na rede.

Quem está no Orchard e quer manter a privacidade já tem caminho: a migração para o Ironwood dentro da Zodl, feita para expor o mínimo possível. Quem está no Sapling e quer continuar blindado pode aguardar. A Zodl vai avisar quando a ferramenta estiver pronta.

## Ironwood ou endereço PQ?

Ainda não existe na Zcash uma opção que seja privada e totalmente pós-quântica ao mesmo tempo. Até lá, cada caminho protege melhor uma coisa.

![Comparação da Zodl: Ironwood tem saldos e transações blindados, mas ainda não é pós-quântico; Bonsai tem saldo e atividade públicos, com segurança pós-quântica para os fundos](imagens/05-ironwood-ou-bonsai.jpg)

| | Ironwood | Endereço PQ (Bonsai) |
|---|---|---|
| **Prioridade** | Privacidade financeira | Segurança dos fundos contra ataque quântico |
| **Saldo e transações** | Blindados | Públicos |
| **Uso no dia a dia** | Pagamentos privados normalmente | Melhor deixar parado |
| **O que você aceita** | O risco de uma criptografia ainda não totalmente pós-quântica | Valores, saldo e movimentações à vista de todos |

### O que o Ironwood já protege, e o que ainda não

- **Os fundos foram pensados para serem recuperáveis.** O Ironwood foi desenhado para permitir um resgate pós-quântico no futuro, sem que você precise tirar o ZEC do pool.
- **A privacidade depende de quem conhece o seu endereço.** Se um atacante quântico tiver acesso a um endereço blindado que você já compartilhou, poderá identificar os pagamentos recebidos na conta toda, não só naquele endereço. Ele não veria para onde você gastou depois, nem o que entrou apenas por endereços internos não expostos, como os de troco.
- **"Compartilhado" não significa só "publicado".** Um endereço enviado a uma corretora, a um amigo ou por mensagem também pode vazar um dia. Quem nunca passou um endereço blindado da conta mantém um grau de proteção contra esse ataque.
- **Ainda há um risco em aberto.** Até receber a chamada *solidez pós-quântica*, o Ironwood continua vulnerável a possíveis ataques quânticos contra a integridade monetária do pool, ou seja, contra a garantia de que ninguém cria ZEC falso ali dentro.

## Como mover para um endereço PQ na Zodl

![Três telas da Zodl: seleção de fundos transparentes, seleção de fundos blindados com aviso de que ficarão públicos e escolha do valor por pool](imagens/04-escolher-fundos.jpg)

*Telas traduzidas pela Zcash Brasil. No aplicativo, os botões podem aparecer em inglês, como nos nomes abaixo.*

1. **Atualize a Zodl** para a versão 3.23 ou mais nova e espere a sincronização terminar.
2. **Abra o recurso:** toque em **⋯**, no canto superior direito, e depois em **Post Quantum**.
3. **Escolha os fundos.** O saldo transparente vem marcado e é movido por inteiro. O blindado vem desmarcado.
4. **Se marcar o blindado, confira os valores.** Essa opção seleciona todos os pools, inclusive o Ironwood. Toque em **Edit Amount** (editar valor) para ajustar cada um.
5. **Revise** a taxa e o valor final, confirme que entendeu o aviso de visibilidade pública e toque em **Move** (mover).

> **Está no Orchard e quer privacidade?** Na aba Orchard, toque em **Move to Ironwood** (mover para o Ironwood) em vez de seguir para o endereço PQ.

## Se for usar um endereço PQ, reduza a exposição

Para quem vai tirar ZEC de um pool blindado, pense no endereço PQ como um **cofre temporário com paredes de vidro**: seguro, mas à vista.

- **Não movimente.** Evite pagamentos e envios a corretoras até poder voltar a um pool blindado com proteção pós-quântica.
- **Mova de uma vez só.** Dividir em várias transações para o mesmo endereço não esconde o saldo.
- **Não compartilhe nem reutilize o endereço.** Mensagens, e-mails e prints podem ligar o endereço à sua identidade. Depois de blindar de novo, aposente-o.
- **Cuide da sua rede.** Mantenha o Tor ligado nas configurações da Zodl quando ele estiver funcionando bem, porque o seu IP também pode ser associado às transações.

> **O que fica público não volta a ser privado.** Blindar o ZEC de novo protege as próximas transações, mas os valores, os saldos antigos e a atividade do endereço PQ continuam gravados na blockchain.

## Antes de confirmar

- **Taxa maior.** As assinaturas pós-quânticas ocupam mais espaço na blockchain. Segundo o suporte da Zodl, enviar de um endereço PQ custa cerca de 0,0001 a 0,0002 ZEC.
- **Nem todos aceitam.** Muitas corretoras e carteiras ainda não enviam para endereços PQ. Confirme antes de usar.
- **Hardware wallet ainda não.** Na Zodl, o recurso não está disponível para contas Keystone, Ledger ou somente leitura. Consulte o fabricante sobre os próximos passos.
- **Votação.** Só fundos blindados contam no poder de voto. Mover para um endereço PQ reduz o seu.

## O que vem depois

O objetivo é que ninguém precise escolher entre privacidade e segurança. A prioridade do ecossistema agora é levar a solidez pós-quântica ao Ironwood. O trabalho pela privacidade pós-quântica também está em andamento.

Até lá, mantenha a Zodl atualizada. Se ficou em dúvida sobre o que o NU8 mudou, comece pelo nosso [guia do NU8 e Bonsai](https://hackmd.io/@DCbiopgUTtOLv3p3L45plQ/SJmGFbQZmx).

## Glossário

- **Endereço transparente:** endereço público, em que todos veem saldo e movimentações.
- **Pool blindado (shielded):** área da rede em que valores e participantes ficam ocultos. Sapling, Orchard e Ironwood são pools blindados.
- **Bonsai:** a assinatura que protege os endereços transparentes pós-quânticos.
- **Solidez (soundness):** a garantia de que ninguém consegue provar algo falso, como criar ZEC do nada.
- **Endereço de troco:** endereço interno que a carteira usa para devolver a você o que sobrou de um envio.

## Fontes

Este texto é uma adaptação da Zcash Brasil do artigo [Navigating NU8 with Zodl](https://x.com/zodl_app/status/2134026851714511201), publicado pela Zodl em 18 de dezembro de 2026. As imagens são da Zodl, com textos traduzidos e selo da Zcash Brasil.

Complementos:

- [Como mover fundos para um endereço PQ](https://support.zodl.com/article/72-moving-funds-to-a-post-quantum-pq-transparent): passo a passo, taxas e limitações (em inglês)
- [Como migrar para o Ironwood](https://support.zodl.com/article/42-moving-your-funds-to-ironwood): guia da Zodl (em inglês)
- [Checklist de segurança para autocustódia](https://x.com/zodl_app/status/2130366636834078814): publicação da Zodl (em inglês)

*Conteúdo educativo. Não é recomendação de investimento.*

> **Nota:** este artigo é baseado no original da Zodl, "Navigating NU8 with Zodl". Leia em inglês: https://x.com/zodl_app/status/2134026851714511201
