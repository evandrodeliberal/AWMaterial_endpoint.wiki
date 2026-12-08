# API de Pedidos / Orders API

Este Endpoint tem como objetivo controlar as operações de Pedido.
This endpoint has to target operation control to the ORDER.

---

### Envio de um Pedido / Send Order

**Objetivo / Goals**: Incluir um Pedido de Venda. / Send a sales order.

**Endereço / Endpoint**: `https://app.awmaterial.com.br/api/v2/pedido`

**Método / Method**: `POST`

**Conteúdo a ser enviado / Payload**

| Campo / Field           | Descrição / Description                                                                   | Tipo / Type       |
| ----------------------- | ----------------------------------------------------------------------------------------- | ----------------- |
| `ambiente`              | Nome do ambiente do cliente (Obrigatório) / Client's environment name (Required)          | `String`          |
| `pedido`                | Lista contendo os pedidos (Obrigatório) / List containing the orders (Required)           | `Array<Object>`   |
| `pedido[].idEmp`         | Código da Empresa (Obrigatório) / Company ID (Required)                                   | `Integer`         |
| `pedido[].nrPedido`      | Número do Pedido (Obrigatório) / Order Number (Required)                                  | `String`          |
| `pedido[].idCli`         | Código do Cliente (Obrigatório) / Client ID (Required)                                    | `Integer`         |
| `pedido[].nomeCliente`   | CNPJ ou CPF do cliente / Fiscal Document like CNPJ or CPF                                 | `String`          |
| `pedido[].daEntrega`     | Data da Entrega (Obrigatório) / Delivery Date (Required)                                  | `Date` (YYYY-MM-DD) |
| `pedido[].daFaturamento` | Data em que a nota foi Faturada (Obrigatório) / Invoice Date (Required)                   | `Date` (YYYY-MM-DD) |
| `pedido[].daPedido`      | Data de emissão do pedido (Obrigatório) / Order Emission Date (Required)                  | `Date` (YYYY-MM-DD) |
| `pedido[].qtdSku`        | Quantidade de Itens distintos (Obrigatório) / Distinct Items Quantity (Required)          | `Integer`         |
| `pedido[].qtdPc`         | Quantidade total de Peças (Obrigatório) / Total quantity of pieces (Required)             | `Decimal`         |
| `pedido[].codDepos`      | Código do Depósito (Obrigatório) / Warehouse Code (Required)                              | `String`          |
| `pedido[].obs`           | Observação do pedido / Order Observation                                                  | `String`          |
| `pedido[].nrColeta`      | ID da Coleta / Pickup ID                                                                  | `String`          |
| `pedido[].validaEstoque` | Se `true`, valida o estoque antes de inserir / If `true`, checks stock before inserting | `Boolean`         |
| `pedido[].validaSaldoDetalhado` | Se `true`, valida o saldo por lote/série/C.Custo/pallet (já ativado automaticamente quando algum item ou lote informa série, C.Custo ou pallet; só com `lote` não é ativado) / If `true`, validates stock by lot/serial/cost center/pallet (enabled automatically when any item or lot sends serial, cost center or pallet; `lote` alone does not enable it) | `Boolean` |
| `pedido[].permiteLoteVencido` | Padrão `false`. Se `true`, aceita lote com validade vencida; sem ele o item é recusado com "lote vencido em AAAA-MM-DD". Lote bloqueado no WMS é sempre recusado / Default `false`. If `true`, accepts expired lots; otherwise the item is rejected with "lote vencido em YYYY-MM-DD". Lots blocked in the WMS are always rejected | `Boolean` |
| `pedido[].cliente`       | Dados de endereço do cliente / Client address data                                        | `Array<Object>`   |
| `pedido[].itemPedido`    | Lista de itens do pedido (Obrigatório) / List of order items (Required)                   | `Array<Object>`   |
| `pedido[].volume`        | Lista de volumes/pacotes do pedido / List of order packages/volumes                       | `Array<Object>`   |

**ITENS DO PEDIDO / ORDER ITEMS (`pedido[].itemPedido[]`)**

| Campo / Field | Descrição / Description | Tipo / Type |
| --- | --- | --- |
| `codItem` | Código do produto (Obrigatório) / Product code (Required) | `String` |
| `seq` | Sequência do item no pedido. Se omitido, é numerado automaticamente / Item sequence in the order. Auto-numbered if omitted | `Integer` |
| `seqRec` | Sequência do item no ERP (linha de origem). Padrão = `seq` / Item sequence in the ERP (source line). Default = `seq` | `Integer` |
| `qtd` | Quantidade do item (Obrigatório quando não usar `lotes`) / Item quantity (Required when `lotes` is not used) | `Decimal` |
| `idUn` | Unidade de medida. Padrão `UN`; se não existir no WMS é cadastrada / Unit of measure. Default `UN`; created in the WMS if missing | `String` |
| `nrEntrega` | Número da entrega / Delivery number | `String` |
| `obsIt` | Observação do item / Item observation | `String` |
| `lote` | Lote a ser separado. Vazio = qualquer lote (regra de separação da empresa) / Lot to be picked. Empty = any lot (company picking rule) | `String` |
| `serie` | Número de série / Serial number | `String` |
| `idCcusto` | Centro de custo do saldo (alias `centroCusto`) / Stock cost center (alias `centroCusto`) | `String` |
| `codDep` | Depósito do item (alias `deposito`). Padrão = `pedido[].codDepos` / Item warehouse (alias `deposito`). Default = `pedido[].codDepos` | `String` |
| `pallet` | Pallet (numérico). Só valida se há saldo nesse pallet; o pallet de saída é definido no picking / Pallet (numeric). Only checks that the pallet has stock; the outgoing pallet is chosen at picking | `Integer` |
| `qtdAlt` | Quantidade alternativa (ex.: peso) / Alternative quantity (e.g. weight) | `Decimal` |
| `lotes` | Divide o item em vários lotes; substitui `lote` e `qtd`. Cada lote vira uma linha do pedido (o 1º mantém o `seq`, os demais recebem `seq` novo; `seqRec` permanece o do item) / Splits the item into several lots; replaces `lote` and `qtd`. Each lot becomes an order line (the 1st keeps `seq`, the others get a new `seq`; `seqRec` stays the item's) | `Array<Object>` |
| `lotes[].lote` | Lote / Lot | `String` |
| `lotes[].quantidade` | Quantidade do lote (Obrigatório) / Lot quantity (Required) | `Decimal` |
| `lotes[].serie` | Série (se omitida, usa a do item) / Serial (falls back to the item's) | `String` |
| `lotes[].idCcusto` | Centro de custo (alias `centroCusto`; se omitido, usa o do item) / Cost center (alias `centroCusto`; falls back to the item's) | `String` |
| `lotes[].codDep` | Depósito (se omitido, usa o do item) / Warehouse (falls back to the item's) | `String` |
| `lotes[].pallet` | Pallet (numérico) / Pallet (numeric) | `Integer` |

**Exemplo de item com vários lotes / Item with several lots example**

```json
{
    "seq": "20",
    "codItem": "XXX013",
    "idUn": "UN",
    "lotes": [
        { "lote": "L001", "quantidade": 10 },
        { "lote": "L002", "quantidade": 5 }
    ]
}
```


**EXEMPLO DE PAYLOAD / PAYLOAD EXAMPLE**

```json
{
    "ambiente": "ambiente",
    "pedido": [
        {
            "idEmp": 1,
            "nrPedido": "00074",
            "idCli": "002",
            "nomeCliente": "EVANDRO",
            "daEntrega": "2021-08-19",
            "daPedido": "2021-08-19",
            "qtdSku": "2",
            "qtdPc": "12",
            "obs": "OBS PEDIDO",
            "nrColeta": "516FP",
            "validaEstoque": true,
            "cliente": [
                {
                    "nome": "XXXXX",
                    "endereco": "XXXXXX",
                    "cep": "XXXXXX",
                    "nrEnd": "XXXXXX",
                    "bairro": "XXXXXX",
                    "cidade": "XXXXXX",
                    "estado": "XXXXXX"
                }
            ],
            "itemPedido": [
                {
                    "nrEntrega": "nr2",
                    "seq": "10",
                    "seqRec": "10",
                    "codItem": "XXX012",
                    "lote": "90hsfisufd",
                    "qtd": 5,
                    "idUn": "UN",
                    "obsIt": "OBS Item"
                }
            ],
            "volume": [
                {
                    "seq": 1,
                    "barcode": "skdfhsdkjffkjlsdgfnskcvncxlkçjvl",
                    "peso": 0.000,
                    "altura": 0.000,
                    "largura": 0.001,
                    "comprimento": 0.001,
                    "chaveNfe": "111111111111111111111111111111111111111111111",
                    "obs": ""
                }
            ]
        }
    ]
}
```

**EXEMPLO DE CHAMADA / CALL EXAMPLE**
```bash
curl --location --request POST '[https://app.awmaterial.com.br/api/v2/pedido](https://app.awmaterial.com.br/api/v2/pedido)' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Basic XXXXXX' \
--data-raw '<Conteudo no Formato json>'
```

**RETORNO DA API / RESPONSE**
```json
{
    "data": "2021-11-05 20:08:56",
    "statusCode": 200,
    "msg": "Gravado com Sucesso"
}
```
* `data`: Data do retorno / Return date
* `statusCode`: Semelhante ao HTTP Status Code / Like HTTP status code.
    > * `200`: Sucesso / Success
    > * `400`: Erro no conteúdo enviado / Bad Request
    > * `500`: Serviço indisponível / Unavailable
* `msg`: Descrição do resultado / Result description.

---

### Busca Informações de um Pedido / Check Order Details

**Objetivo / Goals**: Buscar informações detalhadas de um ou mais Pedidos de Venda. / Check detailed information for one or more Sales Orders.

**Endereço / Endpoint**: `https://api2.monitor360.com.br/awmaterial/v2/pedido`

**Método / Method**: `GET`

**Conteúdo a ser enviado / Payload**

| Campo / Field      | Descrição / Description                                                          | Tipo / Type     |
| ------------------ | -------------------------------------------------------------------------------- | --------------- |
| `ambiente`         | Nome do ambiente do cliente (Obrigatório) / Client's environment name (Required) | `String`        |
| `pedido`           | Lista contendo os pedidos para consulta (Obrigatório) / List of orders (Required) | `Array<Object>` |
| `pedido[].idEmp`    | Código da Empresa (Obrigatório) / Company ID (Required)                          | `Integer`       |
| `pedido[].nrPedido` | Número do Pedido (Obrigatório) / Order Number (Required)                         | `String`        |
| `pedido[].idCli`    | Código do Cliente (Obrigatório) / Client ID (Required)                           | `Integer`       |

**EXEMPLO DE PAYLOAD / PAYLOAD EXAMPLE**
```json
{
    "ambiente": "ambiente",
    "pedido":[
        {
            "idEmp": 1,
            "nrPedido":"471",
            "idCli":"1204"
        },
        {
            "idEmp": 1,
            "nrPedido":"465",
            "idCli":"1802"
        }
    ]
}
```

**EXEMPLO DE CHAMADA / CALL EXAMPLE**
```bash
curl --location --request GET '[https://app.awmaterial.com.br/api/v2/pedido](https://app.awmaterial.com.br/api/v2/pedido)' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Basic XXXXXX' \
--data-raw '<Conteudo no Formato json>'
```

**RETORNO DA API / RESPONSE**

O campo `msg` conterá uma lista com o detalhe de cada pedido encontrado.
The `msg` field will contain a list with the details of each order found.
```json
{
    "data": "2021-11-05 20:08:56",
    "statusCode": 200,
    "msg": [
        {
            "idEmp": "1",
            "idPedido": "471",
            "idCli": "1204",
            "totalSku": 7,
            "totalPecas": 3438,
            "picking": "Realizado",
            "packing": "Realizado",
            "expedicao": "Em aberto",
            "itens": [
                {
                    "sku": "700001",
                    "qtdSolicitada": "800.00",
                    "qtdSeparada": "800.0000",
                    "sitPic": "Realizado"
                }
            ]
        }
    ]
}
```

---

### **(NOVO) Geração de Ordem de Serviço (Separa Pedido) / Generate Service Order (Picking)**

**Objetivo / Goals**: Gerar as Ordens de Serviço (tarefas de separação) para um ou mais Pedidos de Venda. / Generate the Service Orders (picking tasks) for one or more Sales Orders.

**Endereço / Endpoint**: `https://app.awmaterial.com.br/api/v2/separaPedido`

**Método / Method**: `POST`

**Conteúdo a ser enviado / Payload**

| Campo / Field        | Descrição / Description                                                                   | Tipo / Type     |
| -------------------- | ----------------------------------------------------------------------------------------- | --------------- |
| `ambiente`           | Nome do ambiente do cliente (Obrigatório) / Client's environment name (Required)          | `String`        |
| `pedido`             | Lista de pedidos para gerar a separação (Obrigatório) / List of orders (Required)         | `Array<Object>` |
| `pedido[].idEmp`      | Código da Empresa (Obrigatório) / Company ID (Required)                                   | `Integer`       |
| `pedido[].nrPedido`   | Numero do Pedido (Obrigatório) / Order Number (Required)                                  | `String`        |
| `pedido[].prioridade` | Prioridade da Ordem de Serviço (Obrigatório) / Service Order Priority (Required)          | `String`        |
| `pedido[].deposito`   | Código do Depósito de onde o material será separado (Obrigatório) / Warehouse code (Required) | `String`        |

**EXEMPLO DE PAYLOAD / PAYLOAD EXAMPLE**
```json
{
    "ambiente": "ambiente",
    "pedido": [
        {
            "idEmp": 1,
            "nrPedido": "qeqwe",
            "prioridade": "1",
            "deposito": "CTB"
        },
        {
            "idEmp": 1,
            "nrPedido": "qrwerqereq",
            "prioridade": "1",
            "deposito": "CTB"
        }
    ]
}
```

**EXEMPLO DE CHAMADA / CALL EXAMPLE**
```bash
curl --location '[https://app.awmaterial.com.br/api/v2/separaPedido](https://app.awmaterial.com.br/api/v2/separaPedido)' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Basic XXXXXX' \
--data-raw '{
    "ambiente": "wms_century",
    "pedido": [
        {
            "idEmp": 1,
            "nrPedido": "qeqwe",
            "prioridade": "1",
            "deposito": "CTB"
        }
    ]
}'
```

**RETORNO DA API / RESPONSE**

| Campo / Field                       | Descrição / Description                                                              | Tipo / Type     |
| ----------------------------------- | ------------------------------------------------------------------------------------ | --------------- |
| `data`                              | Data e hora do retorno / Return date and time                                        | `String`        |
| `statusCode`                        | Código de status da requisição / Request status code                                 | `Integer`       |
| `msg`                               | Lista com o resultado geral do processamento. / List with the general result.        | `Array<Object>` |
| `msg[].cod`                          | Código interno de controle. / Internal control code.                                 | `Integer`       |
| `msg[].seq`                          | Sequencial interno de controle. / Internal control sequence.                         | `Integer`       |
| `msg[].msg`                          | Lista com o resultado para cada pedido enviado. / List with the result for each order. | `Array<Object>` |
| `msg[].msg[].resultado`              | Objeto com o status final para o pedido. / Object with the final status for the order. | `Object`        |
| `msg[].msg[].resultado.status`       | Status (`sucesso`, `aviso`, `erro`) / Status (`success`, `warning`, `error`)         | `String`        |
| `msg[].msg[].resultado.mensagem`     | Mensagem descritiva do resultado. / Descriptive message of the result.               | `String`        |

> * **Status Code `200`**: Sucesso / Success
> * **Status Code `400`**: Erro no conteúdo enviado / Bad Request
> * **Status Code `500`**: Serviço indisponível / Unavailable

**EXEMPLO DE RETORNO / RESPONSE EXAMPLE**
```json
{
    "data": "2025-09-24 23:44:10",
    "statusCode": 200,
    "msg": [
        {
            "cod": 10,
            "seq": 10,
            "msg": [
                {
                    "pedido": 1,
                    "nrPedido": "qeqwe",
                    "prioridade": "1",
                    "deposito": "CTB",
                    "usuario": "wms.api",
                    "resultado": {
                        "status": "aviso",
                        "mensagem": "Pedido não identificado ou já processado."
                    }
                },
                {
                    "pedido": 1,
                    "nrPedido": "qrwerqereq",
                    "prioridade": "1",
                    "deposito": "CTB",
                    "usuario": "wms.api",
                    "resultado": {
                        "status": "sucesso",
                        "mensagem": "Pedido qrwerqereq teve suas O.S. criadas com sucesso!"
                    }
                }
            ]
        }
    ]
}
```