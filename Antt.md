#### Calcular Piso Mínimo de Frete

Consulta a calculadora do Piso Mínimo de Frete da ANTT (Agência Nacional de Transportes Terrestres), com base nas informações da viagem, tipo de carga e veículo. Pode ser utilizada para validar e calcular o Piso Mínimo de Frete em operações de transporte rodoviário.

`tipo_carga` deve ser escrito exatamente como aparece no site da consulta (ex.: `Carga Geral`, `Conteinerizada`, `Neogranel`). `distancia` é informada em quilômetros. Os campos opcionais `composicao_veicular`, `alto_desempenho` e `retorno_vazio` recebem o valor `1` quando aplicáveis.

```typescript
client.antt
  .fretePisoMinimo({
    tipo_carga: 'Carga Geral',
    eixos: '5',
    distancia: '350',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Produtos Perigosos

Consulta os dados do veículo transportador e sua situação atual na Consulta Pública de Produtos Perigosos da ANTT. Pode ser utilizada para confirmar se o veículo está apto a transportar o tipo de carga desejada e se seu certificado está válido.

```typescript
client.antt
  .produtosPerigosos({
    placa: 'ABC1D23',
    tipo_certificado: 'CIPP',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

`tipo_certificado` é opcional (padrão `CIPP`).

#### SIFAMA / Segunda Via de Boletos

Obtém a segunda via de um boleto de pagamento de multa no ambiente SIFAMA da ANTT.

Informe `login_cpf` **ou** `login_cnpj` para autenticação. `tipo_multa` recebe o código numérico do tipo de multa (1 Excesso de Peso, 2 Pagamento Eletrônico de Frete, 3 Parcelamento ANTT, ... 15 Evasão de Pedágio).

```typescript
client.antt
  .sifamaBoleto2via({
    login_cnpj: '12.345.678/0001-99',
    login_senha: 'sua-senha',
    tipo_multa: '1',
    auto_infracao: '000000000',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### SIFAMA / Consultar Multas

Realiza uma consulta de multas e infrações no ambiente SIFAMA da ANTT.

Informe `login_cpf` **ou** `login_cnpj`. `tipo_fiscalizacao` recebe o código numérico do tipo de fiscalização (1 Excesso de Peso, 2 PEF, 3 RNTRC, ... 8 Piso Mínimo de Frete).

```typescript
client.antt
  .sifamaConsultarMultas({
    login_cnpj: '12.345.678/0001-99',
    login_senha: 'sua-senha',
    tipo_fiscalizacao: '1',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Campos opcionais: `cnpj_representado`, `placa`.

#### SIFAMA / Download de Auto de Infração

Consulta os registros da ANTT pelo CNPJ do Representado e obtém as vistas do processo.

```typescript
client.antt
  .sifamaDownloadAuto({
    login_cnpj: '12.345.678/0001-99',
    login_senha: 'sua-senha',
    cnpj_representado: '98.765.432/0001-10',
    auto_infracao: '000000000',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### SIFAMA / Lista de Autos de Infração

Consulta os registros da ANTT pelo CNPJ do Representado e recebe informações sobre infrações cometidas.

```typescript
client.antt
  .sifamaListaAutos({
    login_cnpj: '12.345.678/0001-99',
    login_senha: 'sua-senha',
    tipo_multa: '1',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Campos opcionais: `representado` (CPF ou CNPJ), `pagina` (padrão `1`).

#### Transportador

Consulta os dados do transportador e sua situação atual no Registro Nacional de Transportadores Rodoviários de Cargas (RNTRC) da ANTT. Pode ser usada para prevenir fraudes e em gestão cadastral e fiscal.

```typescript
client.antt
  .transportador({
    cnpj: '12.345.678/0001-99',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Todos os campos (`cpf`, `cnpj`, `rntrc`) são opcionais.

#### TRIC

Consulta veículos, nacionais e estrangeiros, habilitados pela ANTT ao Transporte Rodoviário Internacional de Cargas (TRIC). Pode ser usada para verificar habilitação do veículo, dados da empresa vinculada e situação das licenças.

```typescript
client.antt
  .tric({
    placa: 'ABC1D23',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Veículo

Consulta os dados do transportador e seu veículo no Registro Nacional de Transportadores Rodoviários de Cargas (RNTRC). Pode ser usada para prevenir fraudes e em gestão cadastral e fiscal.

```typescript
client.antt
  .veiculo({
    placa: 'ABC1D23',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Todos os campos (`placa`, `cpf`, `cnpj`, `rntrc`) são opcionais.
