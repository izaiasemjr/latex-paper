# Estrutura LaTeX do plano de pesquisa

Este projeto foi organizado a partir de `models/plano-modelo.pdf` e segue um formato compatível com Overleaf e com edição local no VS Code usando a extensão LaTeX Workshop.

- `main.tex`: arquivo principal para compilar.
- `sections/`: textos editáveis do plano.
- `bibliografia.tex`: referências no ambiente `thebibliography`.
- `images/`: coloque aqui figuras usadas com `\includegraphics`.

No Overleaf, selecione `main.tex` como arquivo principal e compile com `pdfLaTeX`.

## Como configurar no Windows com VS Code e LaTeX Workshop

### 1. Instalar o VS Code

Instale o Visual Studio Code:

- https://code.visualstudio.com/

Depois de instalar, abra esta pasta do projeto no VS Code.

### 2. Instalar o MiKTeX

O MiKTeX é a distribuição LaTeX usada para gerar o PDF localmente.

1. Baixe o instalador básico para Windows:
   - https://miktex.org/download
   - Tutorial oficial: https://miktex.org/howto/install-miktex
2. Durante a instalação, mantenha a opção de instalar pacotes ausentes automaticamente, quando disponível.
3. Depois de instalar, abra o MiKTeX Console pelo menu Iniciar.
4. Em `Updates`, instale todas as atualizações disponíveis.
5. Em `Settings`, confirme que a instalação de pacotes ausentes está habilitada.

Para verificar se o MiKTeX ficou acessível no terminal, feche e abra o VS Code novamente e rode:

```powershell
pdflatex --version
```

Se o comando não for encontrado, adicione a pasta `miktex\bin\x64` ao `PATH` do Windows ou ajuste o caminho absoluto em `.vscode/settings.json`.

### 3. Instalar o Strawberry Perl

O Perl é necessário para ferramentas comuns do fluxo LaTeX no VS Code, principalmente `latexmk`, que é a receita padrão do LaTeX Workshop em muitas instalações. Mesmo que este projeto esteja configurado para chamar `pdflatex` diretamente, ter o Perl instalado evita erros quando o LaTeX Workshop, `latexmk` ou ferramentas auxiliares forem usados.

1. Baixe o Strawberry Perl para Windows:
   - Site oficial: https://strawberryperl.com/
   - Releases: https://strawberryperl.com/releases.html
2. Instale a versão `64-bit MSI`.
3. Feche e abra novamente o VS Code para atualizar o `PATH`.
4. Verifique no terminal:

```powershell
perl --version
```

Opcionalmente, confira se o `latexmk` está disponível:

```powershell
latexmk -version
```

Referência do LaTeX Workshop sobre compilação: https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile

### 4. Instalar a extensão LaTeX Workshop

Instale a extensão no VS Code:

- Marketplace: https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop
- Wiki de instalação: https://github.com/James-Yu/LaTeX-Workshop/wiki/Install

Também é possível instalar pelo Quick Open do VS Code:

1. Pressione `Ctrl+P`.
2. Digite:

```text
ext install latex-workshop
```

3. Pressione `Enter`.

### 5. Gerar a configuração local do VS Code

Este repositório possui `.vscode/settings.example.json`, que serve como modelo portável. O arquivo real `.vscode/settings.json` não entra no Git porque pode conter caminhos absolutos diferentes em cada computador.

Para gerar a configuração local, rode na raiz do projeto:

```powershell
Copy-Item .vscode/settings.example.json .vscode/settings.json
```

O modelo usa `pdflatex` pelo `PATH` do Windows:

```json
"command": "pdflatex"
```

Para conferir se isso vai funcionar, rode no PowerShell:

```powershell
where.exe pdflatex
```

Se o comando retornar o caminho do MiKTeX, não é preciso alterar nada. Se não retornar, adicione o MiKTeX ao `PATH` do Windows ou copie o caminho completo do `pdflatex.exe` e substitua o valor de `command` em `.vscode/settings.json`, usando barras `/` ou escapando barras `\\`.

Mais detalhes estão em `.vscode/README.md`.

### 6. Compilar o PDF

Com `main.tex` aberto no VS Code:

1. Abra o painel do LaTeX Workshop pela barra lateral.
2. Use `Build LaTeX project`.
3. Se aparecer uma lista de receitas, escolha `pdflatex`.

Também é possível usar o atalho padrão:

```text
Ctrl+Alt+B
```

O PDF gerado será `main.pdf`.

### 7. Problemas comuns

- `pdflatex` não encontrado: verifique se o MiKTeX foi instalado e se o caminho está correto em `.vscode/settings.json`.
- `perl` não encontrado: instale o Strawberry Perl, reinicie o VS Code e confira `perl --version`.
- `latexmk` não encontrado: abra o MiKTeX Console e instale/atualize pacotes; em seguida teste `latexmk -version`.
- Pacote LaTeX ausente: permita que o MiKTeX instale pacotes automaticamente ou instale o pacote pelo MiKTeX Console.
- PDF não atualiza: rode `Clean up auxiliary files` no LaTeX Workshop e compile novamente.

## Links úteis

- MiKTeX: https://miktex.org/
- Instalação do MiKTeX no Windows: https://miktex.org/howto/install-miktex
- Strawberry Perl: https://strawberryperl.com/
- Releases do Strawberry Perl: https://strawberryperl.com/releases.html
- LaTeX Workshop no Marketplace: https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop
- Wiki do LaTeX Workshop: https://github.com/James-Yu/LaTeX-Workshop/wiki
- Compilação no LaTeX Workshop: https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile
