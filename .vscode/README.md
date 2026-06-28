# Configuração local do VS Code

O arquivo `settings.json` desta pasta não entra no Git porque pode conter caminhos absolutos específicos da máquina de cada pessoa.

Para criar a configuração local:

```powershell
Copy-Item .vscode/settings.example.json .vscode/settings.json
```

Depois, confirme se o `pdflatex` está no `PATH`:

```powershell
where.exe pdflatex
pdflatex --version
```

Se `where.exe pdflatex` não encontrar nada, instale o MiKTeX, reinicie o VS Code e teste novamente. Se ainda não funcionar, edite `.vscode/settings.json` e troque:

```json
"command": "pdflatex"
```

pelo caminho completo do executável, por exemplo:

```json
"command": "C:/Users/SEU_USUARIO/AppData/Local/Programs/MiKTeX/miktex/bin/x64/pdflatex.exe"
```

A extensão recomendada fica em `.vscode/extensions.json`. Ao abrir o projeto, o VS Code deve sugerir a instalação do LaTeX Workshop.
