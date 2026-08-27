#### Bulário Eletrônico

Consulta o Bulário Eletrônico da ANVISA e retorna informações sobre bulas de medicamentos registrados no Brasil, incluindo os arquivos de bula do primeiro resultado. Pode ser usada em gestão de saúde e farmacêutica, confirmando se um medicamento possui registro ativo na ANVISA e obtendo os documentos oficiais de bula vigentes.

```typescript
client.anvisa
  .bularioEletronico({
    nome_medicamento: 'Dipirona',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Alternativamente você pode buscar por `numero_registro`, `numero_expediente_bula_vigente`, `empresa_cnpj` ou por um período (`data_inicial`/`data_final`).

#### Funcionamento de Empresa Nacional

Consulta o portal da ANVISA e retorna detalhes e autorizações sobre empresas nacionais por meio do CNPJ informado. Pode ser usada em gestão cadastral e fiscal, garantindo que os dados informados estão atualizados e corretos.

```typescript
client.anvisa
  .empresas({
    cnpj: '00.000.000/0000-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Processo

Retorna detalhes sobre qualquer processo ou pedido na ANVISA, utilizando seu número de protocolo ou expediente. Pode ser usada para localizar a área em que se encontra o processo, além de consultar sua atual situação.

```typescript
client.anvisa
  .processo({
    protocolo: '25351.000000/2024-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Alternativamente você pode buscar por `numero_processo` ou `expediente`.
