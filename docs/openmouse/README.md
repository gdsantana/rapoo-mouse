# Suporte ao Rapoo MT760 no OpenMouse: viabilidade

Estudo feito em 25 de dezembro de 2026 para preparar contribuições futuras ao [OpenMouse](https://github.com/OpenMouse-Project). Nesta etapa só há documentação: nenhum fork, commit ou PR foi feito nos projetos deles.

## Conclusão

**É viável.** O OpenMouse já fala o protocolo do MT760: o driver do Rapoo VT9 Pro usa o mesmo canal (`FF00/0E`, report `BA`, comandos `A4`, `A5` e `AA`). Só muda o mapa de registradores, que já conhecemos para DPI e polling.

São necessários dois PRs:

1. **`openmouse-bridge`**: uma correção pequena. Hoje a Bridge descarta o primeiro byte das respostas da Rapoo, e sem ele nenhuma leitura do MT760 funciona.
2. **`mouse-protocol`**: o driver do MT760.

O painel (`openmouse`) não precisa de mudança para DPI, polling e bateria.

Documentos desta pasta:

- [Modificações por repositório](modificacoes.md): o que mudar e por quê.
- [Plano dos PRs](plano-prs.md): fork, ordem, testes físicos pendentes e textos prontos.

## O que dá para entregar

| Recurso pedido | No primeiro PR? | Situação |
| --- | --- | --- |
| Bateria (%) | Sim | Lida no receptor e no cabo. O estado "carregando" não foi identificado e ficaria como desconhecido. |
| Sensibilidade (valor dos estágios de DPI) | Sim, pelo receptor | De 50 a 4000, em passos de 50. A escrita foi comprovada em um estágio inativo e persistiu sem energia. |
| Polling rate | Sim, pelo receptor | 500 e 1000 Hz foram gravados. Os códigos de 125 e 250 Hz vêm do driver oficial e não foram testados nesta unidade. |
| Trocar o estágio ativo ou a quantidade de estágios | Não | Os endereços são conhecidos (`0x648` e `0x646`), mas a escrita nunca foi testada. |
| Botões | Não | Lemos os registros em `0x600`, mas falta confirmar qual registro é de qual botão e testar uma escrita. |
| Macros na memória interna | Não | O driver oficial declara `supMacro` e `supMulMacro` como falsos para este mouse. Não há evidência de que ele tenha macros internas. |
| Escrita pelo cabo | Não | A leitura funciona; nenhuma escrita foi tentada. |
| Bluetooth | Não | Só a bateria foi lida, por um serviço padrão que o OpenMouse não usa neste caminho. |

A origem de cada dado está em [protocolo](../protocol.md), [compatibilidade](../compatibility.md) e [mapa de informações](../../research/software-analysis/mt760-mapa-informacoes.md).

## Por que a Bridge é necessária

O MT760 só entrega a configuração por `GET_REPORT(Input)`, operação que o WebHID não oferece. É a mesma barreira que encontramos no nosso site. O OpenMouse resolve isso com a OpenMouse Bridge, um programa local que expõe a operação como `receiveInputReport`.

Sem a Bridge, o navegador recebe apenas o report `BB`, enviado pelo próprio mouse, com DPI atual e bateria.

## Como a viabilidade foi verificada

Escrevi um protótipo descartável em clones locais dos três projetos. Ele não faz parte deste repositório.

| Verificação | Resultado |
| --- | --- |
| `npm run check` do `mouse-protocol` com o driver | 4509 testes, nenhuma falha |
| `cargo fmt`, `clippy` e testes da Bridge com a correção | Sem falhas |
| Painel OpenMouse compilado com o driver e uma Bridge simulada | Mostrou "Rapoo MT760", 59% de bateria, estágios 1000/1200/1350 e 1000 Hz |
| Alteração de polling e DPI pela interface | Os pacotes gerados são iguais aos que já gravaram no mouse físico |
| Mesmo painel, simulando a Bridge atual sem a correção | Nenhuma configuração é lida |

**O protótipo nunca rodou no mouse físico.** A simulação devolve bytes das nossas capturas, mas não prova o comportamento real de tempo, sono e reconexão. O teste físico é o principal item pendente antes de abrir os PRs.

No `npm run check` do painel, cinco testes sobre o cartão do Discord não terminaram. Eles falham igualmente sem o driver.

## Versões analisadas

| Repositório | Commit | Licença | Papel |
| --- | --- | --- | --- |
| [`mouse-protocol`](https://github.com/OpenMouse-Project/mouse-protocol) | `da38edb` | AGPL-3.0 | Codecs e drivers, publicados como `@openmouse/protocol` |
| [`openmouse-bridge`](https://github.com/OpenMouse-Project/openmouse-bridge) | `8e8479d` | MIT | Programa local em Rust |
| [`openmouse`](https://github.com/OpenMouse-Project/openmouse) | `2cae3a0` | AGPL-3.0 | Painel web, com `@openmouse/protocol` 0.92.0 |

Os números de linha e trechos citados nesta pasta valem para esses commits. O projeto muda rápido, então confira tudo de novo ao retomar.
