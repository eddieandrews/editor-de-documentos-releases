<p align="center"><img src="cereja-app.png" width="160" alt="Cereja App"></p>

<h1 align="center">Cereja App</h1>
<p align="center"><b>Um bolo de funções, e o app é a cereja que faltava. 🍒</b><br>
Documentos, planilhas, apresentações, PDF, LaTeX, quadro branco, biblioteca de referências e planner num só aplicativo, em português.</p>

<p align="center"><a href="../../releases/latest"><b>⬇️ Baixar a versão mais recente</b></a></p>

---

> ### ⚠️ Aviso
> - O Cereja App está em **fase de testes (Beta)**. Pode haver erros: use o botão **Feedback** dentro do app para contar o que achou.
>   Se algo travar, o app manda um relato técnico automático, **sem seus documentos e sem dados pessoais** (dá para desligar no Feedback).
> - Este repositório **só distribui os instaladores**. O código-fonte é privado.
> - Os instaladores **não são assinados digitalmente** e o app não está na Play Store. Por isso o Windows e o Android mostram avisos na instalação; os passos abaixo explicam o que tocar.
> - Confira a integridade de cada arquivo com o `SHA256SUMS.txt` publicado junto.

## O que vem no app

| | |
|---|---|
| 📝 **Documentos** | Estilo Word, com normas ABNT/APA/Vancouver/Chicago, citações, referências, sumário, figuras com legenda e notas. Abre e salva `.docx`, `.doc`, `.odt`, `.rtf`, `.html`, `.md` e `.txt`. |
| 📊 **Planilhas** | Fórmulas, gráficos, imagens e validação. Abre e salva `.xlsx`, `.xls`, `.ods` e `.csv`. |
| 📽️ **Apresentações** | Temas, modo apresentador e links. Abre e salva `.pptx` e `.odp`. |
| 📄 **PDF** | Ler, anotar, organizar páginas, preencher e assinar, proteger com senha e pôr marca d'água. |
| ∑ **LaTeX** | Código e PDF lado a lado, com compilador embutido e GitHub simplificado. |
| 🎨 **Quadro branco** | Pincéis, texturas, molduras e formatos para redes sociais. |
| 📚 **Biblioteca** | Leitura em abas, marcações, post-it, "marcar onde parei", Caderno e citações direto nos editores. |
| 🗓️ **Planner** | Agenda, cronograma de leitura, metas de escrita e projetos. |

Também tem modo foco, tema escuro, tutorial, perfil, um assistente Claude (opcional) e **atualização automática**.

## Como instalar

Abra a [versão mais recente](../../releases/latest) e, em **Assets**, baixe o arquivo do seu sistema:

| Sistema | Arquivo |
|---|---|
| Windows 10/11 (64 bits) | `Cereja-App-Setup-<versão>.exe` |
| Ubuntu / Debian | `Cereja-App-<versão>-amd64.deb` |
| Outras distribuições Linux | `Cereja-App-<versão>-x86_64.AppImage` |
| Android 8 ou mais novo | `Cereja-App-<versão>.apk` |

### Windows
1. Dê dois cliques no `.exe`.
2. Se aparecer *"O Windows protegeu o computador"*, clique em **Mais informações → Executar assim mesmo**.
3. Siga o instalador. O app aparece no Menu Iniciar como **Cereja App**.

### Linux (.deb)
```bash
sudo apt install ./Cereja-App-<versão>-amd64.deb
```
Depois abra pelo menu de aplicativos, na categoria *Escritório*.

### Linux (.AppImage)
```bash
chmod +x Cereja-App-<versão>-x86_64.AppImage
./Cereja-App-<versão>-x86_64.AppImage
```
No Ubuntu 24.04 ou mais novo, se não abrir, rode com `--no-sandbox`.

### Android
1. No celular, abra esta página no Chrome e toque no `.apk` para baixar (cerca de 22 MB).
2. Toque em **Abrir**. Se aparecer *"não pode instalar apps desconhecidos desta fonte"*, vá em **Configurações**, ative **Permitir desta fonte** e volte.
3. Toque em **Instalar**. Se o Play Protect avisar, toque em **Mais detalhes → Instalar mesmo assim**.

Já tinha o antigo **Editor de Documentos**? Instale por cima: suas configurações e documentos continuam lá.

## Atualizações

- **Windows e AppImage:** o app procura versão nova sozinho, baixa em segundo plano e instala quando você fecha.
- **Android e .deb:** o app avisa e abre o download da versão nova.

## Feedback

Dentro do app, use **Ajuda → Feedback** (ou o botão na tela inicial): dê estrelas, escreva uma mensagem e pronto.
