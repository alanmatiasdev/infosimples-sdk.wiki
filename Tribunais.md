#### Certidão negativa Cível e Criminal no TRF4

```typescript
client.tribunais
  .trf4Certidao({
    nome: 'Ayla Camila Elisa da Costa',
    tipo: '01_CIVEL',
    cpf: '102.909.451-94',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Alternativamente você pode usar o CNPJ para a busca. O nome e o tipo são campos obrigatórios.

#### Certidão negativa Cível e Criminal no TRF1

Emite certidão negativa cível e criminal no portal do Tribunal Regional Federal da 1ª Região (AC, AM, AP, BA, DF, GO, MA, MG, MT , PA, PI, RO, RR e TO), TRF1.

```typescript
client.tribunais
  .trf1Certidao({
    tipo: 'CIVEL',
    cpf: '102.909.451-94',
    orgao: '1_GRAU',
    considera_filiais: 0,
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Alternativamente você pode usar o CNPJ para a busca. O nome e o tipo são campos obrigatórios.

#### Certidão Eletrônica de Ações Trabalhistas (CEAT) TRT15

Emite Certidão Eletrônica de Ações Trabalhistas (CEAT) no TRT15 (Tribunal Regional do Trabalho da 15ª Região).

```typescript
client.tribunais
  .trt15Certidao({
    cpf: '102.909.451-94',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Alternativamente você pode usar o CNPJ para a busca.

#### Certidão de Quitação Eleitoral TSE

Emite certidão de quitação eleitoral de cidadão brasileiro junto à Justiça Eleitoral no portal do Tribunal Superior Eleitoral (TSE) do Brasil.

```typescript
client.tribunais
  .tseCertidao({
    name: 'Ayla Camila Elisa da Costa',
    birthdate: '09/03/1972',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Doadores e Fornecedores TSE

Consulta Doadores e Fornecedores de Eleições Gerais ou Municipais desde 2002 no portal de Divulgação de Candidaturas e Contas Eleitorais do Tribunal Superior Eleitoral (TSE) do Brasil. Retorna até 10 doadores/fornecedores por pesquisa.

```typescript
client.tribunais
  .tseDoadoresFornecedores({
    nome: '000.000.000-00',
    ano: '2020',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### CNDT TST

Retorna detalhes sobre a Certidão Negativa de Débitos Trabalhistas (CNDT) emitida pela Justiça do Trabalho (TST).

```typescript
client.tribunais
  .tstCndt({
    cpf: '000.000.000-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Alternativamente você pode usar o CNPJ para a busca.
