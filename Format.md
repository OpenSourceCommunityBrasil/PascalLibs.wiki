[Home](https://github.com/OpenSourceCommunityBrasil/PascalLibs/wiki) \> Format
> [!WARNING] 
> Na versão 11.3.1 do Delphi existe um problema interno no FMX Android que embaralha os dígitos, como é possível conferir aqui: [RSP-41245](https://quality.embarcadero.com/browse/RSP-41245)
> Para resolver isso basta não utilizar o OnTyping mas usar o onExit para formatar os dígitos e no onEnter faz o edit remover a formatação com a função SomenteNumero ou AlfaNumerico

# Descrição e Informações gerais
Classes para auxiliar a formatação de valores em campos de texto e rótulos para o usuário, de acordo com o framework da IDE.

## Compatibilidade
<table>
<tr>
  <th>Símbolo</th>
  <th>Significado</th>
</tr>
<tr>
  <td>❌</td>
  <td>Incompatível</td>
</tr>
<tr>
  <td>❔</td>
  <td>Não testado</td>
</tr>
<tr>
  <td>✔</td>
  <td>Compatível</td>
</tr>
</table>
<table>
    <tr>
    <th rowspan="4">Framework</th>
    <th rowspan="4">Classe</th>
    <th colspan="8">Versão do Delphi</th>
    </tr>
    <tr>
        <td>-</td>
        <td>7</td>
        <td>8</td>
        <td>2005</td>
        <td>2006</td>
        <td>2007</td>
        <td>2009</td>
        <td>2010</td>
    </tr>
    <tr>
        <td>XE</td>
        <td>XE2</td>
        <td>XE3</td>
        <td>XE4</td>
        <td>XE5</td>
        <td>XE6</td>
        <td>XE7</td>
        <td>XE8</td>
    </tr>
        <td>10.0</td>
        <td>10.1</td>
        <td>10.2</td>
        <td>10.3</td>
        <td>10.4</td>
        <td>11.3</td>
        <td>12.3</td>
        <td>13.0</td>
    </tr>
    <tr>
        <td rowspan="3">Firemonkey (FMX)</td>
        <td rowspan="3">FMXFormat</td>
        <td>❌</td>
        <td>❌</td>
        <td>❌</td>
        <td>❌</td>
        <td>❌</td>
        <td>❌</td>
        <td>❌</td>
        <td>❌</td>
    </tr>
    <tr>
        <td>❌</td>
        <td>❌</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
    </tr>
    <tr>
        <td>❔</td>
        <td>❔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        <td>❔</td>
    </tr>
    <tr>
        <td rowspan="3">VCL</td>
        <td rowspan="3">VCLFormat</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        </tr><tr>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        </tr>
        <tr>
        <td>❔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        <td>❔</td>
        </tr>
    </tr>
    <tr>
        <th rowspan="2">Framework</th>
        <th rowspan="2">Classe</th>
        <th colspan="8">Versão do Lazarus</th>
    </tr>
    <tr>
        <td colspan="2"> < 2.0</td>
        <td colspan="2"> 2.0 ~ 2.9</td>
        <td colspan="2"> 3.0 ~ 3.9</td>
        <td colspan="2"> 4.0+</td>
    </tr>
    <tr>
        <td>LCL</td>
        <td>lclformat</td>
        <td align="center" colspan="2">❔</td>
        <td align="center" colspan="2">✔</td>
        <td align="center" colspan="2">✔</td>
        <td align="center" colspan="2">✔</td>
    </tr>
</table>

<details>
<summary>Tipos de formatos disponíveis:</summary>
<table>
  <tr>
    <th>Tipo anterior</th>
    <th>Novo tipo</th>
    <th>Formato</th>
  </tr>
  <tr>
    <th>None</th>
    <th>tfNenhum</th>
    <th>Remove os caracteres especiais e <br> devolve texto sem formatação</th>
  </tr>
  <tr>
    <th>&Data</th>
    <th>tfData</th>
    <th>99/99/9999 (dia/mês/ano)</th>
  </tr>
  <tr>
    <th>---</th>
    <th>tfCartao</th>
    <th>9999 9999 9999 9999</th>
  </tr>
  <tr>
    <th>CEP</th>
    <th>tfCEP</th>
    <th>99.999-999</th>
  </tr>
  <tr>
    <th>CEST</th>
    <th>tfCEST</th>
    <th>99.999.99</th>
  </tr>
  <tr>
    <th>CFOP</th>
    <th>tfCFOP</th>
    <th>9.999</th>
  </tr>
  <tr>
    <th>CNH</th>
    <th>tfCNH</th>
    <th>AAAAAAAAAAA</th>
  </tr>
  <tr>
    <th>CNPJ</th>
    <th>tfCNPJ</th>
    <th>AA.AAA.AAA/AAAA-99</th>
  </tr>
  <tr>
    <th>CNPJorCPF</th>
    <th>tfCPFCNPJ</th>
    <th>utiliza formato CPF ou CNPJ (Dinâmico) <br> baseado no total de dígitos</th>
  </tr>
  <tr>
    <th>CPF</th>
    <th>tfCPF</th>
    <th>999.999.999-99</th>
  </tr>
  <tr>
    <th>CREA</th>
    <th>tfCREA</th>
    <th>999999999-9</th>
  </tr>
  <tr>
    <th>CRM</th>
    <th>tfCRM</th>
    <th>CRM/LL 999999</th>
  </tr>
  <tr>
    <th>Dinheiro</th>
    <th>tfDinheiro</th>
    <th>R$ 9.999,99</th>
  </tr>
  <tr>
    <th>Hora</th>
    <th>tfHora</th>
    <th>99:99:99</th>
  </tr>
  <tr>
    <th>HoraCurta</th>
    <th>tfHoraCurta</th>
    <th>99:99</th>
  </tr>
  <tr>
    <th>InscricaoEstadual</th>
    <th>tfInscricaoEstadual</th>
    <th>999.999.999/9999 (diferente por estado)(MG)</th>
  </tr>
  <tr>
    <th>NCM</th>
    <th>tfNCM</th>
    <th>9999.99.99</th>
  </tr>
  <tr>
    <th>OAB</th>
    <th>tfOAB</th>
    <th>LL999999</th>
  </tr>
  <tr>
    <th>Peso</th>
    <th>tfPeso</th>
    <th>9,999</th>
  </tr>
  <tr>
    <th>Porcentagem</th>
    <th>tfPorcentagem</th>
    <th>9.999,99%</th>
  </tr>
  <tr>
    <th>Telefone</th>
    <th>tfTelefone</th>
    <th>(99) 9999-9999 ou (99) 99999-9999 (dinâmico)</th>
  </tr>
  <tr>
    <th>TituloEleitor</th>
    <th>tfTituloEleitor</th>
    <th>9999 9999 9999 99</th>
  </tr>
  <tr>
    <th>Valor</th>
    <th>tfValor</th>
    <th>9.999,99</th>
  </tr>
  <tr>
    <th>VeiculoMercosul</th>
    <th>tfVeiculoMercosul</th>
    <th>AAAAAAA</th>
  </tr>
  <tr>
    <th>VeiculoTradicional</th>
    <th>tfVeiculoTradicional</th>
    <th>LLL-9999</th>
  </tr>
</table>
obs: Na tabela acima:
<br>'9' representa número, 
<br>'L' representa Letra, 
<br>'#' representa qualquer caractere,
<br>'A' representa caractere Alfanumérico (letra e/ou número)
</details>
<details>
<summary>Funções da classe</summary>
<table>
  <tr>
    <th>Função</th>
    <th>Descrição</th>
  </tr>
  <tr>
    <td>AlfaNumerico(aStr: string): string;</td>
    <td>Devolve letras e números bem como caracteres acentuados.</td>
  </tr>
  <tr>
    <td>BandeiraCartao(aCartao: string): string;</td>
    <td>Retorna o nome da bandeira do cartão baseado nos dígitos 'aCartao' informados.</td>
  </tr>
  <tr>
    <td>Decimal(aStr: string): string;</td>
    <td>Devolve somente números mantendo a formatação com separador de milhar e decimais, removendo os demais caracteres</td>
  </tr>
  <tr>
    <td>Decimal(aStr: string; aPrecisao: integer): double;</td>
    <td>Devolve somente números mantendo a formatação com separador de milhar e decimais, removendo os demais caracteres, com precisão de caracteres ajustável. Padrão: 2</td>
  </tr>
  <tr>
    <td>Formatar(Formato: TFormato; Texto: string; ExtraArg: variant): string;</td>
    <td>Formata o valor do "Texto" baseado no tipo de "Formato" definido. Alguns formatos precisam informar o ExtraArg para que a formatação seja correta. Exemplos abaixo</td>
  </tr>
  <tr>
    <td>Inteiro(aStr: string): string;</td>
    <td>Retorna valor formatado como inteiro positivo ou negativo</td>
  </tr>
  <tr>
    <td>Primeiros(aStr: string; aDigitos: integer): string;</td>
    <td>Devolve os primeiros 'aDigitos' contidos no texto</td>
  </tr>
  <tr>
    <td>RemoveAcentos(aStr: string): string;</td>
    <td>Devolve o texto sem acentuação mantendo os outros caracteres.</td>
  </tr>
  <tr>
    <td>SomenteNumero(aStr: string): string;</td>
    <td>Devolve somente os números contidos no texto.</td>
  </tr>
  <tr>
    <td>Ultimos(aStr: string; aDigitos: integer): string;</td>
    <td>Devolve os últimos 'aDigitos' contidos no texto.</td>
  </tr>
  <tr>
    <td>ValidaCPF(aCPF: string): boolean;</td>
    <td>Retorna true se o 'aCPF' informado possuir um formato válido.</td>
  </tr>
  <tr>
    <td>ValidaCNPJ(aCPNJ: string): boolean;</td>
    <td>Retorna true se o 'aCNPJ' informado possuir um formato válido.</td>
  </tr>
</table>
</details>

# Exemplos de Uso

<details>
<summary><h3>VCL (Delphi) ou LCL (Lazarus)</h3></summary>

- Formatar um edit para mostrar valor monetário de acordo com o sistema operacional:
```Delphi
uses
  VCLFormat;
  
procedure TForm1.Edit1Change(Sender: TObject);
begin
  Edit1.Formatar(Dinheiro);
end;
```

- Pegar um valor monetário formatado em um campo edit para salvar no banco de dados sem os caracteres especiais:
```Delphi
uses
  VCLFormat;
  
procedure TForm1.Edit1Change(Sender: TObject);
begin
  Edit1.Formatar(Dinheiro);
end;

procedure TForm1.Button1Click(Sender: TObject);
var
  valorpago: Float;
begin
  valorpago := StrToFloatDef(Edit1.Decimal, 0);
end;
```
</details>
<details>
<summary><h3>FMX (Delphi)</h3></summary>

- Formatar um edit para mostrar valor monetário de acordo com o sistema operacional:
```Delphi
uses
  FMXFormat;
  
procedure TForm1.Edit1Typing(Sender: TObject);
begin
  Edit1.Formatar(Dinheiro);
end;
```

- Pegar um valor monetário formatado em um campo edit para salvar no banco de dados sem os caracteres especiais:
```Delphi
uses
  FMXFormat;
  
procedure TForm1.Edit1Typing(Sender: TObject);
begin
  Edit1.Formatar(Dinheiro);
end;

procedure TForm1.Button1Click(Sender: TObject);
var
  valorpago: Float;
begin
  valorpago := StrToFloatDef(Edit1.Decimal, 0);
end;
```
</details>
<details>
<summary><h3>Exemplos com todos os tipos</h3></summary>

Atribuição sem classHelper:

> ⚠ Note que algumas informações foram inseridas com erro nos params para indicar que a classe consegue aproveitar somente a parte que interessa e formatar

```Delphi
  Edit1.Text := Formato.Formatar(tfDate, '18-10.2023'); // ele vai corrigir o dado inserido e converter pra data
  Edit1.Text := Formato.Formatar(tfBits, '1321687465143251968541981');
  Edit1.Text := Formato.Formatar(tfCartao, '1234 5678 9abc def0'); 
  Edit1.Text := Formato.Formatar(tfCEP, '11,001/970'); 
  Edit1.Text := Formato.Formatar(tfCEST, 'abacaxi 9900011');
  Edit1.Text := Formato.Formatar(tfCFOP, 'suco de caju 1234');
  Edit1.Text := Formato.Formatar(tfCNH, '1234789AB56');
  Edit1.Text := Formato.Formatar(tfCNPJ, '99333222555544 s/a');
  Edit1.Text := Formato.Formatar(tfCPF, 'Foragido 11122217113');
  Edit1.Text := Formato.Formatar(tfCREA, '1112223334 Pedreiro');
  Edit1.Text := Formato.Formatar(tfCRM, 'Dr Braulio 123456', TUF.RJ);
  Edit1.Text := Formato.Formatar(tfDinheiro, 'Devo a mim mesmo 123456');
  Edit1.Text := Formato.Formatar(tfHora, 'Está atrasado em 123456');
  Edit1.Text := Formato.Formatar(tfHoraCurta, 'Hora do Chá 0420');
  Edit1.Text := Formato.Formatar(tfInscricaoEstadual, '111222333444', TUF.SP);
  Edit1.Text := Formato.Formatar(tfNCM, 'Mercadoria que paga menos: 12342233');
  Edit1.Text := Formato.Formatar(tfOAB, 'Pra você é DR. 234567', TUF.DF);
  Edit1.Text := Formato.Formatar(tfPeso, 'Tenho que emagrecer 1234 KG');
  Edit1.Text := Formato.Formatar(tfPorcentagem, 'Imposto de 999,99');
  Edit1.Text := Formato.Formatar(tfTelefone, '11912341234 Liga pra mim, meu coração vai te esperar...');
  Edit1.Text := Formato.Formatar(tfTituloEleitor, '11112222333344');
  Edit1.Text := Formato.Formatar(tfValor, 'Precinho de banana 1,99');
  Edit1.Text := Formato.Formatar(tfVeiculoMercosul, 'N4SUND'); // aqui precisa ser o texto próprio da placa pois aceita caracteres alfanuméricos
  Edit1.Text := Formato.Formatar(tfVeiculoTradicional, 'BRA-1234 Fuscão preto'); // aqui também
```
</details>