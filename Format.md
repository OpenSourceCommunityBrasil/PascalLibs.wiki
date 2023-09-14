[Home](https://github.com/OpenSourceCommunityBrasil/PascalLibs/wiki) \> Format
# ⚠ ATENÇÃO! ⚠ Na versão 11.3.1 do Delphi existe um problema interno no FMX Android que embaralha os dígitos, como é possível conferir aqui: [RSP-41245](https://quality.embarcadero.com/browse/RSP-41245)
Classes para auxiliar a formatação de valores em campos de texto e rótulos para o usuário. Testado no Delphi 10.3.3, 10.4.2 e 11.2, outras versões podem funcionar.

<table>
<tr>
<th>Framework</th>
<th>Classe</th>
<th>Delphi</th>
<th>Lazarus</th>
</tr>
<tr>
<td>Firemonkey (FMX)</td>
<td>FMXFormat</td>
<td>XE3+</td>
<td>N/A</td>
</tr>
<tr>
<td>VCL</td>
<td>VCLFormat</td>
<td>7+</td>
<td>N/A</td>
</tr>
<tr>
<td>Lazarus (LCL)</td>
<td>lclformat</td>
<td>N/A</td>
<td>2.0+</td>
</tr>
</table>

Tipos de formatos disponíveis:
<table>
  <tr>
    <th>Tipo</th>
    <th>Formato</th>
  </tr>
  <tr>
    <th>Data (dia/mês/ano)</th>
    <th>99/99/9999</th>
  </tr>
  <tr>
    <th>CEP</th>
    <th>99.999-999</th>
  </tr>
  <tr>
    <th>CEST</th>
    <th>99.999.99</th>
  </tr>
  <tr>
    <th>CFOP</th>
    <th>9.999</th>
  </tr>
  <tr>
    <th>CNH</th>
    <th>AAAAAAAAAAA</th>
  </tr>
  <tr>
    <th>CNPJ</th>
    <th>99.999.999/9999-99</th>
  </tr>
  <tr>
    <th>CNPJorCPF (Dinâmico)</th>
    <th>utiliza formato CPF ou CNPJ <br> baseado no total de dígitos</th>
  </tr>
  <tr>
    <th>CPF</th>
    <th>999.999.999-99</th>
  </tr>
  <tr>
    <th>CREA</th>
    <th>999999999-9</th>
  </tr>
  <tr>
    <th>CRM</th>
    <th>CRM/LL 999999</th>
  </tr>
  <tr>
    <th>Dinheiro</th>
    <th>R$ 9.999,99</th>
  </tr>
  <tr>
    <th>Hora</th>
    <th>99:99:99</th>
  </tr>
  <tr>
    <th>HoraCurta</th>
    <th>99:99</th>
  </tr>
  <tr>
    <th>Inscrição Estadual (diferente por estado)</th>
    <th>999.999.999/9999 (MG)</th>
  </tr>
  <tr>
    <th>NCM</th>
    <th>9999.99.99</th>
  </tr>
  <tr>
    <th>OAB</th>
    <th>LL999999</th>
  </tr>
  <tr>
    <th>Peso</th>
    <th>9,999</th>
  </tr>
  <tr>
    <th>Procentagem</th>
    <th>9.999,99%</th>
  </tr>
  <tr>
    <th>Telefone (Dinâmico)</th>
    <th>(99) 9999-9999 ou (99) 99999-9999</th>
  </tr>
  <tr>
    <th>Título Eleitor</th>
    <th>9999 9999 9999 99</th>
  </tr>
  <tr>
    <th>Valor</th>
    <th>9.999,99</th>
  </tr>
  <tr>
    <th>Veículo Mercosul (placa)</th>
    <th>AAAAAAA</th>
  </tr>
  <tr>
    <th>Veículo Tradicional (placa)</th>
    <th>LLL-9999</th>
  </tr>
</table>
obs: Na tabela acima:
<br>'9' representa número, 
<br>'L' representa Letra, 
<br>'#' representa qualquer caractere,
<br>'A' representa caractere Alfanumérico (letra e/ou número)

# VCLFormat
Exemplo de uso:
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

# FMXFormat
Exemplo de uso:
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