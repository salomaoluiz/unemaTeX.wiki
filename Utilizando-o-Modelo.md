# Modificações de Apresentação
Após baixar ambos os softwares e instala-los em seu computador, abra o arquivo modelo.tex na parte inicial do trabalho utilizando o TeXstudio.
Neste modelo leia as instruções iniciais e siga até a parte **Informações do Trabalho**, aqui altere os seguintes dados para os que você irá utilizar: 
1. Titulo
2. Autor
3. Instituição
4. Local
5. Data
6. Tipo de Trabalho
7. Orientador e Coorientador
8. Preâmbulo

**OBS:** Caso deseje adicionar mais autores, coloque ```\and``` logo após primeiro autor. Caso não possua coorientador, comente a linha usando % antes do comando.

# Ficha Catalográfica
Na pasta **elementosPreTextuais** tem a pasta **fichaCatalografica**, substitua a imagem presente para a imagem da sua ficha catalográfica. **Obs:** Caso sua imagem esteja em um formato diferente de ```.jpg``` vá até o arquivo nesta pasta chamado fichaCatalografica.tex e altere o código para a extensão da imagem.

# Errata
Caso seu trabalho possua uma Errata, descomente o comando no arquivo modelo.tex, este comando fica logo no final do arquivo, junto com os comandos de cada capítulo do trabalho.

# Folha de Aprovação
Para a folha de aprovação existe a folha de aprovação oficial, com todas as assinaturas da banca, e um modelo básico, apenas para ser utilizado durante o trabalho. Vá até a pasta **folhaAprovacao** dentro da pasta **elementosPreTextuais** e faça as alterações necessaias.
#### Folha de Aprovação Temporária
Apesar de ser opcional, caso deseje manter a folha de aprovação temporária, basta não realizar nenhuma modificação no arquivo. Caso deseje remover está folha, comente a seguinte linha no arquivo **modelo.tex**
```TeX
\input{./elementosPreTextuais/folhaAprovacao/folhaAprovacao.tex}
```
## Folha de Aprovação Final
Substitua o arquivo ```.pdf```dentro da pasta **folhaAprovacao** pelo arquivo da sua folha de aprovação final e em seguida faça as seguintes alterações no arquivo **folhaAprovacao.tex**:
Descomente a linha:
```TeX
\includepdf{./arquivos/folhaAprovacaoFinal.pdf}
```
e comente tudo abaixo de
```TeX
%	---------------------- Utilizar Isto de Forma Temporaria -----------------------	%
```
# Dedicatória
Para a dedicatória, basta ir na pasta **elementosPreTextuais/dedicatoria** e alterar o arquivo **dedicatoria.tex**, altere apenas o que esta dentro de ```\textit{}```.

# Agradecimentos
Vá até o arquivo **agradecimentos.tex** na pasta **elementosPreTextuais/agradecimentos**, aqui você irá inserir todos os seus agradecimentos, podendo ser por paragráfos, ou por lista. Aqui é totalmente ao seu gosto, basta apenas colocar todos os seus agradecimentos dentro de:
```TeX
\begin{agradecimentos}

\end{agradecimentos}
```
# Epigrafe
A epigrafe pode ser encontrada dentro da pasta **elementosPreTextuais/epigrafe**, para realizar as alterações nela coloque a frase dentro de ```\textit{}``` e o nome do autor da frase dentro de ```\textbf{}```.

# Resumo, Abstract e Résumé
Os respectivos arquivos **resumo.tex**, **abstract.tex** e **resume.tex** dentro das pastas de respectivos nomes, dentro da pasta **elementosPreTextuais** podem ser alterados da mesma forma, com o resumo ficando logo abaixo de ```\begin{resumo}``` e 
as palavras chaves logo após ```\textbf{Palavras-chave}: ```. Isto, obviamente alterando apenas o idioma para o Abstract e o Résumé.

### Lista de Siglas
Apesar de a lista de figuras e a lista de tabelas serem criadas automaticamente, a lista de sigla precisa ser inserida de forma manual. Vá até o arquivo **siglas.tex** na pasta **elementosPreTextuais/siglas** e altere os valores dentro de:
```TeX
\begin{siglas}

\end{siglas}
```
utilizando apenas ```\item [SIGLA] Significado ```, como mostrado no próprio trabalho.

# Lista de Simbolos
A lista de simbolos, que se encontra na pasta **elementosPreTextuais/simbolos** funciona da mesma maneira que a lista de siglas.

# Introdução e Capítulos
A introdução e os capítulos subsequentes estão na pasta **elementosTextuais/...** basta ir alterando os textos para o texto de seu trabalho. Não possui grande segredo. Existem guias durante o trabalho para lhe indicar alguns comandos uteis, como realizar a inserção de algumas coisas, apenas caso seja necessário.

# Bibliografia
O capítulo 3 do texto explica como se cria uma referência, e como se utilizar de citações no trabalho.