# Análise do XML Desafio GNRE

## Resumo
A importação falhou com erro código 700, campo item_referencia: "Referencia deve ser a mesma do vencimento informado".

 ## Passos executados
 - Criei o arquivo 'desafio.xml' com o conteúdo principal do teste, no caso o arquivo XML.
 - Fiz a inspeção de forma manual do XML, em seguida a extração dos trechos com problemas para.
 - Tentei validação visual contra regras conhecidas do GNRE
 - Submeti o arquivo no site https://www.gnre.pe.gov.br:444/gnre/v/lote/processar e capturei a resposta do sistema.
 - Analisei o retorno: código 700, campo item_referencia.
 - Correlacionei o erro com <referencia> (05/2023) versus <dataVencimento> (2024-01-11) no XML.

**Comandos usados**
- `cat > desafio.xml` (criar arquivo)
- grep -n "<referencia\|<dataVencimento>" desafio.xml para localizar os campos conflitantes
- Cópia dos trechos problemáticos para evidence/

## Evidências
- evidence/problem-cnpj.txt — trecho com CNPJ mascarado.
- evidence/problem-referencia.txt — trecho com <referencia> (05/2023) conflitando com <dataVencimento> (2024-01-11)
- evidence/problem-camposExtras.txt — valor do campo extra com asteriscos
- evidence/TC001-error.png — screenshot do erro retornado pelo sistema (código 700)
(Considerei as evidências textuais suficientes, acabei não adicionando screenshots)

## Problemas encontrados
1. **CNPJ mascarado**
   Evidência: evidence/problem-cnpj.txt → <CNPJ>17637*********</CNPJ>    
   Impacto técnico: XSD exige 14 dígitos numéricos; validação falha.
   Correção sugerida: substituir por CNPJ numérico de 14 dígitos; revalidar.
   Observação: notei que um CNPJ está mocado e o outro não, isso me gerou dúvida e me fez apontar isso como erro

2. **camposExtras com caracteres inválidos**
   Evidência: evidence/problem-camposExtras.txt → <valor>42230517637*********55005000000**1000015949</valor>  
   Impacto técnico: formato inválido; campo livre com máscara quebra parsing.
   Correção sugerida: remover * ou formatar conforme especificação do campo 77; revalidar.

3. **Inconsistência de UF e município**
   Evidência: evidence/problem-uf.txt → <municipio>15802</municipio>, <municipio>00308</municipio>  
   Impacto técnico: espera-se código IBGE de 7 dígitos; prefixo deve bater com UF.
   Correção sugerida: substituir por códigos IBGE de 7 dígitos compatíveis com ufFavorecida ou uf do emitente.

4. **Inconsistência entre Referência e Vencimento(Causa do erro 700)**
   Evidência: evidence/problem-referencia.txt → <mes>05</mes> / <ano>2023</ano> vs <dataVencimento>2024-01-11</dataVencimento>
   Impacto técnico: O sistema GNRE exige que o período de referência seja compatível com o vencimento.
   Correção sugerida: Alinhar <referencia> com o mês/ano correspondente à <dataVencimento>, ou corrigir a <dataVencimento> conforme a intenção real do recolhimento.

## Recomendações
- **Corrigir** <referencia> alinhando com a <dataVencimento> ou o inverso, o importante é alinhar esses valores.
- **Substituir CNPJ mascarado** por um CNPJ númerico válido de 14 dígitos
- **Remover caracteres '*' em camposExtras**
- **Corrigir códigos de município** para o **código IBGE de 7 dígitos** correspondente ao município real; confirmar se os dois primeiros dígitos batem com o UF, se não, dará erro.

## Conclusão
Após estudar o desafio.XML posso concluir que o arquivo foi rejeitado principalmente pela inconsistência entre <referencia> (05/2023) e <dataVencimento> (2024-01-11), gerando o erro 700. Além disso, o arquivo contém CNPJ mascarado, camposExtras com caracteres inválidos e códigos de município incompatíveis com o padrão esperado pelo sistema. A diferença entre ufFavorecida e uf do emitente não é, por si só, erro, mas exige verificação e coerência com os códigos de município. Aplicando as correções acima e validando o XML contra o XSD oficial, a importação deve ser reavaliada.