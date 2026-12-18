# NU8 e Bonsai: guia de migração para quem tem ZEC

![Bonsai florido com moedas de ZEC à vista, ao lado de um Ironwood com moedas guardadas nas raízes](imagens/01-capa.jpg)

*Zcash Brasil. Informações conferidas em 18 de dezembro de 2026.*

[Ler também no HackMD](https://hackmd.io/@DCbiopgUTtOLv3p3L45plQ/SJmGFbQZmx)

O NU8 foi ativado na rede principal da Zcash em 17 de dezembro de 2026, no bloco 3.685.000. Ele criou um novo tipo de endereço, o **Bonsai**, feito para resistir a computadores quânticos.

Os nomes da Zcash formam um jardim: **Sapling** é a muda, **Orchard** é o pomar, **Ironwood** é a árvore de madeira dura e **Bonsai** é a árvore no vaso, à vista de todos. Migrar é transplantar: você tira o seu ZEC de um solo antigo e o leva para outro mais preparado para o futuro.

**O essencial:**

- **A proteção não é automática.** O ZEC que já estava em um endereço antigo continua como antes até você movê-lo.
- **Não há prazo.** A migração é opcional e preventiva. Nenhum ataque quântico está em curso.
- **Bonsai é público.** Quem quer privacidade deve usar o Ironwood, o pool privado atual.
- **Atualize a carteira.** Versões sem suporte ao NU8 não conseguem mais enviar. Os fundos continuam seguros.

## Onde está plantado o seu ZEC?

![Seis plantas representam os lugares onde o ZEC pode estar e o que fazer em cada caso](imagens/02-onde-esta-seu-zec.jpg)

| Onde está | O que fazer |
|---|---|
| **Endereço transparente antigo** (`t1` ou `t3`) | Migrar para o Ironwood (privado) ou para um endereço Bonsai (público) |
| **Sapling** | Migrar para o Ironwood. Ainda dá para gastar, mas não para receber |
| **Orchard** | Migrar para o Ironwood |
| **Ironwood** | Nada por enquanto |
| **Hardware wallet** (Ledger, Trezor, Keystone) | Para usar Bonsai, esperar o anúncio do fabricante |
| **Corretora** | A migração cabe à corretora. Pergunte qual é o plano dela |

### Por que o endereço transparente é o caso principal

Cerca de 70,8% de todo o ZEC está em endereços transparentes. Quando você gasta a partir de um deles, a **chave pública** fica gravada na blockchain para sempre. No futuro, um computador quântico potente poderia usá-la para descobrir a chave privada e gastar o que ainda estiver ali.

## Dois solos: Bonsai ou Ironwood?

![No Bonsai, as moedas ficam penduradas à vista; no Ironwood, ficam guardadas entre as raízes](imagens/03-bonsai-ou-ironwood.jpg)

| | Bonsai | Ironwood |
|---|---|---|
| **Privacidade** | Nenhuma: valores e endereços são públicos | Saldo e transações blindados |
| **Contra computador quântico** | **Resistente:** gastar exige uma assinatura que ele não deve conseguir forjar | **Recuperável:** há um caminho previsto para resgatar os fundos, mas o pool ainda não é resistente |
| **Ponto de atenção** | Auditoria externa ainda não publicada | O protocolo de resgate está esboçado, não finalizado |
| **Indicado para** | Quem precisa de um saldo público | Quem quer privacidade |

> **Não envie Sapling ou Orchard para Bonsai.** Você tiraria o saldo de um pool privado e o tornaria público.

## O transplante em cinco passos

![Cinco passos: preparar o solo, guardar a semente, escolher o lugar, plantar um broto e levar a árvore](imagens/04-passo-a-passo.jpg)

1. **Prepare o solo.** Atualize a carteira para uma versão compatível com o NU8, sempre pelo site ou pela loja oficial.
2. **Guarde a semente.** Confira o backup da sua frase de recuperação antes de mover qualquer valor.
3. **Escolha o lugar:**
   - **Ironwood:** use a opção de migrar ou blindar o saldo. Na ZODL (antiga Zashi), ela se chama "Move to Ironwood" e existe desde a versão 3.9.0.
   - **Bonsai:** gere o endereço na carteira. Ele aparece como um endereço unificado que começa com `tu1`.
4. **Plante um broto.** Envie um valor pequeno e confira se ele chegou ao saldo certo.
5. **Leve a árvore.** Mova o restante e confirme que o saldo antigo zerou.

> **Cuidado com golpes.** Ninguém precisa da sua frase de recuperação para "migrar" o seu ZEC. Quem pedir está tentando roubar você.

## Quais carteiras já funcionam com Bonsai

| Carteira | Compatível com o NU8 | Cria endereço Bonsai | Gasta de Bonsai |
|---|---|---|---|
| **Zallet** (linha de comando) | Sim, beta.5 | Sim | Sim |
| **Zkool** | Sim | Sim¹ | Sim¹ |
| **Zucchini** | Sim, 0.5.9 | Sim | Provável |
| **Zingo!** | Parcial, 3.1.1 | Não, só envia para Bonsai | Não |
| **ZODL** | Em andamento² | Em breve | Em breve |
| **Nozy** | Sim, beta | Não confirmado | Não confirmado |
| **Ledger, Trezor, Keystone** | Sem suporte a Bonsai | Não | Não |

¹ Confirmado por hanh em resposta ao guia original, em 18 de dezembro.

² Antes da ativação, as atualizações de iOS da ZODL e da Zingo! ainda aguardavam aprovação da App Store.

Essa tabela muda rápido. Confira o canal oficial da sua carteira antes de migrar.

## Quanto custa

A assinatura Bonsai ocupa 7.812 bytes, contra cerca de 72 da antiga. Por isso, gastar a partir de Bonsai custa mais, mas ainda são centavos.

| Transação | Taxa em zatoshis | Em ZEC | Em dólar³ |
|---|---|---|---|
| Gasto transparente comum | 2.000 | 0,00002 | US$ 0,013 |
| Gasto a partir de Bonsai | 10.000 | 0,0001 | US$ 0,065 |
| De Bonsai para o Ironwood | 12.000 | 0,00012 | US$ 0,078 |

³ Com o ZEC a US$ 650. Valores para uma transação simples, com uma entrada.

## O que o Bonsai não resolve

- **Transações privadas ainda não são resistentes.** Ironwood, Orchard e Sapling usam curvas elípticas. A previsão para um pool privado pós-quântico varia: a Zcash Labs fala em janeiro de 2027, e o projeto Epoch, da Shielded Labs, no fim de 2027.
- **A segurança ainda está em revisão.** As especificações do NU8 seguem como rascunho, e a auditoria externa do Bonsai estava em andamento na ativação.
- **Os pagamentos ficam ligados entre si.** Por enquanto, a regra inicial é um único endereço Bonsai por conta, para receber e para o troco. Qualquer pessoa pode ver que tudo pertence ao mesmo dono.

## Glossário

- **Endereço transparente:** endereço público, em que todos veem saldo e movimentações.
- **Pool privado (shielded):** área da rede em que valores e participantes ficam ocultos. Sapling, Orchard e Ironwood são pools privados.
- **Resistente a quântico:** um computador quântico não deve conseguir quebrar.
- **Recuperável:** se a criptografia atual for quebrada, os fundos foram preparados para um resgate futuro.
- **Zatoshi:** a menor unidade do ZEC. 1 ZEC = 100.000.000 zatoshis.

## Fontes

Este texto parte do guia [NU8 and Bonsai: a ZEC holder's migration guide](https://forum.zcashcommunity.com/t/nu8-and-bonsai-a-zec-holders-migration-guide/60273), publicado por ola_olu no fórum da comunidade Zcash.

Os dados de Orchard, taxas, auditoria e prazos foram conferidos ou complementados com:

- [ZIP 273](https://zips.z.cash/zip-0273): endereços transparentes pós-quânticos
- [ZIP 274](https://zips.z.cash/zip-0274): assinatura Bonsai
- [ZIP 280](https://zips.z.cash/zip-0280): ativação do NU8
- [ZIP 317](https://zips.z.cash/zip-0317): taxas
- [ZIP 333](https://zips.z.cash/zip-0333): chaves e endereços nas carteiras
- [ZIP 2005](https://zips.z.cash/zip-2005): recuperação quântica do Ironwood
- [Bankless](https://www.bankless.com/read/news/zcash-ships-its-first-quantum-defenses-on-mainnet-with-nu8): cobertura da ativação

*Conteúdo educativo. Não é recomendação de investimento.*
