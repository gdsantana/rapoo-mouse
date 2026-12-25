# Plano dos PRs para o OpenMouse

Roteiro para aplicar depois as [modificações](modificacoes.md). Nada aqui foi executado nos repositórios do OpenMouse.

## Ordem

1. Abrir uma discussão de suporte ao dispositivo no `openmouse` e perguntar se alguém já trabalha no MT760. O guia deles pede esse contato antes de um dispositivo novo. Não consegui pesquisar os PRs e issues existentes; confira isso primeiro.
2. Criar os forks e aplicar as mudanças.
3. Testar no mouse físico.
4. Abrir o PR da Bridge.
5. Abrir o PR do `mouse-protocol`, com link para o da Bridge.

Os dois PRs podem ser revisados em paralelo. Se o driver sair antes da Bridge corrigida, o MT760 aparece, mas com o aviso de que as configurações não foram lidas.

## Preparar os forks

Crie os forks de [`mouse-protocol`](https://github.com/OpenMouse-Project/mouse-protocol/fork) e [`openmouse-bridge`](https://github.com/OpenMouse-Project/openmouse-bridge/fork) na sua conta. O `openmouse` só precisa ser clonado, para testar.

```sh
git clone git@github.com:gdsantana/mouse-protocol.git
git clone git@github.com:gdsantana/openmouse-bridge.git
git clone https://github.com/OpenMouse-Project/openmouse.git

git -C mouse-protocol switch -c feat/rapoo-mt760
git -C openmouse-bridge switch -c fix/rapoo-input-report-status
```

Para o Claude Code trabalhar nos forks, o [app do Claude no GitHub](https://github.com/apps/claude/installations/select_target) precisa ter acesso a eles.

## Verificações automáticas

```sh
# mouse-protocol
cd mouse-protocol
npm ci && npm run check && git diff --check

# painel com o pacote local
cd ../openmouse && npm ci
npm install --no-save --package-lock=false ../mouse-protocol
npm run check && npm run size

# Bridge
cd ../openmouse-bridge
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
```

O pacote instalado como link faz falhar um teste do painel (`picomatch-security`, módulo `fdir` ausente). Isso não ocorreu ao copiar o `dist/` para dentro de `node_modules/@openmouse/protocol`.

## Teste no mouse físico

Precisa da Bridge compilada com a correção e do painel rodando localmente com o driver. Anote os valores originais antes de começar.

**Receptor**

- [ ] O MT760 aparece com bateria, DPI, estágios e polling corretos.
- [ ] O botão físico de DPI muda o estágio exibido.
- [ ] Alterar um estágio inativo e conferir após desligar o mouse e retirar o receptor.
- [ ] Alterar o estágio ativo e perceber a mudança no cursor.
- [ ] Alternar entre 125, 250, 500 e 1000 Hz, medindo a frequência real se possível.
- [ ] Com o mouse dormindo, o painel avisa e se recupera ao mover o mouse.
- [ ] Desconectar e reconectar o receptor.
- [ ] Restaurar os valores originais.

**Cabo**

- [ ] Bateria, DPI e polling são lidos. O polling pelo cabo nunca foi lido antes.
- [ ] Os controles ficam só para leitura.

**Sem a Bridge**

- [ ] O painel mostra DPI e bateria ao apertar o botão de DPI, com o aviso sobre a Bridge.

**Outros sistemas**

- [ ] Windows, se houver acesso a um. Todas as nossas capturas são do Linux.

Registre o navegador, o sistema e, se possível, a versão de firmware, que o guia deles pede e ainda não sabemos.

## Regras de contribuição deles

- Título no formato Conventional Commits. Ele define a versão publicada: `feat:` gera versão menor e `fix:` gera correção.
- Não alterar números de versão nem enviar `dist/`.
- Não incluir binários do fabricante, números de série ou dados pessoais. Nas nossas capturas, remover `HID_UNIQ`.
- Informar modelo, PIDs, firmware, conexões, o que foi testado no hardware, evidências e pontos desconhecidos.
- Um PR por assunto. O primeiro CI de quem contribui pela primeira vez depende de aprovação de um mantenedor.

## Licenças

Este repositório usa PolyForm Noncommercial, enquanto o `mouse-protocol` usa AGPL-3.0 e a Bridge, MIT. Como autor, você pode contribuir seu próprio trabalho sob a licença deles, e isso não muda a licença daqui.

O driver proposto usa apenas fatos do protocolo. Se algum código externo for aproveitado: o OpenRapoo tem licença MIT e exige manter o aviso; no RapooHUBPlus não encontramos licença, então nada dele deve ser copiado.

## Textos dos PRs

Rascunhos em inglês. **Preencha os campos entre colchetes com os resultados do teste físico.** Não envie antes disso.

### `openmouse-bridge`

Título: `fix(hid): keep the status byte of Rapoo input reports`

```markdown
Rapoo mice answer GET_REPORT(Input) without the report id, so their first byte
is the status of the last command. Bridge always drops that byte, and the
driver never sees a valid answer.

A Rapoo MT760 (24ae:1870) on Linux hidraw returns:

- busy: `02`
- write accepted: `01`
- battery at 59%: `01 01 3b`

This keeps the first byte for vendor 24ae unless it is the requested report id.
Other vendors and feature reports are unchanged.

The VT9 Pro capture in mouse-protocol also starts with the status, so it is
probably affected too. I do not have one to check.

Tested: [cargo fmt, clippy and test results]. On hardware: [system, connection
and result].
```

### `mouse-protocol`

Título: `feat(rapoo): add MT760 support`

```markdown
Adds the Rapoo MT760. It uses the VT9 Pro's 0xBA channel with a different
register map.

| Connection | ID | Support |
| --- | --- | --- |
| 2.4 GHz receiver | 24ae:1870 | Battery, DPI stages, polling rate; DPI and polling can be changed |
| Cable | 24ae:4500 | Same values, read-only |

Settings need OpenMouse Bridge with [link to the Bridge PR]. Without Bridge,
the driver sends nothing and shows the DPI and battery the mouse reports.

**Tested on hardware:** [system, browser, firmware and results]

**Evidence:** raw reads and writes from one MT760 on Linux, in
`captures/rapoo-mt760/`, and static analysis of the vendor driver. Details are
in `docs/rapoo-mt760.md`. Research log: https://github.com/gdsantana/rapoo-mouse

**Not included, because it was never verified:**

- writes over the cable
- changing the active stage or the number of stages
- button mapping
- charge state and firmware version
- Bluetooth (24ae:3412)

The vendor driver declares no macro support for this mouse.

**Checks:** [npm run check here and in OpenMouse with the local package]
```

## Pronto para abrir quando

- [ ] Nenhum trabalho equivalente em andamento no OpenMouse.
- [ ] Mudanças refeitas sobre o `main` atual dos dois projetos.
- [ ] Verificações automáticas aprovadas.
- [ ] Teste no receptor concluído e valores originais restaurados.
- [ ] Teste de leitura no cabo concluído, ou o cabo retirado do PR.
- [ ] Textos preenchidos somente com resultados observados.
