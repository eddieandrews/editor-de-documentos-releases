# Editor de Documentos — instaladores

Repositório de distribuição (privado) com os instaladores de cada versão em **Releases**: Windows (.exe), Linux (.deb e .AppImage), Android (.apk) e `SHA256SUMS.txt`. O código-fonte e o guia completo estão em `eddieandrews/editor-de-documentos`.

## Instalação passo a passo

> ⚠️ Este repositório é **privado**. Para baixar, entre no GitHub com uma conta que tenha acesso
> (o dono ou um colaborador convidado em *Settings → Collaborators*).

Os instaladores de cada versão ficam em **Releases** (barra lateral direita → *Releases* → versão mais recente → *Assets*).

### Windows 10/11 (64 bits)

1. Baixe `Editor-de-Documentos-Setup-<versão>.exe`.
2. Dê dois cliques no arquivo. Se o Windows SmartScreen avisar "O Windows protegeu o computador",
   clique em **Mais informações → Executar assim mesmo** (o instalador não é assinado digitalmente).
3. Siga o instalador. O app aparece no Menu Iniciar como **Editor de Documentos**.
4. (Opcional) Para abrir arquivos com duplo clique: no app, **Ajuda → Definir como aplicativo padrão**.

Já vem tudo incluído: compilador LaTeX (Tectonic), Git e GitHub CLI. Não é preciso instalar nada à parte.

### Linux — Ubuntu/Debian (.deb)

1. Baixe `Editor-de-Documentos-<versão>-amd64.deb`.
2. No terminal, na pasta do download:
   ```bash
   sudo apt install ./Editor-de-Documentos-<versão>-amd64.deb
   ```
3. Abra pelo menu de aplicativos (categoria *Escritório*).

### Linux — qualquer distribuição (.AppImage)

1. Baixe `Editor-de-Documentos-<versão>-x86_64.AppImage`.
2. Torne executável e abra:
   ```bash
   chmod +x Editor-de-Documentos-<versão>-x86_64.AppImage
   ./Editor-de-Documentos-<versão>-x86_64.AppImage
   ```
3. No Ubuntu 24.04+, se não abrir por causa do sandbox, rode com `--no-sandbox`.

### Android (celular e tablet, Android 8 ou mais novo)

1. No celular, abra o Chrome, entre no GitHub com a conta que tem acesso e vá em **Releases** deste repositório.
2. Toque em `Editor-de-Documentos-<versão>.apk` para baixar (~22 MB).
   (Alternativa: baixe no computador e copie o `.apk` para a pasta *Download* do celular pelo cabo USB.)
3. Toque em **Abrir**. Se aparecer "seu telefone não pode instalar apps desconhecidos desta fonte":
   **Configurações → ative "Permitir desta fonte"** e volte.
4. Toque em **Instalar**. Se o Play Protect avisar, toque em **Mais detalhes → Instalar mesmo assim**
   (o app não está na Play Store).
5. Abra **Editor de Documentos** na gaveta de apps.

No Android, o LaTeX baixa os pacotes na primeira compilação (precisa de internet, ~20 s).
O Claude usa chave de API; o GitHub usa um token de acesso (o app mostra o link para criar).

### Pelo terminal (GitHub CLI logado)

```bash
gh release download --repo eddieandrews/editor-de-documentos --pattern "*.exe"      # Windows
gh release download --repo eddieandrews/editor-de-documentos --pattern "*.deb"      # Ubuntu/Debian
gh release download --repo eddieandrews/editor-de-documentos --pattern "*.AppImage" # Linux
gh release download --repo eddieandrews/editor-de-documentos-releases --pattern "*.apk" # Android
```

Cada release traz `SHA256SUMS.txt` para conferir a integridade (`sha256sum -c SHA256SUMS.txt` no Linux,
`Get-FileHash <arquivo>` no PowerShell).

---

