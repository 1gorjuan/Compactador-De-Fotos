# Compactador de fotos

Utilitário Python para trabalhar com imagens JPG, JPEG e PNG em uma pasta local.

## Estado atual

- Opção 1, Compactar Fotos: a função de redimensionamento ainda não está implementada no código-fonte. Não use esta opção esperando reduzir as imagens.
- Opção 2, Criar PDF: reúne as imagens em páginas A4 e grava `output.pdf` na pasta selecionada. Um arquivo existente com esse nome pode ser sobrescrito. A rotina atual ainda não valida todos os formatos de imagem nem garante que todas as páginas caibam na área útil da folha.

## Instalação e execução

Com Python instalado, execute na raiz do projeto:

```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python ScriptCompact.py
```

Selecione a opção desejada e informe o caminho de uma pasta de teste com cópias das imagens.

## Estrutura

- [ScriptCompact.py](ScriptCompact.py): código-fonte.
- [requirements.txt](requirements.txt): dependências Python.
- [Executavel/](Executavel/): compilação Windows já existente no repositório; a versão e a equivalência com o código-fonte não foram verificadas.
- [LICENSE](LICENSE): licença do projeto.
