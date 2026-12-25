# Modificações necessárias no OpenMouse

Detalhamento técnico do [estudo de viabilidade](README.md). Os nomes de arquivos e símbolos novos são os usados no protótipo e podem mudar na revisão.

## 1. `openmouse-bridge`: preservar o byte de status

### Problema

Em `src/hid.rs`, `receive_input_report` termina em `report_payload(&data, size)`, que sempre descarta o primeiro byte por supor que ele é o report ID. As respostas da Rapoo não trazem o report ID: o primeiro byte já é o status.

| Resposta | Bytes do mouse | O que a Bridge atual entrega |
| --- | --- | --- |
| Ocupado | `02` | vazio |
| Escrita aceita | `01` | vazio |
| Bateria 59% | `01 01 3b` | `01 3b` |

O VT9 Pro deve ter o mesmo problema, porque a captura publicada no `mouse-protocol` também começa pelo status. Isso é uma inferência a partir do código; não temos esse mouse para confirmar.

### Mudança

Um arquivo, `src/hid.rs`. A regra fica restrita à Rapoo e a `GET_REPORT(Input)`:

```rust
const RAPOO_VENDOR_ID: u16 = 0x24AE;

/// The data of a GET_REPORT(Input) answer. Rapoo mice leave the report id out,
/// so their first byte is already data (the status of the last command).
fn input_report_payload(vendor_id: u16, report_id: u8, data: &[u8], size: usize) -> Vec<u8> {
    if vendor_id == RAPOO_VENDOR_ID && data.first() != Some(&report_id) {
        return data[..size.min(data.len())].to_vec();
    }
    report_payload(data, size)
}
```

`receive_input_report` passa a chamar essa função com `open.vendor_id` e `report_id`. `report_payload` continua igual, porque também atende os feature reports e o driver da Lamzu.

O teste deve cobrir as três respostas da tabela, uma resposta que traga o report ID, outro fabricante sem mudança e um tamanho maior que o buffer.

## 2. `mouse-protocol`: driver do MT760

### Arquivos

| Arquivo | Mudança |
| --- | --- |
| `src/rapoo/mt760.ts` | Novo. Codec puro: endereços, decodificação e montagem dos blocos. |
| `src/rapoo/mt760.test.ts` | Novo. Testes com os bytes capturados. |
| `src/drivers/rapoo/mt760-hid.ts` | Novo. Classe `RapooMt760HidClient`. |
| `src/drivers/rapoo/mt760-hid.test.ts` | Novo. Testes com um dispositivo simulado. |
| `src/rapoo/index.ts` | Exportar `./mt760.js`. |
| `src/drivers/registry.ts` | Importar a classe, incluí-la em `SupportedClient` e em `DEVICE_DRIVERS`. |
| `src/drivers/vendors.ts` | Incluir os dois PIDs em `RAPOO_HID_FILTERS`. |
| `README.md` | Citar o MT760 na linha da Rapoo. |
| `docs/rapoo-mt760.md` | Novo, em inglês. Protocolo, evidências e limites. |
| `captures/rapoo-mt760/` | Novo. Leituras sanitizadas em JSON. |

### O que reaproveitar do VT9 Pro

`src/rapoo/index.ts` já exporta `encodeRapooRead`, `encodeRapooWrite`, `encodeRapooBatteryQuery`, o byte de conexão (`A5` no receptor, `FF` no cabo) e os IDs dos reports. Os pacotes gerados por essas funções são iguais aos nossos.

É preciso uma classe separada, e não mais um PID no driver do VT9 Pro, porque os registradores, a unidade de DPI e o tamanho das respostas são diferentes.

### Identificação

| Conexão | VID:PID | Byte de conexão | Acesso |
| --- | --- | --- | --- |
| Receptor 2,4 GHz | `24ae:1870` | `A5` | Leitura e escrita |
| Cabo | `24ae:4500` | `FF` | Só leitura |

O driver também deve exigir a coleção `FF00/0E`.

### Registradores

| Endereço | Conteúdo | Uso no driver |
| --- | --- | --- |
| `0x630` | Código de polling no cabo | Ler e preservar |
| `0x631` | Código de polling no receptor: `08`, `04`, `02`, `01` para 125, 250, 500 e 1000 Hz | Ler e gravar |
| `0x632`–`0x633` | Desconhecido (`FF FF`) | Preservar |
| `0x638`–`0x645` | Sete valores de DPI, 16 bits little-endian, em unidades de 50 | Ler e gravar |
| `0x646` | Quantidade de estágios menos um | Ler e preservar |
| `0x647` | Zero | Preservar |
| `0x648` | Estágio ativo, a partir de zero | Só ler |

As escritas repetem os formatos já testados: 4 bytes em `0x630` e 16 bytes em `0x638`. A segunda termina em `0x647`, então nunca toca o estágio ativo.

### Cuidados de comunicação

- **Respostas curtas.** O Linux devolve o tamanho real, até um único byte. O driver do VT9 Pro espera mais, e esse é outro motivo para não reutilizá-lo.
- **Respostas atrasadas.** A resposta não informa a qual endereço pertence, e já recebemos a resposta de uma consulta em outra. Ler 24 bytes em `0x630` e 24 em `0x638` cria 16 bytes em comum; se não baterem, a leitura é descartada e repetida.
- **Tempo.** Um "OK" imediato pode ser da consulta anterior. O protótipo só o aceita depois de um "ocupado" ou de 450 ms, a espera das nossas capturas.
- **Restos da bateria.** Um bloco pode repetir a última resposta de bateria nos bytes 1 e 2 (`01 01 58 00 …`). Por isso uma resposta de bateria só vale se não houver dados depois do percentual.
- **Escrita.** Enviar uma única vez, sem repetição automática, e considerar aplicada só quando a releitura conferir os dois blocos.

### Métodos e dados que o painel usa

O painel mostra cada controle conforme os métodos que o driver tem.

| Método ou campo | Efeito no painel |
| --- | --- |
| `readStatus` | Nome, conexão, bateria, DPI e polling |
| `setDpiStageValue`, `setDpi` | Edição dos estágios de DPI |
| `setPollingRate`, `getPollingRateOptions` | Seletor de polling |
| `dpiStoredStages` | Mostra os valores guardados nos estágios desativados |
| `dpiStageEditor.countEditable: false` | Impede mudar a quantidade de estágios |
| `statusNote` | Avisos de Bridge ausente, mouse dormindo e cabo só leitura |

Não implementar `setActiveDpiStage`, `setDpiStageCount` nem métodos de botões enquanto não houver teste físico.

Sem a Bridge, o driver não deve enviar nada: apenas escuta o report `BB` e mostra DPI e bateria.

## 3. `openmouse`: nenhuma mudança obrigatória

O painel descobre o driver pelo registro do pacote. Um workflow de hora em hora procura novas versões de `@openmouse/protocol`.

Três pontos para acompanhar:

- **Lista de dispositivos.** `supported-devices-data.ts` é gerado a partir do repositório do site deles. Não editar à mão. A lista já tem "MT760 Pro" como pendente, que pode ser outro produto; vale perguntar aos mantenedores.
- **Tamanho do pacote.** Com o driver, o JavaScript ficou em cerca de 6,38 MB, de um limite de 6,40 MB. Coube, mas outros drivers podem consumir a margem antes.
- **Imagem do mouse.** O painel mostra "Request Artwork" quando não há imagem do modelo.

## Evoluções que dependem de pesquisa

### Botões

O painel já tem um editor genérico: basta o driver fornecer `buttonMappings`, `buttonOptions` e `setButtonMapping`. O que falta é conhecimento do mouse:

1. Relacionar cada registro de 4 bytes, a partir de `0x600`, a um botão físico. O candidato mais seguro é o de `0x610`, que parece ser o botão de DPI.
2. Testar uma escrita em um botão secundário, com cópia de segurança e restauração.
3. Conferir a persistência após desligar.

Os registros lidos e os formatos descritos pelo OpenRapoo estão no [mapa de informações](../../research/software-analysis/mt760-mapa-informacoes.md) e em [projetos da comunidade](../../research/software-analysis/projetos-comunidade.md).

### Estágio ativo e quantidade de estágios

Exige um teste de escrita em `0x648` e outro em `0x646`, no mesmo procedimento usado para [DPI](../../research/experiments/write-dpi.md).

### Macros

O decodificador do driver oficial tem um tipo genérico chamado `MacroID`, mas a classe do MT760 declara que não oferece macros. Prometer esse recurso no PR não se justifica. Macros executadas por software no computador seriam outra funcionalidade, fora deste driver.
